---
title: "安全演习：用我的Agent攻破我的小破ECS PG。"
slug: "agent-pg-security-test"
date: 2027-01-01T03:28:01+08:00
draft: false
categories: [PostgreSQL案例]
description: "一次受控攻防演练后的简单复盘：SQL注入、SECURITY DEFINER、提权风险和PL/Python的安全边界"
showHero: false
---
## Agent攻破我小破ECS PG的路径

我用我的agent，使用PG库的低权限账号，直接提权到OS postgres。

ECS 测试机上的两条路径都可行：

**我的库上有`SECURITY DEFINER + PL/Python`函数，或者`SECURITY DEFINER 函数+ COPY PROGRAM`权限**

使用SQL 注入的基本原理，低权限用户有上面security definer函数的EXECUTE 和 schema USAGE权限，就可以从低权限用户提权到OS postgres用户。

这是一个普通业务用户很可能有的权限。具体代码问agent就行。

## SQL 注入是什么

SQL 注入的本质是：程序把用户输入当成了 SQL 的一部分。函数用字符串拼动态 SQL 时，输入里的引号、分号、注释符可能改变语句结构，数据库解析出来的就不再是原来那条 SQL。

在 PostgreSQL 里，动态 SQL 里最容易出问题的是 `format` 和 `%s`：

```sql
-- 风险写法：%s 是裸插值
EXECUTE format('... %s ...', user_input);
```

## SECURITY DEFINER 是什么

> `SECURITY INVOKER` indicates that the function is to be executed with the privileges of the user that calls it. That is the default. `SECURITY DEFINER` specifies that the function is to be executed with the privileges of the user that owns it. For information on how to write `SECURITY DEFINER` functions safely



函数默认按调用者的身份执行，这称为 `SECURITY INVOKER`。`SECURITY DEFINER` 把执行身份换成函数 owner。owner 是超级用户时，直接提到超级用户执行。当然，前提条件是，调用者仍需满足两个权限：函数级 `EXECUTE` 和 schema 级 `USAGE`。

`SECURITY DEFINER` 本身不是漏洞。它的设计目的，是让低权用户通过受控函数访问高权对象。风险来自 owner 权限过高、函数体处理不可信输入、函数又对低权开放。函数内还应固定 `search_path`，避免调用者用同名对象劫持解析。

## PL/Python 的“untrusted”是什么意思

> PL/Python is only available as an “untrusted” language, meaning it does not offer any way of restricting what users can do in it and is therefore named `plpython3u`. A trusted variant `plpython` might become available in the future if a secure execution mechanism is developed in Python. The writer of a function in untrusted PL/Python must take care that the function cannot be used to do anything unwanted, since it will be able to do anything that could be done by a user logged in as the database administrator. Only superusers can create functions in untrusted languages such as `plpython3u`.



PostgreSQL 里的 PL/Python 以 `plpythonu`/`plpython3u` 这类名字出现，名字里的 `u` 表示 untrusted。这里的 untrusted 指这个语言没有做安全沙箱，并非指 Python 代码本身“不可信”：

- 函数体在数据库后端进程里运行；
- 代码能 import Python 标准库，能读写文件、访问网络、起进程；
- 这些操作能不能做，取决于数据库进程的 OS 用户权限，与 SQL 调用者的权限无关。

pg有个限制，只有超级用户能新建 PL/Python 这类 untrusted 语言的函数，普通角色无法 `CREATE FUNCTION ... LANGUAGE plpython3u`。

如果函数体里出现 `subprocess`、`os.system`、`shell=True`，输入又可控，就是 OS 命令执行。即使没有 `shell=True`，untrusted 语言仍然能读文件、访问网络。不要给低权角色开放不必要的 PL/Python 函数。`SECURITY INVOKER` 能降低 SQL 权限被放大的风险，但不会把 PL/Python 变成沙箱。

注意plpython只能是superuser创建，如果还是创建的security definer函数，那就给agent一步登天了。::sweat::

## COPY PROGRAM

> When `PROGRAM` is specified, the server executes the given command and reads from the standard output of the program, or writes to the standard input of the program. The command must be specified from the viewpoint of the server, and be executable by the PostgreSQL user. When `STDIN` or `STDOUT` is specified, data is transmitted via the connection between the client and the server.



“Copy program”指的是 `COPY` 命令中的 `PROGRAM` 选项：它让数据库服务器直接执行一个外部 shell 命令，并从该命令的标准输出读取数据（`COPY FROM`），或向其标准输入写入数据（`COPY TO`）。简单说，就是把外部程序的输出当作数据源导入表，或把表数据导出给外部程序处理，而不是读写普通文件。

## 还有其他提权路子吗

我们上面有2个路子提权，都是要跳2层的：PG_LOWUSER -> PG_SUPERUSER -> OS

前面一层需要security definer，后面一层需要能在os执行程序的各种命令、函数。

但是还有一个路子，不是security definer也可以！！！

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

调用方的 SQL 身份一直是 `verify_low`，不是超级用户，也不是 `pg_execute_server_program` 成员；但 `subprocess` 仍以 OS 用户 `postgres` 执行。

但有一个关键前提：

- 这个函数必须已经存在；
- 普通角色自己创建不了 `plpython3u` 函数，只有超级用户能创建；
- 函数必须对调用者有 `EXECUTE` 权限，通常是默认的 `PUBLIC`。

**简单一句话：SECURITY INVOKER也管不住untrush语言**

## 使用建议

- 对于SQL注入：参数化，值用 `USING` 绑定，标识符用 `%I` 或 `quote_ident`，字面量用 `%L`，表名、列名、扩展名等标识符走白名单；能用静态 SQL 就不要动态拼接 SQL。

- 对于`SECURITY DEFINER`函数：能不用 `SECURITY DEFINER` 就不用；需要高权访问时，用独立 schema、独立 owner、最小权限。
- 对于untrusted语言：删除不必要的 untrusted 语言函数；或者回收executed权限



还有一些其他操作：

- 不要用超级用户做 owner；用专用 owner，只授予函数真正需要的权限。
- 收回 `PUBLIC` 的 `EXECUTE`，按业务最小角色授权；同时检查 schema `USAGE`。
- 函数内固定 `search_path`，例如 `SET search_path = pg_catalog, <固定schema>`。
- 不要执行 shell 命令；如业务确需，用白名单、`shell=False`、参数数组，不要让输入进入命令行。





