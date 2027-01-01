---
title: "Security Drill: Using My Agent to Break Into My Humble ECS PostgreSQL"
date: 2027-01-01
categories: [PostgreSQL Cases]
description: "A short retrospective on a controlled red-team exercise: SQL injection, SECURITY DEFINER, privilege escalation, and the security boundary of PL/Python"
---
## How My Agent Broke Into My Humble ECS PostgreSQL

I used my agent, starting from a low-privilege account in the PG database, to escalate straight to the OS postgres user.

Both paths worked on the ECS test box:

**My database has a `SECURITY DEFINER + PL/Python` function, or `SECURITY DEFINER function + COPY PROGRAM` privileges**

The basic idea is SQL injection: if the low-privilege user has EXECUTE on one of those SECURITY DEFINER functions and USAGE on the schema, it can escalate from a low-privilege user to the OS postgres user.

These are privileges an ordinary business user is quite likely to have. For the actual code, just ask the agent.

## What SQL Injection Is

The essence of SQL injection: the program treats user input as part of the SQL. When a function builds dynamic SQL by concatenating strings, quotes, semicolons, and comment markers in the input can change the statement structure, so what the database parses is no longer the original SQL.

In PostgreSQL, the usual trouble spots in dynamic SQL are `format` and `%s`:

```sql
-- risky: %s is raw interpolation
EXECUTE format('... %s ...', user_input);
```

## What SECURITY DEFINER Is

> `SECURITY INVOKER` indicates that the function is to be executed with the privileges of the user that calls it. That is the default. `SECURITY DEFINER` specifies that the function is to be executed with the privileges of the user that owns it. For information on how to write `SECURITY DEFINER` functions safely



By default, a function executes as the caller, which is called `SECURITY INVOKER`. `SECURITY DEFINER` switches the execution identity to the function owner. When the owner is a superuser, that's a direct jump to superuser execution. Of course, the caller still needs two privileges: `EXECUTE` on the function and `USAGE` on the schema.

`SECURITY DEFINER` is not a vulnerability in itself. It's designed to let low-privilege users reach high-privilege objects through controlled functions. The risk comes from an owner with too much privilege, a function body that handles untrusted input, and the function being open to low-privilege users. Functions should also pin `search_path` so the caller can't hijack name resolution with same-named objects.

## What "untrusted" Means in PL/Python

> PL/Python is only available as an “untrusted” language, meaning it does not offer any way of restricting what users can do in it and is therefore named `plpython3u`. A trusted variant `plpython` might become available in the future if a secure execution mechanism is developed in Python. The writer of a function in untrusted PL/Python must take care that the function cannot be used to do anything unwanted, since it will be able to do anything that could be done by a user logged in as the database administrator. Only superusers can create functions in untrusted languages such as `plpython3u`.



PL/Python in PostgreSQL comes under names like `plpythonu`/`plpython3u`; the `u` stands for untrusted. Here untrusted means the language has no security sandbox, not that the Python code itself is "untrustworthy":

- The function body runs inside the database backend process;
- The code can import the Python standard library, read and write files, access the network, and spawn processes;
- Whether those operations succeed depends on the OS user privileges of the database process, not on the SQL caller's privileges.

PG has a restriction: only superusers can create functions in untrusted languages like PL/Python. Ordinary roles cannot `CREATE FUNCTION ... LANGUAGE plpython3u`.

If the function body contains `subprocess`, `os.system`, or `shell=True`, and the input is controllable, that's OS command execution. Even without `shell=True`, an untrusted language can still read files and access the network. Don't open unnecessary PL/Python functions to low-privilege roles. `SECURITY INVOKER` lowers the risk of SQL privileges being amplified, but it doesn't turn PL/Python into a sandbox.

Note that plpython can only be created by a superuser. If the function is also SECURITY DEFINER, you've handed the agent a one-step shortcut to the top. ::sweat::

## COPY PROGRAM

> When `PROGRAM` is specified, the server executes the given command and reads from the standard output of the program, or writes to the standard input of the program. The command must be specified from the viewpoint of the server, and be executable by the PostgreSQL user. When `STDIN` or `STDOUT` is specified, data is transmitted via the connection between the client and the server.



"Copy program" refers to the `PROGRAM` option of the `COPY` command: it makes the database server execute an external shell command directly and read data from the command's standard output (`COPY FROM`), or write data to its standard input (`COPY TO`). Put simply, it either loads an external program's output into a table as a data source, or exports table data to an external program for processing, instead of reading and writing ordinary files.

## Any Other Escalation Paths?

The two paths above both take two hops: PG_LOWUSER -> PG_SUPERUSER -> OS

The first hop needs SECURITY DEFINER; the second needs some command or function that can execute programs at the OS level.

But there's another path that doesn't need SECURITY DEFINER at all!!!

```sql
CREATE FUNCTION public.verify_py(cmd text)
RETURNS text
LANGUAGE plpython3u
SECURITY INVOKER
AS $$
import subprocess
return subprocess.check_output(cmd, shell=True, text=True)
$$;
```

The caller's SQL identity stays `verify_low` the whole time — not a superuser, not a member of `pg_execute_server_program` — yet `subprocess` still executes as the OS user `postgres`.

But there's one key precondition:

- The function must already exist;
- An ordinary role can't create a `plpython3u` function itself; only a superuser can;
- The function must grant `EXECUTE` to the caller, usually through the default `PUBLIC`.

**In one sentence: SECURITY INVOKER can't rein in an untrusted language either.**

## Recommendations

- For SQL injection: parameterize. Bind values with `USING`, identifiers with `%I` or `quote_ident`, literals with `%L`, and allowlist identifiers like table names, column names, and extension names; if static SQL does the job, don't concatenate dynamic SQL.

- For `SECURITY DEFINER` functions: don't use `SECURITY DEFINER` unless you have to; when high-privilege access is needed, use a dedicated schema, a dedicated owner, and least privilege.
- For untrusted languages: drop unnecessary untrusted-language functions, or revoke the EXECUTE privilege.



A few other measures:

- Don't use a superuser as the owner; use a dedicated owner and grant only what the function actually needs.
- Revoke `EXECUTE` from `PUBLIC` and grant to the smallest set of business roles; check schema `USAGE` too.
- Pin `search_path` inside the function, for example `SET search_path = pg_catalog, <fixed schema>`.
- Don't execute shell commands; if the business truly needs it, use an allowlist, `shell=False`, and an argument array, and keep input out of the command line.
