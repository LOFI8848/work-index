# 黄宇顺 · 资源索引

学号 **202415009455** · 城乡规划在读 · 三维场景 / 空间调研

在线网页（GitHub Pages）：https://lofi8848.github.io/work-index/

把原始清单里的资源收进一张可点、可搜的索引页：三维场景、资料清单、调研表、工具与数据规范。
页面直接用浏览器打开 `index.html` 即可使用，无构建、无外部依赖。

## 目录

| 路径 | 说明 |
|---|---|
| `index.html` | 索引页（单文件，数据内嵌，支持搜索 `/`、分类筛选、复制链接） |
| `resources.json` | 结构化资源数据（17 条），改条目只需改这里和 `index.html` 内嵌数组 |
| `apps/dongyuan-designer.html` | 东苑食堂 · 三维设计器（单文件应用，2.42 MB，页内「站内直开」） |

## 资源清单

| # | 分类 | 标题 | 链接 |
|---|---|---|---|
| 01 | 三维场景 | 东苑食堂 · 三维设计器 | [`apps/dongyuan-designer.html`](apps/dongyuan-designer.html) |
| 02 | 三维场景 | 东苑食堂 · 三维模型 | https://www.workbuddy.cn/space/d/kDtUYn1iMnDz5DbAvEUOyS |
| 03 | 三维场景 | 东苑食堂 · Chili3D-CAD 模型包 | 无（本地 74MB zip，未上传） |
| 04 | 三维场景 | 景阳冈 · 武松打虎程序化场景 | https://www.workbuddy.cn/space/d/cM2p6p2nERnFt0n15FP6CA |
| 05 | 三维场景 | 720yun 全景漫游 | https://www.720yun.com/vr/d73jt5hOvm3 |
| 06 | 资料与调研 | 大场景与校园三维模型资料清单.xlsx | https://www.workbuddy.cn/space/d/Az0OrzV0mdaL9bae3obkUf |
| 07 | 资料与调研 | 南洋小吃街调研表.xlsx | https://www.workbuddy.cn/space/d/45FpmTxdQdFjB4MJrsddGH |
| 08 | 工具与参考 | 豆包对话记录 | https://www.doubao.com/thread/xjkHmXo88Y6Re4Iq3 |
| 09 | 工具与参考 | Pannellum | https://github.com/mpetroff/pannellum |
| 10 | 工具与参考 | 将 house-plan-designer 转为 skill | 无（原始清单未附链接） |
| 11 | 工具与参考 | 整理 wusong-tiger-3d-prompts 笔记 | https://workbuddy.link/p/WTmZtBnU3fBW08AGTpM3wW |
| 12 | 工具与参考 | WorkBuddy 分享页 · tSqVBj0… | https://workbuddy.link/p/tSqVBj0ncoMNt5p3WQ5h6Y |
| 13 | 工具与参考 | 整理手势 / 面部 / 身体动作控制库 | 无（原始清单未附链接） |
| 14 | 工具与参考 | 【WorkBuddy】index × 3 | 无（原始清单未附链接，合并为一条） |
| 15 | 数据规范 | 店铺 / 档口数据结构字段 | — |
| 16 | 资料与调研 | 东苑食堂 · CAD 改造成果表.csv（关联） | https://www.workbuddy.cn/space/d/ElqJk2BVOMR1hKmN9MQntb |
| 17 | 资料与调研 | 东苑食堂 · 空间采集工具交接提示词（关联） | https://www.workbuddy.cn/space/d/TLz7yzg5op8a10ent2LMP4 |

> 10 / 13 / 14 在原表中只有文件名没有地址；03 文件 74MB 在本地归档。补到地址后同步改 `index.html` 的 `RESOURCES` 与 `resources.json`。

## 原始清单（原样留档）

```text
黄宇顺	202415009455	https://www.doubao.com/thread/xjkHmXo88Y6Re4Iq3		0	【WorkBuddy】index		【WorkBuddy】大场景与校园三维模型资料清单.xlsx	https://www.720yun.com/vr/d73jt5hOvm3	https://github.com/mpetroff/pannellum	"【WorkBuddy】将 house-plan-designer 转为 skill
"	【WorkBuddy】index	【WorkBuddy】东苑食堂-三维设计器	【WorkBuddy】index	【WorkBuddy】东苑食堂-三维模型	【WorkBuddy】东苑食堂-Chili3D-CAD.zip	【WorkBuddy】东苑食堂-三维模型	category_l1/l2/l3(读配置)、price_min/max/avg、status(在营/暂停营业/停业/未开业)、	https://workbuddy.link/p/tSqVBj0ncoMNt5p3WQ5h6Y?shareId=22aa5c9d-73b1-4b86-997a-1e2f1a9cd203&ext2=copy_link	https://workbuddy.link/p/tSqVBj0ncoMNt5p3WQ5h6Y?shareId=22aa5c9d-73b1-4b86-997a-1e2f1a9cd203&ext2=copy_link	查询，整合	"【WorkBuddy】整理手势面部身体动作控制库
"		【WorkBuddy】南洋小吃街调研表.xlsx	"【WorkBuddy】整理 wusong-tiger-3d-prompts 笔记
https://workbuddy.link/p/WTmZtBnU3fBW08AGTpM3wW?shareId=dc4a0b04-5de6-40d3-9a78-5bc06c50a042&ext2=copy_link"				https://www.workbuddy.cn/space/d/cM2p6p2nERnFt0n15FP6CA?shareId=9e0d1e3b-e35c-4e4b-a0e1-460dbd7e8794&activity_share_code=04d751efbdc79014901254fb28c70d64&ext2=copy_link
```

## 部署

GitHub Pages 从 `main` 分支根目录发布。本地预览：双击 `index.html`，或 `python -m http.server 8000`。
