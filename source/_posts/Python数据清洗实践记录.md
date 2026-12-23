---
title: Python 数据清洗实践记录
date: 2026-12-23 11:20:00
updated: 2026-12-24 05:40:00
categories:
  - 数据实践
tags:
  - Python
  - 数据清洗
  - pandas
  - 上海餐饮
  - 劳动实践
description: 从 96,399 行原始数据到 64,028 行可用数据：记录六个清洗任务、手工清洗与脚本自动化清洗的对比及个人思考，并附清洗前后各前 50 行数据样例。
permalink: 2026/12/23/python-data-cleaning-practice/
cover: /img/cover-data.svg
top_img: /img/cover-data.svg
---

在劳动教育课程中，我结合《Python 程序设计》完成了一次完整的数据清洗实践：把 96,399 行、11 列的上海餐饮原始数据，整理成 64,028 行、9 列的可用数据。这篇记录把主要步骤、手工清洗与自动化清洗的对比、个人思考以及清洗前后的数据样例（各前 50 行）完整地留下来。

<div class="data-actions">
  <a href="/shanghai-food/">打开清洗结果在线数据表（64,028 行）</a>
  <a class="data-actions-secondary" href="/downloads/shanghai_restaurant_cleaned.csv">下载清洗后的 CSV</a>
</div>

## 一、原始数据：一份“脏”在哪里的表

原始文件是《上海餐饮数据(1).csv》，共 **96,399 行、11 列**，字段为：类别、行政区、点评数、口味、环境、服务、人均消费、城市、Lng、Lat、评级。初步探查后，问题主要集中在六个方面：

- **无效列**：“评级”整列为空；“城市”所有行都是“上海市”，是常量列，不携带信息；
- **格式不统一**：96,255 行（占 99.85%）的“行政区”取值前面带有一个空格，例如“ 浦东新区”与“浦东新区”会被当成两个不同的区；
- **重复记录**：既有所有字段都相同的完全重复行，也有“类别 + 行政区 + 经纬度”相同、需要按业务规则去重的记录；
- **缺失值**：“类别”缺失 141 行，“行政区”缺失 144 行；
- **伪缺失值**：“口味、环境、服务”三项评分中出现了大量 0 分，而评分范围本应是 4～9 分左右，这里的 0 不是真实打分，而是“未评分/未录入”；
- **异常坐标**：存在少量经纬度明显不在上海范围内的记录。

<div class="data-callout">
<strong>关于“人均消费为 0”：</strong>任务要求只把三项评分中的 0 当作伪缺失值处理；人均消费的 0 可能是免费、未标价或平台未收录，因此保留原值不填充。后文统计人均消费时按“大于 0”的口径单独说明。
</div>

## 二、数据清洗的六个步骤

完整脚本见提交的 `result.py`，核心使用 pandas 完成。每一步都在控制台打印处理前后的行数，便于复核。

### 任务 1：数据读取与初步探查

读取时指定 `encoding="utf-8-sig"` 以正确处理中文表头，并先用 `df.copy()` 创建副本，保证原始数据不被修改。

```python
df = pd.read_csv("上海餐饮数据(1).csv", encoding="utf-8-sig")
df_clean = df.copy()
print("原始数据总行数：", len(df_clean))   # 96399
```

### 任务 2：无效字段与格式处理

用 `dropna(axis=1, how="all")` 删除全空列“评级”，删除常量列“城市”，再用 `str.strip()` 去掉“行政区”前后空格。处理后仍是 96,399 行，列数由 11 列减少为 9 列。

```python
df_clean = df_clean.dropna(axis=1, how="all")
df_clean = df_clean.drop(columns=["城市"])
df_clean["行政区"] = df_clean["行政区"].str.strip()
```

### 任务 3：重复数据处理

先用 `drop_duplicates()` 删除全字段完全重复行，共删除 **18,714 行**，剩余 **77,685 行**；再按指定业务字段 `subset=["类别","行政区","Lng","Lat"]` 去重。去重前先按“信息完整程度”（非空字段数量）从高到低排序，再用 `keep="first"` 优先保留信息更完整的记录，共删除 **13,531 行**，剩余 **64,154 行**。

```python
df_clean = df_clean.drop_duplicates()
df_clean["_信息完整度"] = df_clean.notna().sum(axis=1)
df_clean = df_clean.sort_values("_信息完整度", ascending=False, kind="stable")
df_clean = df_clean.drop_duplicates(subset=["类别", "行政区", "Lng", "Lat"], keep="first")
```

