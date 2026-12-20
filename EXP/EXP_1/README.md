# 项目一：SQL 语句实践

## 子实验与文件

| 实验 | 内容 | 任务数 | SQL |
| --- | --- | ---: | --- |
| 一 | 数据定义 | 15 | [`EXP_1_1/sql/experiment.sql`](EXP_1_1/sql/experiment.sql) |
| 二 | 数据更新 | 12 | [`EXP_1_2/sql/experiment.sql`](EXP_1_2/sql/experiment.sql) |
| 三 | 数据查询 | 30 | [`EXP_1_3/sql/experiment.sql`](EXP_1_3/sql/experiment.sql) |
| 四 | 视图操作 | 17 | [`EXP_1_4/sql/experiment.sql`](EXP_1_4/sql/experiment.sql) |

每个子目录的 `results/` 里保存了 MySQL 8.4.11（2026-10-11 执行）的记录：

- `summary.json`：逐题 SQL、输出、错误、校验结果和最终表行数
- `task-*.txt`：单题原始输出
- `final-state.sql`：执行结束后的数据库导出

共用建表与样本数据在 [`common/schema.sql`](common/schema.sql) 和 [`common/sample_data.sql`](common/sample_data.sql)，素材取自《项目一 SQL 语句实践》第 2、3 页。整理数据时统一了两处格式：销售表里的 `GN001`/`GN002` 改为与商品表一致的 `GN0001`/`GN0002`；供应商编号统一为小写。

## 数据库划分

实验一要求删除 `BirthYear`，但后续实验还要按出生年份算年龄；同时实验二的删除和涨价会破坏后续查询的初始数据。因此四个实验各自使用独立库，实验二至四重新恢复了 `BirthYear`（视图插入题未指定性别，所以 `Gender` 也允许为 `NULL`）：

| 实验 | 数据库名 |
| --- | --- |
| 一 | `SuperMarket` |
| 二 | `SuperMarket_EXP_2` |
| 三 | `SuperMarket_EXP_3` |
| 四 | `SuperMarket_EXP_4` |

## 需要注意的边界情况

- **外键约束（实验二）**：直接修改被引用的类别主码或删除仍有销售记录的商品会触发 MySQL 错误 `1451`。脚本保留了报错记录，没有关闭外键检查，并附带了先处理子表引用的事务方案。
- **年龄与空结果（实验三、四）**：年龄按执行当年减去出生年份计算。2026 年运行下，22～24 岁查询、低库存、2019 年购买数量大于 5 等条件可能返回空集，脚本用事务内补充临时数据后回滚的方式做了验证。
- **视图更新（实验四）**：题目没要求给 `V_MIS` 加 `WITH CHECK OPTION`，因此通过它插入的 IT 学生会落入基表但在视图里不可见，后续删除也会影响 0 行；另外还单独验证了“力神咖啡”不存在（更新影响 0 行）、连接视图更新（事务回滚）、聚合视图不可更新，以及加了 `CHECK OPTION` 的对照视图拒绝越界插入。

## 复跑脚本

在本目录运行：

```sh
# 仅在目标数据库不存在时执行，不会覆盖已有库
python3 scripts/run_experiment.py
python3 scripts/run_remaining.py
```

默认通过本地 socket 以 `root` 连接 MySQL，可通过环境变量 `MYSQL_BIN` 和 `MYSQL_USER` 切换客户端或用户。另外几点提醒：

- 预期年龄结果对应 2026 年，跨年重跑时需自行核对。
- 实验二至四的 `sql/setup.sql` 用于建表；实验二在第 1 题导入数据，实验三、四在初始化时导入。
- 实验二 SQL 故意包含预期报错语句，直接批量执行会在报错处中断，建议通过脚本逐步执行。
- `final-state.sql` 包含建库/导库语句，恢复前请确认不会覆盖现有环境。
