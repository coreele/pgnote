# Structure

| 结构体         | 存在的层级 | 生命周期        | 核心协同作用                           |
| -------------- | ---------- | --------------- | -------------------------------------- |
| _Portal_       | 顶层       | 会话级/Cursor级 | 管理查询执行的任务流                   |
| QueryDesc      | 执行前     | 执行周期级      | 封装执行器所需的全部入参、计划和快照   |
| EState         | 执行期间   | 执行周期级      | 管理全局内存上下文、元组槽表和事务快照 |
| PlanState      | 执行期间   | 执行周期级      | 算子执行算子，负责递归计算和状态维护   |
| TupleTableSlot | 算子间     | 算子执行级      | 算子间数据传递的容器，减少拷贝开销     |

## QueryDesc

```c
typedef struct QueryDesc // a QueryDesc encapsulates everything that the executor needs to execute the query

	PlannedStmt *plannedstmt;  /* planner's output (could be utility, too) */
		struct Plan *planTree;     /* tree of Plan nodes */
			struct Plan *lefttree;     /* input plan tree(s) */
			struct Plan *righttree;

	Snapshot   snapshot;       /* snapshot to use for query */
	DestReceiver *dest;            /* the destination for tuple output */
	TupleDesc	tupDesc;		/* descriptor for result tuples */
	EState	   *estate;			/* executor's query-wide state */
		List *es_range_table; /* List of RangeTblEntry */
		Relation *es_relations; /* Array of per-range-table-entry Relation pointers */
		MemoryContext es_query_cxt; /* per-query context in which EState lives */
		List      *es_tupleTable;  /* List of TupleTableSlots */
		ExprContext *es_per_tuple_exprcontext; /* for per-output-tuple operations, reset for each output tuple*/

	PlanState  *planstate;		/* tree of per-plan-node state */
		ExecProcNodeMtd ExecProcNode;  /* function to return next tuple */
		struct PlanState *lefttree
		struct PlanState *righttree;
```

## SeqScanState

SeqScanState 继承关系

```c
typedef struct SeqScanState
    ScanState	ss;
        PlanState	ps;
        Relation	ss_currentRelation; /* relation being scanned (NULL if none) */
        struct TableScanDescData *ss_currentScanDesc; /* current scan descriptor for scan */
        TupleTableSlot *ss_ScanTupleSlot; /* pointer to slot in tuple table holding scan tuple */
```

## ExecInitNode

```cpp
CreatePortal /* Create unnamed portal to run the query or queries in */
PortalDefineQuery /* A simple subroutine to establish a portal's query */
PortalStart /* Prepare a portal for execution */
	CreateQueryDesc /* Create QueryDesc in portal's context */
    ExecutorStart
        standard_ExecutorStart
            CreateExecutorState
            InitPlan
                planstate = ExecInitNode(plan, estate, eflags);
                    ExecInitSeqScan
                        scanstate->ss.ps.plan = (Plan *) node;
                        scanstate->ss.ps.ExecProcNode = ExecSeqScan; /* ExecProcNode */
                tupType = ExecGetResultType(planstate);
                queryDesc->tupDesc = tupType;
	            queryDesc->planstate = planstate;
    portal->queryDesc = queryDesc
    portal->tupDesc = queryDesc->tupDesc;
    receiver = CreateDestReceiver(dest);

PortalRun /* Run a portal's query or queries */
    MarkPortalActive
        portal->status = PORTAL_ACTIVE;
    PortalRunSelect
        ExecutorRun | tandard_ExecutorRun
            ExecutePlan
            /* It accepts the query descriptor from the traffic cop and executes the query plan */
            /* ... */

PortalDrop /* PORTAL_DEFINED */
```

## `ExecutePlan`

Processes the query plan until we have retrieved 'numberTuples' tuples, moving in the specified direction.

```cpp
/* Loop until we've processed the proper number of tuples from the plan. */
for (;;)
{
    /* Reset the per-output-tuple exprcontext */
    ResetPerTupleExprContext(estate);

    /* Execute the plan and obtain a tuple */
    slot = ExecProcNode(planstate);

    /* send the tuple somewhere */
    dest->receiveSlot(slot, dest)

    /*
     * check our tuple count.. if we've processed the proper number then
     * quit, else loop again and process more tuples.  Zero numberTuples
     * means no limit.
     */
    current_tuple_count++;
    if (numberTuples && numberTuples == current_tuple_count)
        break;
}
```

## `ExecProcNode`

```cpp
ExecProcNode | ExecSeqScan
	ExecScan | ExecScanFetch | SeqNext // executor module
		/* Access + Storage */
		table_scan_getnextslot | heap_getnextslot | heapgettup_pagemode
			heapgetpage
				ReadBufferExtended | ReadBuffer_common
				LockBuffer(buffer, BUFFER_LOCK_SHARE);

				BufferGetPage | BufferGetBlock
					return (Block) (BufferBlocks + ((Size) (buffer - 1)) * BLCKSZ);

				for (lineoff = FirstOffsetNumber; lineoff <= lines; lineoff++)
					PageGetItemId // Returns an item identifier of a page.
						return &((PageHeader) page)->pd_linp[offsetNumber - 1];
					PageGetItem // Retrieves an item on the given page.
						return (Item) (((char *) page) + ItemIdGetOffset(itemId));

					// True if heap tuple satisfies a time qual
					HeapTupleSatisfiesVisibility | HeapTupleSatisfiesMVCC
					HeapCheckForSerializableConflictOut
					scan->rs_vistuples[ntup++] = lineoff;

				LockBuffer(buffer, BUFFER_LOCK_UNLOCK);
```