### 任务 4：缺失值与伪缺失值处理

“类别”缺失 114 行、“行政区”缺失 116 行（两类缺失有重叠），用 `dropna(subset=["类别","行政区"])` 直接删除缺失行，合计减少 117 行，剩余 **64,037 行**。

三项评分中的 0 属于伪缺失值：先 `replace(0, np.nan)` 替换为空值，再用该字段的有效评分中位数填充。其中口味、环境、服务各有 **12,819 个 0 值**，剔除 0 后的中位数分别为 **7.3、7.2、7.3**。

```python
df_clean = df_clean.dropna(subset=["类别", "行政区"])
for col in ["口味", "环境", "服务"]:
    df_clean[col] = df_clean[col].replace(0, np.nan)
    df_clean[col] = df_clean[col].fillna(df_clean[col].median())
```

### 任务 5：异常值处理

只保留上海范围内的经纬度：`Lng` 在 120.85～122.12 之间、`Lat` 在 30.68～31.88 之间。共过滤掉 **9 行**越界坐标，剩余 **64,028 行**。

```python
df_clean = df_clean[(df_clean["Lng"] >= 120.85) & (df_clean["Lng"] <= 122.12)
                    & (df_clean["Lat"] >= 30.68) & (df_clean["Lat"] <= 31.88)]
```

### 任务 6：数据导出与统计

用 `to_excel()` 与 `to_csv(index=False, encoding="utf-8-sig")` 分别导出《上海餐饮_清洗后.xlsx》和《上海餐饮_清洗后.csv》。一次运行从读取到导出耗时约 6.5 秒，各阶段行数变化如下：

| 阶段 | 处理内容 | 处理后行数 | 行数变化 |
| --- | --- | ---: | ---: |
| 任务 1 | 读取原始数据（11 列） | 96,399 | — |
| 任务 2 | 删除全空列“评级”、常量列“城市”，去除行政区空格 | 96,399 | 0（列数 11 → 9） |
| 任务 3 | 删除全字段完全重复行 | 77,685 | −18,714 |
| 任务 3 | 按业务字段【类别、行政区、Lng、Lat】去重 | 64,154 | −13,531 |
| 任务 4 | 删除类别、行政区缺失行 | 64,037 | −117 |
| 任务 4 | 评分伪缺失值（0）用中位数填充 | 64,037 | 0（仅修改数值） |
| 任务 5 | 过滤超出上海经纬度范围的记录 | 64,028 | −9 |
| 任务 6 | 导出 xlsx 与 csv | **64,028** | 最终结果 |

## 三、清洗前后数据样例（各前 50 行）

下面两张表分别是原始数据与清洗后数据的前 50 行，字段统一展示为 9 个核心列（原始表另有常量列“城市”和全空列“评级”，为便于对照未列出；经纬度保留 6 位小数）。原始数据中有 96,255 行（占 99.85%）的“行政区”前面带有一个空格，为便于阅读，样例表按去除空格后的文字展示；<span class="zero">红色数字</span> 表示评分为 0 的伪缺失值。

### 清洗前：原始数据前 50 行

