# Executor

## Dataflow

`Client <----> TCop <----> Portal <----> Executor <----> Access <----> [ Buffer/WAL ] <----> Storage`

- `Storage --> Access`：数据从磁盘 Page（二进制块）转换成了 HeapTuple（原始行）。
- `Access --> Executor`：数据从物理行被包装进了TupleTableSlot（统一的槽位，屏蔽了是索引行还是表行的差异）。
- `Executor --> Portal`：数据经过计算，变成了最终结果行。
- `Portal --> Client`：数据被 `DestReceiver` 序列化为网络字节流。

## Lifetime

| 阶段   | 核心函数         | 关键动作                                           | 节点操作                                        |
| :----- | :--------------- | :------------------------------------------------- | :---------------------------------------------- |
| Init   | `ExecutorStart`  | 解析计划树，构建运行时状态树，打开表，编译表达式。 | `ExecInitNode`: `Plan` -> `PlanState`<br>       |
| Run    | `ExecutorRun`    | 循环拉取数据，逐行处理，发送给客户端               | `ExecProcNode`: `TupleTableSlot`, `ExprContext` |
| Finish | `ExecutorFinish` | 执行排队的 AFTER 触发器，更新统计信息              | `AfterTriggerEndQuery`                          |
| End    | `ExecutorEnd`    | 关闭文件/扫描描述符，销毁临时占用资源              | `ExecEndNode`                                   |

## Stack

```cpp
CreatePortal /* Create unnamed portal to run the query or queries in */
    portal->status = PORTAL_NEW;

PortalDefineQuery /* A simple subroutine to establish a portal's query */
    portal->stmts = stmts
    portal->status = PORTAL_DEFINED;

PortalStart /* Prepare a portal for execution */
	CreateQueryDesc /* Create QueryDesc in portal's context */
        qd->plannedstmt = plannedstmt
        qd->snapshot = RegisterSnapshot(snapshot);	/* snapshot */
    ExecutorStart
        standard_ExecutorStart
            CreateExecutorState
            InitPlan
                /* ... */
    portal->queryDesc = queryDesc
    portal->tupDesc = queryDesc->tupDesc;
    receiver = CreateDestReceiver(dest);
    portal->status = PORTAL_READY;

PortalRun /* Run a portal's query or queries */
    MarkPortalActive
        portal->status = PORTAL_ACTIVE;
    PortalRunSelect
        ExecutorRun | tandard_ExecutorRun
            ExecutePlan
            /* It accepts the query descriptor from the traffic cop and executes the query plan */
            /* ... */
    portal->status = PORTAL_READY;

PortalDrop /* PORTAL_DEFINED */
    PortalCleanup
        ExecutorFinish
            standard_ExecutorFinish
        ExecutorEnd
            standard_ExecutorEnd
                FreeExecutorState
```
