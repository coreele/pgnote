# Source

## Repos

- pg repo：[https://git.postgresql.org/git/postgresql.git](https://git.postgresql.org/git/postgresql.git)
- github：[https://github.com/postgres/postgres.git](https://github.com/postgres/postgres.git)

## Clone

```sh
git clone https://github.com/postgres/postgres.git
cd postgresql
git checkout REL_16_11
```

## Version

- PG 版本维护规则：https://www.postgresql.org/support/versioning/
- 发布版命名规则：`REL_<主版本>_<维护版本>`
- REL_16_11 处于 16 主版本的「稳定维护阶段」
- 更新频率：每年发布一个主版本（15->16->17->18->19），每 1-2 个月发布一个维护版本（如 16_1→16_2→…→16_11）
- 当前（2026/12/19）最新版本: https://www.postgresql.org/about/news/postgresql-19-released-3449/

```sh
➜  postgresql: git tag -l --format='%(creatordate:iso8601)  %(refname:short)' 'REL_19*' | sort
2026-06-01 16:02:13 -0400  REL_19_BETA1
2026-07-13 16:03:24 -0400  REL_19_BETA2
2026-08-10 16:50:29 -0400  REL_19_BETA3
2026-09-21 15:15:09 -0400  REL_19_BETA4
2026-10-12 15:21:12 -0400  REL_19_RC1
2026-11-09 15:06:46 -0500  REL_19_RC2
2026-11-16 15:02:58 -0500  REL_19_0
```

## Root

```text
.
├── config       构建系统配置，包含 autoconf 的 m4 宏与平台探测脚本
├── contrib      附加扩展模块，提供非核心但常用的功能（如 pgcrypto、hstore）
├── doc          官方文档源文件（SGML），可生成 HTML、PDF、man 等格式
└── src          源代码主目录，集中存放后端、前端及共享库的所有代码
```

## src

```text
src
├── backend      后端核心代码，涵盖查询处理、存储、事务等主体逻辑
├── bin          客户端命令行工具（如 psql、pg_dump、initdb、pg_basebackup）
├── common       前后端共享的基础代码（字符串、文件、错误处理等）
├── fe_utils     前端工具共享函数，供 psql、pg_dump 等客户端程序复用
├── include      公共头文件，定义各模块对外接口与数据结构
├── interfaces   客户端接口库，包含 libpq 与 ECPG 嵌入式 SQL
├── makefiles    平台相关的 Makefile 片段，辅助跨平台编译
├── pl           过程语言实现（PL/pgSQL、PL/Python、PL/Perl、PL/Tcl）
├── port         平台兼容层，适配不同操作系统的系统调用与特性差异
├── template     平台模板文件，定义各操作系统的默认编译参数
├── test         测试代码与测试框架（回归测试、隔离测试等）
├── timezone     时区数据库，管理时区信息与时间格式转换
├── tools        开发辅助工具与脚本（代码生成、代码格式化、CI 等）
└── tutorial     教程示例，演示使用 libpq 编写客户端程序的 C/SQL 代码
```

## Backend

```text
.
├── access       实现核心存储访问机制，包括表和索引的数据读写、事务可见性控制等
├── archive      提供 WAL（预写日志）归档功能相关代码，支持将 WAL 日志归档到外部存储
├── backup       包含物理备份与恢复相关逻辑，如基础备份生成、增量备份处理等
├── bootstrap    负责数据库初始化工作，如系统表创建、初始数据加载等启动流程
├── catalog      管理系统目录（系统表），维护数据库对象（表、索引等）的元数据
├── commands     实现 SQL 命令执行逻辑，处理 CREATE、ALTER、DROP 等 DDL 及部分 DML 命令
├── executor     SQL 执行器核心，将查询计划转换为实际数据操作，执行查询并返回结果
├── foreign      实现外部数据包装器（FDW）框架，支持访问 PostgreSQL 以外的外部数据源
├── jit          包含即时编译（JIT）功能代码，通过动态生成机器码优化查询执行效率
├── lib          存放后端内部通用函数库，如字符串处理、数学计算、内存管理等基础工具函数
├── libpq        实现 C 语言客户端通信库，处理客户端与服务器的网络连接和协议交互
├── main         包含后端进程入口函数，负责进程初始化与主逻辑调度
├── nls.mk       国际化相关 Makefile 配置，管理后端消息翻译文件的生成与编译
├── nodes        定义内部数据结构（如查询树、计划树节点）及节点操作函数
├── optimizer    查询优化器核心，分析 SQL 查询并生成最优查询计划
├── parser       负责 SQL 语句的解析，将文本转换为抽象语法树（AST）
├── partitioning 实现表分区功能，处理分区表创建、数据路由、分区修剪等
├── po           存放国际化翻译文件（.po），包含各语言对后端消息的翻译文本
├── port         提供跨平台兼容性代码，适配不同操作系统的系统调用与特性差异
├── postmaster   主进程（守护进程）代码，负责监听连接、管理后端进程生命周期
├── regex        集成正则表达式处理库，提供 SQL 中 REGEXP 相关操作的实现
├── replication  实现数据库复制功能，包含主从复制、流复制、逻辑复制逻辑
├── rewrite      处理规则（Rule）和视图（View），将对视图的查询重写为对基表的查询
├── snowball     集成 Snowball 词根提取库，为全文搜索提供多语言词根分析支持
├── statistics   管理数据库统计信息，为查询优化提供数据分布等支撑信息
├── storage      实现存储子系统，包含缓冲池、事务日志（WAL）、磁盘文件管理等
├── tcop         “查询编译器” 模块，协调客户端 SQL 请求的接收、解析、重写等过程 traffic cop
├── tsearch      实现全文搜索功能，包含文本分词、索引创建、检索匹配逻辑
└── utils        存放通用工具模块，如内存分配、错误处理、日期时间处理等辅助功能
```

## Main

```
.
├── main         包含后端进程入口函数，负责进程初始化与主逻辑调度
├── postmaster   主进程（守护进程）代码，负责监听连接、管理后端进程生命周期
├── tcop         “查询编译器” 模块，协调客户端 SQL 请求的接收、解析、重写等过程 traffic cop
├── parser       负责 SQL 语句的解析，将文本转换为抽象语法树（AST）
├── catalog      管理系统目录（系统表），维护数据库对象（表、索引等）的元数据
├── rewrite      处理规则（Rule）和视图（View），将对视图的查询重写为对基表的查询
├── optimizer    查询优化器核心，分析 SQL 查询并生成最优查询计划
├── executor     SQL 执行器核心，将查询计划转换为实际数据操作，执行查询并返回结果
├── access       实现核心存储访问机制，包括表和索引的数据读写、事务可见性控制等; heap, btree, mvcc(visibility)
└── storage      实现存储子系统，包含缓冲池、事务日志（WAL）、磁盘文件管理等
```