<div class="sample-table"><table><thead><tr><th>序号</th><th>类别</th><th>行政区</th><th>点评数</th><th>口味</th><th>环境</th><th>服务</th><th>人均消费</th><th>Lng</th><th>Lat</th></tr></thead><tbody><tr><td class="idx">1</td><td>烧烤</td><td>浦东新区</td><td>176</td><td>8.0</td><td>8.6</td><td>7.9</td><td>124</td><td>121.967860</td><td>30.884477</td></tr><tr><td class="idx">2</td><td>美食</td><td>闵行区</td><td>2</td><td>6.1</td><td>6.5</td><td>6.3</td><td>0</td><td>121.967781</td><td>30.883818</td></tr><tr><td class="idx">3</td><td>粤菜</td><td>浦东新区</td><td>141</td><td>6.7</td><td>7.2</td><td>6.6</td><td>141</td><td>121.933142</td><td>30.893224</td></tr><tr><td class="idx">4</td><td>海鲜</td><td>浦东新区</td><td>76</td><td>7.2</td><td>7.2</td><td>7.3</td><td>148</td><td>121.926062</td><td>30.899868</td></tr><tr><td class="idx">5</td><td>烧烤</td><td>浦东新区</td><td>600</td><td>7.2</td><td>7.6</td><td>7.0</td><td>143</td><td>121.925877</td><td>30.901100</td></tr><tr><td class="idx">6</td><td>本菜</td><td>嘉定区</td><td>69</td><td>8.2</td><td>8.9</td><td>8.4</td><td>66</td><td>121.925866</td><td>30.906384</td></tr><tr><td class="idx">7</td><td>本菜</td><td>嘉定区</td><td>69</td><td>8.2</td><td>8.9</td><td>8.4</td><td>66</td><td>121.925866</td><td>30.906384</td></tr><tr><td class="idx">8</td><td>浙菜</td><td>浦东新区</td><td>21</td><td>7.0</td><td>7.0</td><td>6.9</td><td>146</td><td>121.923567</td><td>30.900464</td></tr><tr><td class="idx">9</td><td>海鲜</td><td>浦东新区</td><td>46</td><td>6.1</td><td>6.2</td><td>6.0</td><td>77</td><td>121.922624</td><td>30.899486</td></tr><tr><td class="idx">10</td><td>烧烤</td><td>浦东新区</td><td>4</td><td>6.9</td><td>6.9</td><td>6.9</td><td>0</td><td>121.922592</td><td>30.899010</td></tr><tr><td class="idx">11</td><td>浙菜</td><td>浦东新区</td><td>54</td><td>7.1</td><td>7.1</td><td>7.0</td><td>50</td><td>121.922503</td><td>30.901877</td></tr><tr><td class="idx">12</td><td>快餐</td><td>浦东新区</td><td>50</td><td>6.8</td><td>7.0</td><td>6.9</td><td>31</td><td>121.922031</td><td>30.898962</td></tr><tr><td class="idx">13</td><td>西餐</td><td>浦东新区</td><td>1321</td><td>8.5</td><td>8.3</td><td>7.8</td><td>70</td><td>121.921863</td><td>30.898837</td></tr><tr><td class="idx">14</td><td>西餐</td><td>浦东新区</td><td>1321</td><td>8.5</td><td>8.3</td><td>7.8</td><td>70</td><td>121.921863</td><td>30.898837</td></tr><tr><td class="idx">15</td><td>西餐</td><td>浦东新区</td><td>636</td><td>7.6</td><td>9.1</td><td>8.0</td><td>68</td><td>121.921295</td><td>30.898409</td></tr><tr><td class="idx">16</td><td>西餐</td><td>浦东新区</td><td>636</td><td>7.6</td><td>9.1</td><td>8.0</td><td>68</td><td>121.921295</td><td>30.898409</td></tr><tr><td class="idx">17</td><td>西餐</td><td>浦东新区</td><td>4</td><td>7.1</td><td>7.1</td><td>7.1</td><td>0</td><td>121.921241</td><td>30.898657</td></tr><tr><td class="idx">18</td><td>粤菜</td><td>浦东新区</td><td>1421</td><td>7.4</td><td>7.7</td><td>7.5</td><td>108</td><td>121.921120</td><td>30.901170</td></tr><tr><td class="idx">19</td><td>料理</td><td>浦东新区</td><td>251</td><td>7.7</td><td>7.4</td><td>7.8</td><td>83</td><td>121.920953</td><td>30.901101</td></tr><tr><td class="idx">20</td><td>海鲜</td><td>浦东新区</td><td>336</td><td>7.5</td><td>7.5</td><td>7.3</td><td>121</td><td>121.920795</td><td>30.901221</td></tr><tr><td class="idx">21</td><td>疆菜</td><td>浦东新区</td><td>1</td><td>6.9</td><td>6.9</td><td>6.9</td><td>0</td><td>121.920671</td><td>30.900343</td></tr><tr><td class="idx">22</td><td>北菜</td><td>浦东新区</td><td>0</td><td><span class="zero">0.0</span></td><td><span class="zero">0.0</span></td><td><span class="zero">0.0</span></td><td>0</td><td>121.920559</td><td>30.903995</td></tr><tr><td class="idx">23</td><td>北菜</td><td>浦东新区</td><td>0</td><td><span class="zero">0.0</span></td><td><span class="zero">0.0</span></td><td><span class="zero">0.0</span></td><td>0</td><td>121.920559</td><td>30.903995</td></tr><tr><td class="idx">24</td><td>浙菜</td><td>浦东新区</td><td>302</td><td>7.2</td><td>7.0</td><td>6.8</td><td>75</td><td>121.920455</td><td>30.901060</td></tr><tr><td class="idx">25</td><td>美食</td><td>浦东新区</td><td>1</td><td>7.2</td><td>6.8</td><td>6.8</td><td>0</td><td>121.920455</td><td>30.900863</td></tr><tr><td class="idx">26</td><td>快餐</td><td>浦东新区</td><td>10</td><td>7.5</td><td>7.5</td><td>7.6</td><td>0</td><td>121.920438</td><td>30.900504</td></tr><tr><td class="idx">27</td><td>浙菜</td><td>浦东新区</td><td>243</td><td>7.9</td><td>7.5</td><td>7.3</td><td>64</td><td>121.920309</td><td>30.899585</td></tr><tr><td class="idx">28</td><td>啡厅</td><td>浦东新区</td><td>121</td><td>6.6</td><td>6.9</td><td>6.6</td><td>55</td><td>121.920272</td><td>30.899264</td></tr><tr><td class="idx">29</td><td>快餐</td><td>浦东新区</td><td>41</td><td>6.5</td><td>6.5</td><td>6.5</td><td>28</td><td>121.920216</td><td>30.898290</td></tr><tr><td class="idx">30</td><td>料理</td><td>浦东新区</td><td>62</td><td>7.7</td><td>7.7</td><td>7.7</td><td>92</td><td>121.920213</td><td>30.899526</td></tr><tr><td class="idx">31</td><td>粤菜</td><td>浦东新区</td><td>115</td><td>6.2</td><td>6.3</td><td>6.4</td><td>77</td><td>121.920209</td><td>30.899104</td></tr><tr><td class="idx">32</td><td>火锅</td><td>浦东新区</td><td>259</td><td>6.8</td><td>6.9</td><td>6.8</td><td>92</td><td>121.920188</td><td>30.899081</td></tr><tr><td class="idx">33</td><td>湘菜</td><td>浦东新区</td><td>606</td><td>7.2</td><td>7.3</td><td>7.2</td><td>64</td><td>121.920108</td><td>30.897873</td></tr><tr><td class="idx">34</td><td>浙菜</td><td>浦东新区</td><td>335</td><td>6.9</td><td>7.2</td><td>7.1</td><td>78</td><td>121.919790</td><td>30.905240</td></tr><tr><td class="idx">35</td><td>啡厅</td><td>浦东新区</td><td>13</td><td>7.5</td><td>7.5</td><td>7.5</td><td>0</td><td>121.917851</td><td>30.885967</td></tr><tr><td class="idx">36</td><td>本菜</td><td>浦东新区</td><td>0</td><td><span class="zero">0.0</span></td><td><span class="zero">0.0</span></td><td><span class="zero">0.0</span></td><td>0</td><td>121.917602</td><td>30.887436</td></tr><tr><td class="idx">37</td><td>美食</td><td>浦东新区</td><td>4</td><td>7.4</td><td>7.2</td><td>7.4</td><td>0</td><td>121.917028</td><td>30.883542</td></tr><tr><td class="idx">38</td><td>海鲜</td><td>浦东新区</td><td>43</td><td>7.3</td><td>7.3</td><td>7.4</td><td>95</td><td>121.916617</td><td>30.887322</td></tr><tr><td class="idx">39</td><td>粤菜</td><td>浦东新区</td><td>0</td><td><span class="zero">0.0</span></td><td><span class="zero">0.0</span></td><td><span class="zero">0.0</span></td><td>0</td><td>121.916605</td><td>30.886346</td></tr><tr><td class="idx">40</td><td>海鲜</td><td>浦东新区</td><td>9</td><td>7.4</td><td>7.6</td><td>7.6</td><td>0</td><td>121.916593</td><td>30.887316</td></tr><tr><td class="idx">41</td><td>快餐</td><td>浦东新区</td><td>6</td><td>7.7</td><td>7.4</td><td>7.7</td><td>0</td><td>121.916129</td><td>30.886558</td></tr><tr><td class="idx">42</td><td>疆菜</td><td>浦东新区</td><td>4</td><td>6.0</td><td>6.0</td><td>6.0</td><td>0</td><td>121.916129</td><td>30.886558</td></tr><tr><td class="idx">43</td><td>美食</td><td>浦东新区</td><td>19</td><td>7.0</td><td>6.9</td><td>7.0</td><td>52</td><td>121.915900</td><td>30.884545</td></tr><tr><td class="idx">44</td><td>川菜</td><td>浦东新区</td><td>8</td><td>7.2</td><td>7.2</td><td>7.3</td><td>0</td><td>121.915887</td><td>30.887214</td></tr><tr><td class="idx">45</td><td>火锅</td><td>浦东新区</td><td>483</td><td>8.4</td><td>8.3</td><td>8.4</td><td>94</td><td>121.915887</td><td>30.887214</td></tr><tr><td class="idx">46</td><td>火锅</td><td>浦东新区</td><td>9</td><td>7.4</td><td>7.1</td><td>7.1</td><td>0</td><td>121.915887</td><td>30.887214</td></tr><tr><td class="idx">47</td><td>助餐</td><td>浦东新区</td><td>60</td><td>7.0</td><td>7.7</td><td>7.6</td><td>282</td><td>121.915887</td><td>30.887214</td></tr><tr><td class="idx">48</td><td>烧烤</td><td>浦东新区</td><td>0</td><td><span class="zero">0.0</span></td><td><span class="zero">0.0</span></td><td><span class="zero">0.0</span></td><td>0</td><td>121.915887</td><td>30.887214</td></tr><tr><td class="idx">49</td><td>美食</td><td>浦东新区</td><td>13</td><td>7.5</td><td>7.5</td><td>7.5</td><td>0</td><td>121.915887</td><td>30.887214</td></tr><tr><td class="idx">50</td><td>啡厅</td><td>浦东新区</td><td>166</td><td>7.0</td><td>7.6</td><td>6.9</td><td>81</td><td>121.915887</td><td>30.887214</td></tr></tbody></table></div>

