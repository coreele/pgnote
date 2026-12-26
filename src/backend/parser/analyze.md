# Analyzer

## Overview

语义分析: 将以 `RawStmt` 节点为根的原始解析树(Parse Tree)，转换为 Query 节点树

- 相关函数: `parse_analyze_fixedparams`
- 核心流程: `RawStmt/parsetree` ----> `parse analysis(analyze.c)` + `ParseState` ----> `Query`

## Structure

`ParseState`: 语义分析的工作上下文，转换 `ParseTree` 为 `Query` 的**临时结构**，生成 `Query` 后丢弃

```cpp
/* State information used during parse analysis */
struct ParseState
{
	const char *p_sourcetext;	/* source text, or NULL if not available */
	List	   *p_rtable;		/* range table so far */
	List	   *p_joinexprs;	/* JoinExprs for RTE_JOIN p_rtable entries */
	List	   *p_joinlist;		/* join items so far (will become FromExpr node's fromlist) */
	List	   *p_namespace;	/* currently-referenceable RTEs (List of ParseNamespaceItem) */
	ParseNamespaceItem *p_target_nsitem;	/* target rel's NSItem, or NULL */
	int			p_next_resno;	/* next targetlist resno to assign */
	/* ... */
};
```

`Query`: 语义分析的产物，一棵可交给优化器的查询树；携带命令类型、`rtable`、`targetList` 等已解析信息，贯穿后续规划与执行

```cpp
typedef struct Query
{
	NodeTag		type;

	CmdType		commandType;	/* select|insert|update|delete|merge|utility */

	/* where did I come from? */
	QuerySource querySource pg_node_attr(query_jumble_ignore);

	/* ... */
	Node	   *utilityStmt;	/* non-null if commandType == CMD_UTILITY */
	/* ... */
	List	   *rtable;			/* list of range table entries */
	/* ... */
	List	   *targetList;		/* target list (of TargetEntry) */
	/* ... */
	Node	   *havingQual;		/* qualifications applied to groups */
	/* ... */
} Query;
```

## TransformSelect

`transformStmt` 处理三种不同 `select`

> `select into` 会被视为 `create table as`，在 `transformOptionalselectInto` 中处理

```c
exec_simple_query | pg_analyze_and_rewrite_fixedparams | pg_analyze_and_rewrite_fixedparams
    parse_analyze_fixedparams
        transformTopLevelStmt | transformOptionalselectInto
            transformStmt
                |   transformValuesClause      /* values (1, 2); */
                |   transformselectStmt        /* select a, b from tb where a = 2; */
                        transformFromClause 		/* from tb */
                        transformTargetList 		/* select a, b */
                        transformWhereClause		/* where a = 2 */
                        transformSortClause
                        transformGroupClause
                        transformDistinctClause
                        transformLimitClause
                        transformWindowDefinitions
                        transformLockingClause
                |   transformSetOperationStmt  /* select a, b from tb union values (1, 2);*/
```

## Case

```sql
drop table if exists tb;
create table tb  as select n AS a, n * 10 AS b, n * 100 AS c FROM generate_series(1, 5) AS n;
select a, b FROM tb where a = 2;
```

## From

```cpp
transformFromClause
	transformFromClauseItem
		transformTableEntry
			addRangeTableEntry
				RangeVar -> parserOpenTable() -> Relation /* Access RelCache */
				/* build RTE */
				pstate->p_rtable = lappend(pstate->p_rtable, rte);
				buildNSItemFromTupleDesc   /* NS = namespace */
```

### Range

| 形态            | 阶段     | 说明          | 生成点                     | 挂载点                      |
| --------------- | -------- | ------------- | -------------------------- | --------------------------- |
| `tb`            | 文本     | 名字          | SQL 字面量                 | —                           |
| `RangeVar`      | 语法     | 解析树表引用  | `gram.y`: `makeRangeVar`   | `SelectStmt.fromClause`     |
| `RangeTblEntry` | 语义     | 作用域表条目  | `addRangeTableEntry`       | `p_rtable` / `Query.rtable` |
| `NamespaceItem` | 名称空间 | 可解析列来源  | `buildNSItemFromTupleDesc` | `p_namespace`               |
| `Var`           | 列绑定   | 列→RTE+属性号 | `makeVar`                  | `targetList` / `qual` …     |
| `RelOptInfo`    | 优化     | 代价与路径    | `build_simple_rel`         | `simple_rel_array`          |
| `Relation`      | 缓存     | 运行时描述符  | `relation_open`            | RelCache                    |
| `pg_class` 等   | 持久     | 目录元数据    | DDL / bootstrap            | 系统目录                    |

