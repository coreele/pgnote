# Architecture

## Core

- 连接：多进程
- 并发：事务，锁, MVCC
- SQL：解析，优化
- 执行：火山模型
- 访问：TableAM, IndexAM
- 存储：page，wal，clog

## Processing

![](assets/arch_01.png)

> https://medium.com/@reetesh043/ee5b24b52a30

![](assets/arch_02.png)

> https://www.interdb.jp/pg/pgsql02/01.html

```c
/* Auxiliary-process type identifiers */
typedef enum
{
	NotAnAuxProcess = -1,
	StartupProcess = 0,
	BgWriterProcess,
	ArchiverProcess,
	CheckpointerProcess,
	WalWriterProcess,
	WalReceiverProcess,

	NUM_AUXPROCTYPES			/* Must be last! */
} AuxProcType;
```

## Schema

| 层级         | 中文名称        | 核心作用                           | 唯一标识        | 关联系统表     |
| ------------ | --------------- | ---------------------------------- | --------------- | -------------- |
| Database     | 数据库          | 最高级隔离单元（独立的系统表集合） | `OID`           | `pg_database`  |
| Schema       | 模式 / 名称空间 | 数据库内的逻辑隔离单元             | `OID`           | `pg_namespace` |
| **Relation** | 关系            | 模式内的核心对象（表/索引/视图等） | `OID`           | `pg_class`     |
| Column       | 字段            | 关系内的最小数据单元               | `OID`+`attrnum` | `pg_attribute` |