<p class="sample-note">样例观察：第 6、7 行所有字段完全相同，属于完全重复记录（第 13、14 行，第 15、16 行等也完全相同）；第 22、23、36、39、48 行的口味、环境、服务均为 0；第 2、5 行的人均消费为 0，属于需要保留并说明口径的值。原始数据中“行政区”前的空格已在展示时隐去。</p>

### 清洗后：清洗结果前 50 行

<div class="sample-table"><table><thead><tr><th>序号</th><th>类别</th><th>行政区</th><th>点评数</th><th>口味</th><th>环境</th><th>服务</th><th>人均消费</th><th>Lng</th><th>Lat</th></tr></thead><tbody><tr><td class="idx">1</td><td>烧烤</td><td>浦东新区</td><td>176</td><td>8.0</td><td>8.6</td><td>7.9</td><td>124</td><td>121.967860</td><td>30.884477</td></tr><tr><td class="idx">2</td><td>美食</td><td>闵行区</td><td>2</td><td>6.1</td><td>6.5</td><td>6.3</td><td>0</td><td>121.967781</td><td>30.883818</td></tr><tr><td class="idx">3</td><td>粤菜</td><td>浦东新区</td><td>141</td><td>6.7</td><td>7.2</td><td>6.6</td><td>141</td><td>121.933142</td><td>30.893224</td></tr><tr><td class="idx">4</td><td>海鲜</td><td>浦东新区</td><td>76</td><td>7.2</td><td>7.2</td><td>7.3</td><td>148</td><td>121.926062</td><td>30.899868</td></tr><tr><td class="idx">5</td><td>烧烤</td><td>浦东新区</td><td>600</td><td>7.2</td><td>7.6</td><td>7.0</td><td>143</td><td>121.925877</td><td>30.901100</td></tr><tr><td class="idx">6</td><td>本菜</td><td>嘉定区</td><td>69</td><td>8.2</td><td>8.9</td><td>8.4</td><td>66</td><td>121.925866</td><td>30.906384</td></tr><tr><td class="idx">7</td><td>浙菜</td><td>浦东新区</td><td>21</td><td>7.0</td><td>7.0</td><td>6.9</td><td>146</td><td>121.923567</td><td>30.900464</td></tr><tr><td class="idx">8</td><td>海鲜</td><td>浦东新区</td><td>46</td><td>6.1</td><td>6.2</td><td>6.0</td><td>77</td><td>121.922624</td><td>30.899486</td></tr><tr><td class="idx">9</td><td>烧烤</td><td>浦东新区</td><td>4</td><td>6.9</td><td>6.9</td><td>6.9</td><td>0</td><td>121.922592</td><td>30.899010</td></tr><tr><td class="idx">10</td><td>浙菜</td><td>浦东新区</td><td>54</td><td>7.1</td><td>7.1</td><td>7.0</td><td>50</td><td>121.922503</td><td>30.901877</td></tr><tr><td class="idx">11</td><td>快餐</td><td>浦东新区</td><td>50</td><td>6.8</td><td>7.0</td><td>6.9</td><td>31</td><td>121.922031</td><td>30.898962</td></tr><tr><td class="idx">12</td><td>西餐</td><td>浦东新区</td><td>1321</td><td>8.5</td><td>8.3</td><td>7.8</td><td>70</td><td>121.921863</td><td>30.898837</td></tr><tr><td class="idx">13</td><td>西餐</td><td>浦东新区</td><td>636</td><td>7.6</td><td>9.1</td><td>8.0</td><td>68</td><td>121.921295</td><td>30.898409</td></tr><tr><td class="idx">14</td><td>西餐</td><td>浦东新区</td><td>4</td><td>7.1</td><td>7.1</td><td>7.1</td><td>0</td><td>121.921241</td><td>30.898657</td></tr><tr><td class="idx">15</td><td>粤菜</td><td>浦东新区</td><td>1421</td><td>7.4</td><td>7.7</td><td>7.5</td><td>108</td><td>121.921120</td><td>30.901170</td></tr><tr><td class="idx">16</td><td>料理</td><td>浦东新区</td><td>251</td><td>7.7</td><td>7.4</td><td>7.8</td><td>83</td><td>121.920953</td><td>30.901101</td></tr><tr><td class="idx">17</td><td>海鲜</td><td>浦东新区</td><td>336</td><td>7.5</td><td>7.5</td><td>7.3</td><td>121</td><td>121.920795</td><td>30.901221</td></tr><tr><td class="idx">18</td><td>疆菜</td><td>浦东新区</td><td>1</td><td>6.9</td><td>6.9</td><td>6.9</td><td>0</td><td>121.920671</td><td>30.900343</td></tr><tr><td class="idx">19</td><td>北菜</td><td>浦东新区</td><td>0</td><td>7.3</td><td>7.2</td><td>7.3</td><td>0</td><td>121.920559</td><td>30.903995</td></tr><tr><td class="idx">20</td><td>浙菜</td><td>浦东新区</td><td>302</td><td>7.2</td><td>7.0</td><td>6.8</td><td>75</td><td>121.920455</td><td>30.901060</td></tr><tr><td class="idx">21</td><td>美食</td><td>浦东新区</td><td>1</td><td>7.2</td><td>6.8</td><td>6.8</td><td>0</td><td>121.920455</td><td>30.900863</td></tr><tr><td class="idx">22</td><td>快餐</td><td>浦东新区</td><td>10</td><td>7.5</td><td>7.5</td><td>7.6</td><td>0</td><td>121.920438</td><td>30.900504</td></tr><tr><td class="idx">23</td><td>浙菜</td><td>浦东新区</td><td>243</td><td>7.9</td><td>7.5</td><td>7.3</td><td>64</td><td>121.920309</td><td>30.899585</td></tr><tr><td class="idx">24</td><td>啡厅</td><td>浦东新区</td><td>121</td><td>6.6</td><td>6.9</td><td>6.6</td><td>55</td><td>121.920272</td><td>30.899264</td></tr><tr><td class="idx">25</td><td>快餐</td><td>浦东新区</td><td>41</td><td>6.5</td><td>6.5</td><td>6.5</td><td>28</td><td>121.920216</td><td>30.898290</td></tr><tr><td class="idx">26</td><td>料理</td><td>浦东新区</td><td>62</td><td>7.7</td><td>7.7</td><td>7.7</td><td>92</td><td>121.920213</td><td>30.899526</td></tr><tr><td class="idx">27</td><td>粤菜</td><td>浦东新区</td><td>115</td><td>6.2</td><td>6.3</td><td>6.4</td><td>77</td><td>121.920209</td><td>30.899104</td></tr><tr><td class="idx">28</td><td>火锅</td><td>浦东新区</td><td>259</td><td>6.8</td><td>6.9</td><td>6.8</td><td>92</td><td>121.920188</td><td>30.899081</td></tr><tr><td class="idx">29</td><td>湘菜</td><td>浦东新区</td><td>606</td><td>7.2</td><td>7.3</td><td>7.2</td><td>64</td><td>121.920108</td><td>30.897873</td></tr><tr><td class="idx">30</td><td>浙菜</td><td>浦东新区</td><td>335</td><td>6.9</td><td>7.2</td><td>7.1</td><td>78</td><td>121.919790</td><td>30.905240</td></tr><tr><td class="idx">31</td><td>啡厅</td><td>浦东新区</td><td>13</td><td>7.5</td><td>7.5</td><td>7.5</td><td>0</td><td>121.917851</td><td>30.885967</td></tr><tr><td class="idx">32</td><td>本菜</td><td>浦东新区</td><td>0</td><td>7.3</td><td>7.2</td><td>7.3</td><td>0</td><td>121.917602</td><td>30.887436</td></tr><tr><td class="idx">33</td><td>美食</td><td>浦东新区</td><td>4</td><td>7.4</td><td>7.2</td><td>7.4</td><td>0</td><td>121.917028</td><td>30.883542</td></tr><tr><td class="idx">34</td><td>海鲜</td><td>浦东新区</td><td>43</td><td>7.3</td><td>7.3</td><td>7.4</td><td>95</td><td>121.916617</td><td>30.887322</td></tr><tr><td class="idx">35</td><td>粤菜</td><td>浦东新区</td><td>0</td><td>7.3</td><td>7.2</td><td>7.3</td><td>0</td><td>121.916605</td><td>30.886346</td></tr><tr><td class="idx">36</td><td>海鲜</td><td>浦东新区</td><td>9</td><td>7.4</td><td>7.6</td><td>7.6</td><td>0</td><td>121.916593</td><td>30.887316</td></tr><tr><td class="idx">37</td><td>快餐</td><td>浦东新区</td><td>6</td><td>7.7</td><td>7.4</td><td>7.7</td><td>0</td><td>121.916129</td><td>30.886558</td></tr><tr><td class="idx">38</td><td>疆菜</td><td>浦东新区</td><td>4</td><td>6.0</td><td>6.0</td><td>6.0</td><td>0</td><td>121.916129</td><td>30.886558</td></tr><tr><td class="idx">39</td><td>美食</td><td>浦东新区</td><td>19</td><td>7.0</td><td>6.9</td><td>7.0</td><td>52</td><td>121.915900</td><td>30.884545</td></tr><tr><td class="idx">40</td><td>川菜</td><td>浦东新区</td><td>8</td><td>7.2</td><td>7.2</td><td>7.3</td><td>0</td><td>121.915887</td><td>30.887214</td></tr><tr><td class="idx">41</td><td>火锅</td><td>浦东新区</td><td>483</td><td>8.4</td><td>8.3</td><td>8.4</td><td>94</td><td>121.915887</td><td>30.887214</td></tr><tr><td class="idx">42</td><td>助餐</td><td>浦东新区</td><td>60</td><td>7.0</td><td>7.7</td><td>7.6</td><td>282</td><td>121.915887</td><td>30.887214</td></tr><tr><td class="idx">43</td><td>烧烤</td><td>浦东新区</td><td>0</td><td>7.3</td><td>7.2</td><td>7.3</td><td>0</td><td>121.915887</td><td>30.887214</td></tr><tr><td class="idx">44</td><td>美食</td><td>浦东新区</td><td>13</td><td>7.5</td><td>7.5</td><td>7.5</td><td>0</td><td>121.915887</td><td>30.887214</td></tr><tr><td class="idx">45</td><td>啡厅</td><td>浦东新区</td><td>166</td><td>7.0</td><td>7.6</td><td>6.9</td><td>81</td><td>121.915887</td><td>30.887214</td></tr><tr><td class="idx">46</td><td>助餐</td><td>浦东新区</td><td>25</td><td>6.6</td><td>7.1</td><td>7.2</td><td>77</td><td>121.915735</td><td>30.887492</td></tr><tr><td class="idx">47</td><td>龙虾</td><td>浦东新区</td><td>0</td><td>7.3</td><td>7.2</td><td>7.3</td><td>0</td><td>121.915735</td><td>30.887492</td></tr><tr><td class="idx">48</td><td>北菜</td><td>浦东新区</td><td>3</td><td>7.2</td><td>7.0</td><td>7.2</td><td>0</td><td>121.915648</td><td>30.887164</td></tr><tr><td class="idx">49</td><td>料理</td><td>浦东新区</td><td>2</td><td>7.0</td><td>7.0</td><td>7.0</td><td>39</td><td>121.915648</td><td>30.887164</td></tr><tr><td class="idx">50</td><td>西餐</td><td>浦东新区</td><td>5</td><td>7.5</td><td>7.5</td><td>7.7</td><td>0</td><td>121.915648</td><td>30.887164</td></tr></tbody></table></div>

