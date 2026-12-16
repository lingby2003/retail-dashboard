# 加拿大零售大盘经营诊断（SQL + 交互式可视化）

基于公开电商数据集完成的端到端数据分析项目：**CSV 下载 → SQLite 入库 → SQL 清洗建视图 → 8 段分析查询 → 单文件可视化大屏**。

## 核心结论

> 4 年里销售额 C$3.44M → C$4.21M 来回横盘，2012 年回升 8.2%，但毛利率从 11.10% 跌到 **9.19%（四年最低）**。规模涨回来了，利润质量没有。钱被三件事吃掉：**折扣阶梯、大件陆运、Furniture 家具**。

| 指标 | 数值 |
|---|---|
| 总销售额 | C$14.92M（8,399 条明细） |
| 订单数 / 客单价 | 5,496 单 / C$2,714 |
| 毛利率 | 10.20%（利润 C$1.52M） |
| 亏损明细占比 | 50.8%（亏损合计 -C$1.10M） |
| 客户复购率 | 98.6%（795 个客户中 784 个下过 2 单以上） |

## 数据来源

- 原始公开样本：Global Superstore（Kaggle 同名数据集，字段同源）
  - Kaggle 数据集页：<https://www.kaggle.com/datasets/fatihilhan/global-superstore-dataset>
  - 本项目实际下载的 CSV：<https://github.com/BigDataGal/Python-for-Data-Science/blob/master/Superstore-Sales.csv>
- 数据范围：2009-01-01 ~ 2012-09-09，加拿大市场子集，8,399 行 × 21 列，币种 CAD
- 说明：本项目**未使用任何公司内部数据**，全部为公开样本，处理链路可从零复现

## 分析链路

1. `01_分析.sql`
   - 建视图 `superstore_clean`：全字段 CAST、`INSTR` + `SUBSTR` 解析 MM/DD/YYYY 日期、`JULIANDAY` 计算发货时长、`CASE WHEN` 划分折扣档与亏损标记
   - 8 段查询：KPI 总览、48 个月趋势、折扣分档毛利、发货方式毛利、品类占比、区域 × 品类矩阵、亏损子类、客户复购自连接
2. 出数：按 `-- @name` 标记切段执行，导出 JSON 供前端使用
3. 出图：单文件 HTML + ECharts（CDN 引入），数据以 JSON 内嵌，**双击即开、断网也出数**

## SQL 语法覆盖（18 个）

`SELECT` / `WHERE` / `ORDER BY` / `GROUP BY` / `CAST` / `CASE WHEN` / `UNION ALL` / 子查询算占比 / `WITH` CTE / `INNER JOIN` 自连接 / `ROW_NUMBER` / `RANK` / `PARTITION BY` / `SUBSTR` / `INSTR` / `STRFTIME` / `JULIANDAY` / `LIMIT` + `DISTINCT`

## 页面结构

5 张 KPI 卡 → 销售额与毛利率双轴趋势 → 折扣阶梯毛利 → 发货方式毛利 → 品类环形 → 区域 × 品类热力图 → 7 条业务洞察 → 口径说明

## 口径与限制（诚实说明）

- 毛利率 = SUM(Profit) / SUM(Sales)，为明细行加权，不是各行毛利率的简单平均
- 数据集**不含流量/会话字段，无法计算真实转化率**，因此第 5 张 KPI 用「亏损明细占比」替代，未编造数据
- 折扣 10%+ 一档仅 5 条明细，柱状图中的负毛利只作趋势参考
- 地区层级为加拿大省份（Province）与区域（Region）两级

## 复现步骤

```bash
python 02_出数供前端.py     # SQL -> dashboard_data.json
python 04_打包HTML.py       # 模板 + 数据 -> 单文件 HTML
```

## 作者

陈艺纯 · 2026 届应用日语 · 求职方向：B2B 运营 / 电商运营 / AI 应用运营