```cpp
typedef struct Query
{
    /* ... */
    List   *rtable;  /* list of range table entries: RangeTblEntry */
    /* ... */
} Query;

typedef struct RangeTblEntry
{
    RTEKind     rtekind;  /* Range kind */
    Oid 	    relid; 	  /* OID of the relation */
	char		relkind;  /* relation kind */
    /* ... */
} RangeTblEntry;

typedef enum RTEKind
{
	RTE_RELATION, /* ordinary relation reference */
	RTE_SUBQUERY, /* subquery in FROM */
	RTE_JOIN,     /* join */
	/* ... */
} RTEKind;
```

### Cache

`RelCache` (关系描述符缓存)

- 本质：表的句柄，以动态哈希表存储 `RelationData` (重型对象)
- 内容：封装元组描述、锁信息及存储状态，是内核操作表的物理入口
- 约束：底层物理检索仅支持 `relid` 唯一键【无法直接通过 `RangeVar` 检索】

`SysCache` (系统元组缓存)

- 缓存：建立在系统表唯一索引（常用索引）之上的内存哈希缓存
- 封装：`CatCTup`，封装了来自基表的完整元组（Heap Tuple）
- 优势：无需“回表”。一旦命中，直接返回指向内存副本的指针，性能比索引扫描快数十倍

`pg_class` 上的索引：

```sql
"pg_class_oid_index" PRIMARY KEY, btree (oid)
"pg_class_relname_nsp_index" UNIQUE CONSTRAINT, btree (relname, relnamespace)
```

对应的 `SysCache` 缓存：

```c
SysCache[RELOID]
SysCache[RELNAMENSP]
```

### Relation

`RangeVar` --> `relid` --> `Relation`

```cpp
parserOpenTable /* parser/parse_relation.c: parser support routines dealing with relations */
	table_openrv_extended /* access/table/table.c: Generic routines for table related code*/
		relation_openrv_extended /* access/common/relation.c: Generic relation related routines */
			relOid = RangeVarGetRelidExtended /* catlog/namespace.c: searching namespaces */
			relation_open(relOid) /* access/common/relation.c: open any relation by relation OID */
				Relation	rd;
				RelationIdCacheLookup /* utils/cache/relcache.c: Lookup a reldesc by OID */
				RelationIncrementReferenceCount
				return rd;
```

`RangeVarGetRelidExtended`: Relname -> Relid

```cpp
RangeVarGetRelidExtended
	RelnameGetRelid
		get_relname_relid  /* utils/cache/lsyscache.c: routines for common queries in system catalog cache */
			GetSysCacheOid /* utils/cache/syscache.c: System cache management routines*/
				tuple = SearchSysCache /* get tuple */
					SearchCatCache /* utils/cache/catcache.c: System catalog cache for tuples matching a key*/
						SearchCatCacheInternal /* hash and iterate */
				return heap_getattr(tuple, oidcol, ...);
```

系统目录缓存管理抽象层次：

- `lsyscache.c`: 封装 `syscache` 的轻量 API
- `syscache.c`: 逻辑索引缓存管理层
- `catcache.c`: 底层元组缓存实现

### Namespace

`buildNSItemFromTupleDesc`

别名形式

1. `select a as x, b as y from tb;`
2. `select x, y, c from tb as t(x, y);`（仅 PG 支持）

在 PostgreSQL 中，这两种方式分别对应 **“投影别名”** 和 **“数据源别名”**。