<p class="sample-note">样例观察：重复记录已合并，前 50 行的行序因此整体前移；评分中的 0 已替换为各字段中位数（口味 7.3、环境 7.2、服务 7.3）；行政区前的空格已去除；全空列“评级”和常量列“城市”不再出现。</p>

## 四、手工清洗与程序自动化清洗的对比

动手之前，我先试着用表格软件手工处理了一小部分数据：逐列检查空值、按列排序找出重复、筛选坐标范围。仅仅处理几十行还能应付，一旦放到九万多行、六道工序，问题很快就暴露出来；对比 Python 脚本后，感受非常直接：

| 对比维度 | 手工清洗（表格软件逐项操作） | 程序自动化清洗（Python 脚本） |
| --- | --- | --- |
| 耗时 | 每一步都要选中区域、排序、筛选、复制粘贴，重复多轮，往往需要数小时甚至更久 | 从读取、清洗到导出 xlsx 与 csv 约 6.5 秒 |
| 准确性 | 靠眼睛和手工拖拽，容易漏行、误删、选区错位；重复操作越多越疲劳 | 同一套规则对全部 96,399 行一视同仁，结果稳定 |
| 可重复性 | 规则一旦调整，几乎要推倒重来 | 修改一行代码即可重新运行，结果完全一致 |
| 可追溯性 | 处理过程留在一次次点击里，很难复盘 | 代码就是文档，每一步都打印前后行数，可逐项复核 |
| 灵活性 | 对小数据、临时查看很直观，门槛低 | 规则明确时可批量处理；特殊口径需要人先想清楚再写进代码 |
| 人的角色 | 操作者同时也是判断者，但精力被消耗在重复动作上 | 人负责定规则、查结果、解释口径，重复动作交给程序 |

