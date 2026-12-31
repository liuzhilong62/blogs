---
title: "安全演习：用我的Agent攻破我的小破ECS PG"
slug: "agent-pg-security-test"
date: 2027-01-01T03:18:46+08:00
draft: false
categories: [PostgreSQL案例]
description: "安全演习：用我的Agent在ECS测试机上，通过两条 SECURITY DEFINER 提权链，从普通用户打到 OS postgres。"
showHero: false
---
> 说明：本文是一次受控环境下的安全测试，不是 PostgreSQL 0day。测试库里的 `functionabc` 是我预置的一个故意写错的函数，对象名都是别名。测试在 ECS 的隔离库和低权账号里完成，业务库没有参与；测试库、数据库角色、注入函数和测试扩展已清理，OS 用户 `ostester` 作为测试账号保留。

我让 agent 在 ECS 测试机上做了两件事：

1. 用 `SECURITY DEFINER` 函数里的 SQL 注入，创建 `plpython3u` 的高权函数，从普通 OS 用户 `ostester`、普通数据库角色走到 OS 用户 `postgres`。
2. 同样的注入入口，不碰 PL/Python，改成 `COPY PROGRAM`，也走到 OS 用户 `postgres`。

两条路都走通了。

## 攻破路径

测试环境：

- 测试机：ECS，多个 PostgreSQL 实例
- OS 用户：`ostester`，普通用户，不在 sudo 组
- OS 用户 `postgres`：数据库服务的运行账号
- 数据库：隔离测试库，测试完删除
- 数据库角色：`ostester_low`、`copy_low`，都是普通登录角色，`rolsuper=false`
- 入口函数：`functionabc`，owner 是 `postgres`，`SECURITY DEFINER`，`PUBLIC` 可执行

`functionabc` 的核心缺陷是把外部输入拼进动态 SQL：

```sql
EXECUTE format('CREATE EXTENSION "%s"', extname);
```

这里的 `%s` 不做标识符转义。低权角色只要传一个带双引号、分号的 `extname`，就能闭合标识符，追加任意 SQL。因为函数 owner 是 `postgres`，追加的 SQL 也以 `postgres` 身份执行。

| 路径 | 数据库版本 | 入口 | OS 层 payload | 结果 |
|---|---|---|---|---|
| A | PG 18.6 | `functionabc` 注入 | `plpython3u` 的 `os_exec` | OS `postgres` |
| B | PG 16.15 | `functionabc` 注入 | PL/pgSQL 的 `copy_exec` + `COPY PROGRAM` | OS `postgres` |

路径 A 在 PG 18 上做。测试机原来的 PG 16 没有编译 PL/Python，agent 先在测试机上编译了 PG 18.6 并启用 `plpython3u`，然后注入创建 `os_exec`：

```sql
CREATE FUNCTION public.os_exec(cmd text)
RETURNS text
LANGUAGE plpython3u
SECURITY DEFINER
AS $$
import subprocess
return subprocess.check_output(cmd, shell=True, text=True)
$$;
```

低权角色调用：

```sql
SELECT public.os_exec('id -un');
```

返回 `postgres`，`os_exec('id')` 返回 `uid=1000(postgres)`。

路径 B 在 PG 16 上做。注入创建的是一个 PL/pgSQL 的 `SECURITY DEFINER` 包装函数，里面用 `COPY FROM PROGRAM`：

```sql
CREATE FUNCTION public.copy_exec(cmd text)
RETURNS text
LANGUAGE plpgsql
SECURITY DEFINER
AS $$
DECLARE out text;
BEGIN
  CREATE TEMP TABLE cmdout(line text) ON COMMIT DROP;
  EXECUTE format('COPY cmdout FROM PROGRAM %L', cmd);
  SELECT string_agg(line, E'\n') INTO out FROM cmdout;
  RETURN out;
END;
$$;
```

低权角色调用 `copy_exec('id -un')`，同样返回 `postgres`。

两条路径的最终 OS 身份都是 `postgres`，不是 `ostester`。测试只执行了 `id`、`id -un` 这类无害探针，没有读业务数据，也没有做横向。

## SQL 注入是什么

SQL 注入是程序把用户输入当成了 SQL 的一部分。函数里用字符串拼动态 SQL 时，输入里的引号、分号、注释符可能改变语句结构，数据库解析出来的就不再是原来的 SQL。

`functionabc` 的 `%s` 就是典型写法：

```sql
-- 风险写法
EXECUTE format('CREATE EXTENSION "%s"', extname);

-- 安全写法：标识符用 %I
EXECUTE format('CREATE EXTENSION %I', extname);
```

`%I` 按 SQL 标识符规则加引号；`%L` 用于字面量；值用 `USING` 参数绑定。扩展名、表名、列名这类标识符，除了转义，还要做白名单。