| 形式           | 语法示例             | 生效阶段            | 核心作用                     |
| -------------- | -------------------- | ------------------- | ---------------------------- |
| **投影别名**   | `select a AS x ...`  | **输出层** (Output) | **修饰性**：重命名输出列     |
| **数据源别名** | `FROM tb AS t(x, y)` | **输入层** (Input)  | **结构性**：重定义表结构标识 |

为什么需要数据源别名?

1. 无名源：VALUES / 子查询没有表名、列名，不写别名就无法在 WHERE 里引用

```sql
select a from (values (1), (2), (3)) as t(a) where a < 3;
```

2. 输入侧改名：后面 WHERE / JOIN 都用新名；投影 `AS` 只改输出标题，WHERE 仍要写原列名

```sql
-- 投影别名：WHERE 仍写 a
select a as x from tb where a < 3;

-- 数据源别名：WHERE / SELECT 都写 x
select x from tb as t(x, y) where x < 3;
```

3. 长名变短名：列名很长时，FROM 处一次性缩短，后面少打字

```sql
select id, amt
from order_detail_fact as t(id, amt)
where amt > 100;
-- 等价于反复写 order_detail_fact.customer_order_id / order_amount ...
```

`buildRelationAliases` 把用户别名与原列名合成完整 `Alias` 写入 RTE.`eref`；未列出的列保留原名。查列扫的就是 `eref->colnames`：

```text
from tb as t(x, y)  →  eref: x, y, c（c 未改名）
                         |  |  |
                         v  v  v
                     tb: a, b, c
```

## Target

`qry->targetList = transformTargetList`

```cpp
transformTargetList /* parser/parse_target.c */
	transformTargetEntry
		transformExpr --> expr/* parser/parser_expr.c */
			transformExprRecurse
				transformColumnRef
					colNameToVar /* parser/parser_relation.c*/
						scanNSItemForColumn
							scanRTEForColumn /* Scan the nsitem's column names (or aliases) for a match */
								foreach(c, eref->colnames) /* Scan the user column names (or aliases) for a match */
								specialAttNum(colname) /* quick check to see if name could be a system column */
									SystemAttributeByName /* ctid, xmin, cmin, xmax, cmax, tableoid */
								SearchSysCacheExists2
							makeVar
		makeTargetEntry
			tle->expr, tle->resno, tle->resname
			return TargetEntry
		FigureColname
		makeTargetEntry /* creates a TargetEntry node */
```

## Where

`where a = 2` ---> `qual = transformWhereClause`

操作符元数据查询，`pg_operator` 元数据中重点关注

```sql
select * from pg_operator where oprname = '=';

select * from pg_operator where oid = 96;

select * from pg_type where oid = 23;
```

- `prname`: 操作符名称
- `oprleft`: 左操作符类型oid
- `oprright`: 右操作符类型oid
- `oprcode`: 操作符的函数实现

`transformWhereClause`:

```cpp
transformWhereClause
	transformExpr
		transformExprRecurse
			transformAExprOp
				lexpr = transformExprRecurse(pstate, lexpr);
					transformColumnRef
				rexpr = transformExprRecurse(pstate, rexpr);
					make_const
				make_op
					oper(pstate, opname, ltypeId, rtypeId, false, location);
						make_oper_cache_key
						find_oper_cache_entry
				result->opno = oprid(tup); /* pg_operator: oid=96 | oprname='=' | oprcode='int4eq' */
				result->opfuncid = opform->oprcode; /*op_proc: oid=65 | proname='int4eq' */
				result->args = args

qry->jointree = makeFromExpr(pstate->p_joinlist, qual);
```

## Hook

```c
/* Hook for plugins to get control at end of parse analysis */
typedef void (*post_parse_analyze_hook_type) (ParseState *pstate,
											  Query *query,
											  JumbleState *jstate);

/* Hook for plugins to get control at end of parse analysis */
post_parse_analyze_hook_type post_parse_analyze_hook = NULL;
```

常见用途

- 前置拦截：拦无 `WHERE` 的写操作、禁用高危函数
- 查询改写：改 `Query` 补过滤或重写（注意 Plan Cache）
- 审计血缘：按 OID 统计表/列访问，比正则准
- 指标对齐：登记指纹，串联规划与执行统计