手工清洗也并非一无是处。正是手工翻看前几十行数据，我才真切看见了“ 浦东新区”前面的空格、看见了连续两行一模一样、看见了满屏的 0 分，也才明白每一行代码到底在解决什么问题。手工经验帮助我理解数据，程序则帮助我把理解稳定地执行到每一行。

## 五、个人思考：工具替代重复劳动，人留下判断与责任

这次实践让我对“劳动”和“自动化”的关系有了更具体的体会。

**第一，自动化能替代的是重复、标准化、规则明确的劳动环节。** 删除空列、去掉空格、全字段去重、按固定范围筛选坐标、用中位数填充——这些动作一旦说清楚规则，脚本可以毫秒级重复成千上万次，比人工更快、更准，也不会因疲劳走样。这正是“工具赋能劳动”的意义：把人不擅长的高频重复交给机器，让人从枯燥操作里解放出来。

**第二，难以被替代的是提出问题、定义规则、判断例外和承担责任。** 同样是 0，为什么三项评分里的 0 要当中位数填充，而人均消费的 0 要保留？业务字段去重时，为什么优先保留信息更完整的记录？清洗后为什么还要保留“闸北区”“卢湾区”等历史行政区名，而不是擅自改成现行区划？这些判断程序自己不会做，必须先由人理解数据来源与业务含义，再把规则翻译成代码，最后对结果的解释负责。脚本能执行规则，却不能替人决定规则，也不能替人承担错误规则的后果。