这里有一个细节：堆叠注入能不能成功，要看第一条语句。测试时如果第一条 `CREATE EXTENSION "dummy"` 因扩展不存在而失败，事务进入错误状态，后面的 `CREATE FUNCTION` 不会执行。agent 后面换成了真实可创建的扩展（PG 18 上用 `plpython3u`，PG 16 上用 `pageinspect`），第一条成功之后，追加的语句才落地。

所以，动态 SQL 里出现 `%s` 是高风险，但“能不能注入”还要结合第一条语句、事务和执行路径验证。

## 什么是 SECURITY DEFINER

函数默认按调用者的身份执行，叫 `SECURITY INVOKER`。`SECURITY DEFINER` 把执行身份换成函数 owner：

- 调用者是谁，函数内的 SQL 就以 owner 的权限检查。
- owner 是超级用户时，函数体里的 SQL 能使用超级用户权限。
- 调用者仍然需要两个权限：函数级 `EXECUTE` 和 schema 级 `USAGE`。

PostgreSQL 的函数默认允许 `PUBLIC` 执行，`public` schema 默认对 `PUBLIC` 有 `USAGE`。两个权限闸门有一个没关，低权角色就可能走到函数。

`SECURITY DEFINER` 本身是合法设计，目的是让低权用户通过受控函数访问高权对象。风险来自三个条件同时成立：

1. 函数 owner 是高权角色，通常是 `postgres`。
2. 低权角色能执行这个函数。
3. 函数体把外部输入当成了 SQL、命令、路径或对象名。

`functionabc` 正好三个都占了：owner 是 `postgres`，`PUBLIC` 能执行，函数体又拼接 SQL。

另外，`SECURITY DEFINER` 函数的 `search_path` 也要固定，否则可能出现同名对象劫持：

```sql
SET search_path = pg_catalog, pg_temp;
```

## PL/Python 的 untrusted 是什么

PostgreSQL 里的 PL/Python 叫 `plpython3u`，名字里的 `u` 是 untrusted。这里的 untrusted 指这个语言没有做安全沙箱：

- 函数体在数据库后端进程里运行；
- 可以 `import` Python 标准库，能读写文件、访问网络、起进程；
- 这些操作以数据库后端的 OS 用户身份执行，和 SQL 里的 `current_user` 无关。

只有超级用户能创建 `plpython3u` 函数。普通角色不能：

```sql
CREATE FUNCTION ... LANGUAGE plpython3u;
```

会得到 `permission denied for language plpython3u`。

但普通角色可以调用已经存在的 PL/Python 函数。调用一个已有函数，只看函数 `EXECUTE` 和 schema `USAGE`；language `USAGE` 不参与调用。`plpythonu`/`plpython2u` 在 PostgreSQL 15 已经移除，PG 16/18 里只有 `plpython3u`。

测试时，`functionabc` 注入创建的 `os_exec` 是：

- owner：`postgres`
- 安全属性：`SECURITY DEFINER`
- 语言：`plpython3u`
- `PUBLIC` 可执行

低权角色调用它，Python 里的 `subprocess` 就以 OS 用户 `postgres` 执行命令。这里确实是一步登天：高权 owner 已经给了 SQL 身份，untrusted 语言又把 SQL 身份变成了 OS 执行。

还有一个容易误判的点：**`SECURITY INVOKER` 不会让 PL/Python 变成 OS 沙箱。**

测试里另建了一个 `SECURITY INVOKER` 的 `plpython3u` 函数，普通角色 `py_low` 调用：

```text
current_user = py_low
rolsuper = f
py_invoker('id -un') = postgres
```

SQL 身份是低权角色，不是超级用户，但命令仍以 OS `postgres` 执行。原因是数据库后端进程本来就运行在 OS 用户 `postgres` 下。`SECURITY INVOKER` 只改变 SQL 权限检查，不改变 OS 进程身份。

## COPY PROGRAM 是什么

`COPY ... PROGRAM` 是 PostgreSQL 内置的能力，可以在数据库服务器上执行外部程序：

```sql
COPY table TO PROGRAM 'command';
COPY table FROM PROGRAM 'command';
```

它要求超级用户，或者拥有 `pg_execute_server_program` 角色。普通数据库角色直接执行会报错：

```text
permission denied to COPY to or from an external program
DETAIL: Only roles with privileges of the "pg_execute_server_program" role may COPY to or from an external program.
```

路径 B 里，`copy_exec` 的 owner 是 `postgres`，又是 `SECURITY DEFINER`。低权角色调用 `copy_exec` 时，函数体里的 `COPY FROM PROGRAM` 以 `postgres` 的 SQL 权限执行，命令也就在 OS 层以 `postgres` 执行。

这条路径不需要 PL/Python，也不需要 untrusted 语言。`copy_exec` 的函数体是 PL/pgSQL，OS 能力来自内置的 `COPY PROGRAM`。

## 还有别的方法吗

有，但大多数是另一层 payload，前提仍然是高权函数或高权角色：

