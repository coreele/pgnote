# delete

![](../../storage/assets/delete.svg)

delete: 标记死亡 + 空间异步回收(vacuum)。

- 逻辑删除 = 写 `t_xmax`：数据依然在磁盘，只是通过 MVCC 逻辑让别人“看不见”。
- 空间回收 = 移动 `upper` 指针：通过 `Pruning` 或 `VACUUM` 把原本被占据的区域划归回 `free space`。

## xmax

执行 `DELETE FROM tb WHERE a = 1;` 时，磁盘上的数据并不会立即消失，而是发生了以下变化：

- 定位：通过索引或全表扫描找到 `a=1` 的那行数据。
- 修改 `t_xmax`：在元组头（`HeapTupleHeader`）中，原本为 0 的 `t_xmax` 被填入了当前执行删除操作的事务 ID。
- 状态标记：`infomask` 会随之更新，记录该元组目前处于“被删除/锁定”的状态，取消标记与 `t_xmax` 相关的 `HEAP_XMAX_INVALID` 使其生效
- 物理现状：
  - `ItemId` 依然是 `LP_NORMAL`，指向地址 `8160`。
  - 元组依然占据着那 28 字节的空间。
  - 可见性判定：后续其他事务再来读时，发现 `t_xmax` 有值且事务已提交，跳过这行。

```c
ExecutePlan | ExecProcNode | ExecProcNodeFirst
    ExecModifyTable
        ExecDelete | ExecDeleteAct
            table_tuple_delete
                heapam_tuple_delete
                    heap_delete
                        compute_new_xmax_infomask
```

## Prune

见：[prune](prune.md)

为防止 Page 空间过早耗尽，当下次有事务访问这个 Page，或者 Page 空间不足时：

- 判断过期：根据 `prune_xid` 判定该元组已经对所有活跃事务都不可见
- 物理抹除：系统直接把 `upper` 到页尾之间的这 28 字节“活元组”进行平移，抹除死元组
- 指针重设：`ItemId` 里的 `off` 被清空或重定向，但保留 `ItemId` 重复使用
- 空间释放：`free space` 区域会由于元组的抹除而物理增大