**第三，三类劳动始终交织在一起。** 清洗数据既有体力劳动式的耐心投入，也有技术技能劳动的专业能力（pandas、异常识别、统计口径），还需要组织与责任意义上的担当（规则是否合理、结果是否可信）。作为数据科学与大数据技术专业的学生，将来面对的可能就是这样的工作：用代码处理海量数据，但决定“怎么处理、为什么这样处理”的仍然是自己的专业判断与责任心。尊重每一份平凡的劳动，在重复的工作里保持总结与改进的自觉，让工具做工具擅长的事、人做人必须承担的事，这大概就是这次数据清洗实践带给我最重要的收获。

## 六、清洗结果与在线数据表

最终得到的《上海餐饮_清洗后.csv》共 **64,028 行、9 列**，包含 28 个餐饮类别、17 个行政区；三项评分均值分别为口味 7.40、环境 7.34、服务 7.36；剔除 29,166 条“人均消费为 0”的记录后，34,862 条有效记录的人均消费均值约 71.21 元、中位数 45.0 元。

我没有把 3.8 MB 的 CSV 直接贴在文章里，而是做成了一个可搜索、筛选、排序、分页的在线数据表，方便老师核对清洗结果：[打开上海餐饮数据表（64,028 行）](/shanghai-food/)。