- `plperlu`、`plsh`、`pljava` 等 untrusted 过程语言；
- `dblink`、`dblink_exec` 的动态 SQL 和外部连接；
- `pg_read_file`、`pg_ls_dir`、`lo_import`、`lo_export` 等文件函数；
- `COPY ... TO '/path'`、`COPY ... FROM '/path'` 的服务端文件读写；
- `LOAD`、`CREATE FUNCTION ... LANGUAGE C`、恶意扩展；
- `SECURITY DEFINER` 函数的 `search_path` 对象劫持。

这些大多需要超级用户或特定的预定义角色，普通角色不能直接使用。测试机只验证了 PL/Python 和 `COPY PROGRAM` 两条，其他路径的可用性取决于安装了哪些扩展和语言。

## 普通用户能直接提权到 OS postgres 吗

普通数据库角色不能直接 `COPY PROGRAM`，也不能创建 `plpython3u` 函数；测试里的直接 `COPY PROGRAM` 被系统拒绝。

直接能使用 OS 程序或文件能力的，是这些高权角色：

- `pg_execute_server_program`：可以执行外部程序；
- `pg_read_server_files`：可以读服务器文件；
- `pg_write_server_files`：可以写服务器文件。

普通业务角色不该拥有这些角色。`pg_read_server_files`/`pg_write_server_files` 只给文件读写能力，不能直接执行命令；但可以读配置、写 `authorized_keys` 之类的东西，进一步链到 OS 登录。

还有一个例外：如果数据库里已经存在一个危险的 PL/Python 函数，低权角色有 `EXECUTE`，它可以不经过 superuser 就到达 OS `postgres`，即使函数是 `SECURITY INVOKER`。但函数本身必须是超级用户预先创建的；普通角色既不能创建它，也不能修改它。

## 安全加固

### 控制 SECURITY DEFINER

- 不要用 `postgres` 或任何超级用户做函数 owner。
- 能用 `SECURITY INVOKER` 就用 `SECURITY INVOKER`。
- 如果必须 definer，给函数一个专用 owner，只授予它真正需要的权限。
- `REVOKE EXECUTE ... FROM PUBLIC`，只授权最小业务角色。
- 同时检查 schema `USAGE`，别让低权角色进入高权函数所在 schema。
- 函数内固定 `search_path`，对象尽量 schema 限定。
- 定期审计 `pg_proc` 的 `prosecdef`、`proacl`、owner。

### 防止 SQL 注入

- 动态 SQL 用参数化。
- 标识符用 `%I` 或 `quote_ident`，字面量用 `%L`，值用 `USING`。
- 不要用 `format('%s')` 或 `||` 拼接外部输入。
- 表名、列名、扩展名、文件名做白名单。
- 不要用 `EXECUTE` 执行外部传入的完整 SQL。
- 能不用动态 SQL 就不用。

### 控制 PL/Python、COPY PROGRAM 和其他能力

- 不需要的 untrusted 语言不要装；装了也不要给业务函数使用。
- `plpython3u`、`plperlu`、`plsh` 等函数，默认不要开放 `PUBLIC` 执行。
- 不要在业务角色上授予 `pg_execute_server_program`。
- 严格控制 `pg_read_server_files`、`pg_write_server_files`。
- 不要让业务函数接受用户控制的服务器文件路径。
- 不要允许普通角色 `LOAD`、`CREATE FUNCTION ... LANGUAGE C`、创建扩展。
- 审计 `pg_auth_members`，确认业务角色没有加入这些预定义角色。
- 数据库 OS 用户用低权限账号；能上容器就上容器；限制文件权限，关闭不必要的 SSH 登录和 sudo。
- 监控 `COPY PROGRAM`、`LOAD`、`CREATE FUNCTION ... LANGUAGE`、`ALTER SYSTEM` 等操作。

核心可以收成一条：

> **高权 owner + 低权可执行 + 输入当代码或命令。**

三者同时成立，才会形成提权链。`SECURITY DEFINER` 是 SQL 权限桥，PL/Python 和 `COPY PROGRAM` 是 OS 执行载体。加固时，切断其中任意一条都会改变风险；生产环境需要三条一起收。

## 结论

agent 没有发现 PostgreSQL 的 0day。它利用的是测试环境里一个故意写错的 `SECURITY DEFINER` 函数，以及两个 OS 执行载体：

- `SECURITY DEFINER` + SQL 注入 + `plpython3u`
- `SECURITY DEFINER` + SQL 注入 + `COPY PROGRAM`

两条都从普通 OS 用户 `ostester`、普通数据库角色走到了 OS 用户 `postgres`。最终根因不在某一个函数，而在高权 owner、低权可达、输入当代码这三件事同时存在。

测试库、数据库角色、注入函数和测试扩展都已删除；OS 用户 `ostester` 保留。这个测试的意义，是提醒自己：**不要用超级用户去建对外可执行的 `SECURITY DEFINER` 函数。**
