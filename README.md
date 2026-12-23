# 王欢的劳动纪实

基于 **Hexo 8 + Butterfly 5.7.3** 搭建的个人博客，已发布到 GitHub Pages。

- 在线地址：<https://whuan9966.github.io>
- GitHub 仓库：<https://github.com/whuan9966/whuan9966.github.io>
- 源码分支：`source`
- 部署分支：`main`（GitHub Pages 从 `main` 根目录发布）

## 博客内容

| 类型 | 标题 | 链接 |
| --- | --- | --- |
| 观影札记 | 《奇迹·笨小孩》观影记录 | `/2026/12/18/qi-ji-ben-xiao-hai-review/` |
| 观影札记 | 《乐业中国·第二季》观影记录 | `/2026/12/20/leye-china-season-2-review/` |
| 观影札记（补充） | 《中国合伙人》观后感：大学生创业，先从“把事做成”学起 | `/2026/12/21/china-partner-review/` |
| 数据实践 | Python 数据清洗实践记录 | `/2026/12/23/python-data-cleaning-practice/` |
| 数据表 | 上海餐饮数据表（在线搜索 / 筛选 / 排序 / 分页） | `/shanghai-food/` |

此外还有“关于”“归档”“分类”“标签”页面，以及本地搜索功能。

## 本地运行

环境要求：Node.js 18+、Git。

```bash
cd wanghuan
npm install
npx hexo clean
npx hexo generate
npx hexo server
```

打开 <http://localhost:4000> 预览。

## 重新部署

`_config.yml` 中的部署配置已指向 `https://github.com/whuan9966/whuan9966.github.io.git` 的 `main` 分支。

```bash
npx hexo clean
npx hexo generate
npx hexo deploy
```

如果本机网络无法完成证书吊销检查（`CRYPT_E_NO_REVOCATION_CHECK`），可在执行部署命令时临时关闭 TLS 校验：

```bash
GIT_SSL_NO_VERIFY=true npx hexo deploy
```

部署完成后等待 1～3 分钟，GitHub Pages 会自动更新。

## 目录结构

```text
wanghuan/
├─ _config.yml                 # 站点与部署配置
├─ _config.butterfly.yml       # Butterfly 主题配置
├─ package.json                # 依赖与脚本
├─ source/
│  ├─ _posts/                  # 四篇文章（Markdown）
│  ├─ about/                   # 关于页
│  ├─ categories/              # 分类页
│  ├─ tags/                    # 标签页
│  ├─ shanghai-food/index.html # 在线数据表（独立页面）
│  ├─ data/shanghai_restaurant.json        # 在线数据表使用的 JSON
│  ├─ downloads/shanghai_restaurant_cleaned.csv # 清洗后的原始 CSV
│  ├─ css/custom.css           # 自定义样式
│  └─ img/                     # 自绘 SVG 横幅、封面、头像、favicon
├─ public/                     # hexo generate 生成的静态站点
└─ .deploy_git/                # hexo deploy 使用的部署目录（已忽略）
```

## 数据说明

上海餐饮数据共 64,028 条、9 个字段（类别、行政区、点评数、口味、环境、服务、人均消费、Lng、Lat）。处理与展示遵循以下口径：

- 全部字段无缺失值；类别 28 个、行政区 17 个。
- “人均消费 = 0”的 29,166 条记录按原值保留，不擅自删除或填充；涉及人均消费的均值/中位数时剔除 0 值，仅统计 34,862 条有效记录（均值 71.2 元、中位数 45.0 元）。
- 保留“闸北区”“卢湾区”等历史行政区划名称及原始类别写法，不擅自改写。
- 清洗脚本 `result.py` 与清洗结果《上海餐饮_清洗后.csv》随课程提交包提供；脚本按六个任务输出各阶段行数。
- 在线数据表读取 `source/data/shanghai_restaurant.json`，不修改原始 CSV。
