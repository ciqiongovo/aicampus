<p align="center">
  <img src="app/resources/icon.png" alt="知枢 Logo" width="120"/>
</p>

<p align="center">
  <b>不用逐篇刷推文，就能看懂各校学生工作怎么做。</b><br/>
  高校学生工作对标工作台：一句话检索活动，自动抽取信息、横向对比，输出带原文溯源的对标简报
</p>

<p align="center">
  <a href="https://github.com/ciqiongovo/aicampus/releases">
    <img src="https://img.shields.io/badge/%E4%B8%8B%E8%BD%BD%E4%BD%93%E9%AA%8C-Releases-1d1d1f?style=for-the-badge" alt="下载体验"/>
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/License-保留所有权利-yellow.svg?style=flat-square" alt="License"/>
  <img src="https://img.shields.io/badge/Electron-Desktop-47848F?style=flat-square&logo=electron&logoColor=white" alt="Electron"/>
  <img src="https://img.shields.io/badge/React-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="React+TS"/>
  <img src="https://img.shields.io/badge/Node.js-22+-339933?style=flat-square&logo=node.js&logoColor=white" alt="Node.js 22+"/>
  <img src="https://img.shields.io/badge/%E6%95%B0%E6%8D%AE%E6%BA%90-%E5%85%AC%E5%BC%80%E5%85%AC%E4%BC%97%E5%8F%B7%E6%8E%A8%E6%96%87-4285F4?style=flat-square" alt="公众号采集"/>
</p>

<p align="center">
  <a href="https://github.com/ciqiongovo/aicampus/releases">下载</a> ·
  <a href="#-快速上手">快速上手</a> ·
  <a href="#-核心能力">核心能力</a> ·
  <a href="#-采集逻辑与边界">采集边界</a> ·
  <a href="#-抽取字段说明">抽取字段</a> ·
  <a href="#-项目结构">项目结构</a> ·
  <a href="#-本地开发">开发构建</a> ·
  <a href="#-配套文档">配套文档</a>
</p>

---

## 🖼️ 界面预览

<p align="center">
  <img src="docs/assets/dopamine-light-public-account.png" width="90%"/>
</p>

<p align="center">
  <sub>多巴胺主题 · 日间｜公众号对标采集页</sub>
</p>

<br/><br/>

<p align="center">
  <img src="docs/assets/classic-light-resource.png" width="90%"/>
</p>

<p align="center">
  <sub>经典主题 · 日间｜资料管理工作台</sub>
</p>

<br/><br/>

<p align="center">
  <img src="docs/assets/dopamine-dark-chat.png" width="90%"/>
</p>

<p align="center">
  <sub>多巴胺主题 · 夜间｜JARVIS对话主页</sub>
</p>

<br/><br/>

<p align="center">
  <img src="docs/assets/classic-dark-setting-manual.png" width="90%"/>
</p>

<p align="center">
  <sub>经典主题 · 夜间｜设置‑用户手册</sub>
</p>

---

## 🗞️ 项目简介
**知枢 · 高校活动对标**
面向高校团委、学生会的对标调研工具。你只需要一句话提问，就能跨学校检索学生活动，自动解析推文信息、聚合对比，产出附带原文链接、可直接交付的对标简报。

内置对话助手 **JARVIS**，支持自然语言查询对标库：
> “这周有哪些学校在办迎新晚会？”

公众号素材、邮件消息统一归集在「消息来源」；日程、待办、资料收纳在「工作台」。本校默认配置为上海科技大学，可在设置中随时切换。

## ✨ 快速上手
✅ **免安装便携版（推荐）**
前往 [Releases](https://github.com/ciqiongovo/aicampus/releases)，下载最新 `ZhiShu‑1.0.5.exe`，双击直接运行。

- 无需安装、不用配置 Node、**离线可用**
- 首次启动自带示例数据集：13 所高校 / 39 场活动，开箱即可体验问答
- 用户数据持久化至 `%APPDATA%\ZhiShu`，不会篡改本机其他文件

> Windows 首次打开会触发 Defender 保护提示：点击「更多信息」→「仍要运行」（未购买代码签名证书）

📄 **只想预览报告，不装软件**
直接打开仓库内示例报告：[`output/知枢‑对标报告‑示例.html`](output/知枢‑对标报告‑示例.html)，`Ctrl+P` 一键导出 PDF。

🔧 **自动构建流水线**
代码提交至 `main` 分支后，[构建工作流](.github/workflows/build-release.yml) 将自动打包 Windows 便携程序并更新 Release；也可在 Actions 手动触发构建。

本地打包（Node 22）
```bash
cd app
npm install
npm run dist:portable
```


产物输出目录：`app/release/`

## 🚀 核心能力

首次启动引导三步教学：提问方式、素材来源、简报生成。右上角问号按钮可随时重新唤起引导，模型配置入口也内置在引导面板。

导航栏精简为四模块，告别平铺繁杂菜单：

表格

| 模块 | 能力说明 |
| --- | --- |
| **JARVIS**（首页） | 自然语言对话查询对标库、读取邮件、检索待办、查看日报 |
| **消息来源** | 公众号活动采集、邮件素材管理 |
| **工作台** | 数据面板、日程、待办、资料管理 |
| **更多** | 日报汇总 |

公众号对标功能迁移至「消息来源」，定位更清晰；JARVIS 支持按学校、关键词、活动类型、时间范围多维度检索，回答附带学校与原文来源。

## 📦 单文件内部构成

`ZhiShu‑1.0.5.exe` 是一体化便携包：程序 + UI + 示例数据库 `demo.db`（29 校 / 42 来源 / 93 篇推文 / 39 场活动），不含密钥、邮件正文等敏感信息。

- 首次启动：本机无库时，复制示例库到 `%APPDATA%\ZhiShu\zhishu.db`；已有库则保留原有数据
- 数据独立：删除 exe 不会删除你的对标数据，换电脑直接拷贝数据库目录迁移
- U 盘隔离模式：exe 同级新建空文件夹 `data\` + 标记文件 `知枢‑便携数据.flag`，程序仅读写本地目录，不触碰系统用户目录

## ⚙️ 三步对标工作流

> 
> 采集 → 解析 → 对比交付，完整闭环

**① 选定目标高校**
内置上海 29 所高校清单，上科大条目高亮标记。点击「一键采集」，自动按「校名 + 学生会 / 团委 / 研会」检索公众号推文；可关闭自动解析，仅收集链接。
内置精准账号词库（上海科技大学学生会、上科大学工部团委等），减少无效搜索。
防风控限流：账号之间自动间隔等待；支持「补齐缺量 5 校」，自动挑选样本最少高校轮询，遇到验证码自动停止并记录进度。

**② 正文采集与字段抽取**
公众号页面为 JS 动态渲染，工具会模拟页面加载抓取正文。

- 限流策略：单篇间隔 2.5–5.5s，单次队列上限 20 篇，批量模式上限 200 篇，验证码触发自动暂停
- 外部导入：支持 CSV / Excel 批量导入推文链接，快速入库；标题、时间、公众号名称即时可见
- 双模式抽取：规则抽取（无需大模型 Key）；接入模型后，额外提取议程、特色环节、可迁移性等高阶字段

**③ 多维度对比 & 简报交付**
筛选条件：学校、活动类型、时间区间、关键词。简报分为三板块：

- **横向对比**：以本校为基准，量化对比预告周期、举办周次、合办比例，附带宣传形式分布，结论全部数字化
- **同类活动卡片**：同类型活动横向汇总，单场一张卡片，回答「同类活动外校是怎么做的」，样本不足自动隐藏，避免无效对比
- **简报原文**：纯文本，支持一键导出 Markdown，方便二次编辑

导出独立 HTML 报告：内嵌全部样式，无外部资源依赖，任意设备打开、直接打印 A4 提交。

🧹 数据治理能力

- 公众号体检：批量筛选非高校营销号，勾选批量删除，支持预览复核
- 来源重绑定：手动修正「青春 SUES」这类无校名账号归属
- 误识别剔除：单篇卡片「不是活动」标记，剔除后原文保留存档

## 📡 采集逻辑与边界说明

全部采集**公开公众号推文**，不调用微信私有接口、不做高频暴力爬取。

- 双源检索：移动版百度、搜狗微信搜索，取并集补齐遗漏内容
- 百度检索强制账号名引号匹配，避免分词匹配带来大量无关结果
- 搜狗结果自带账号混流，严格按公众号名称过滤，宁缺毋滥
- 百度 IP 配额有限：连续查询 4–5 次易触发验证，工具自动限流提示冷却 20–30 分钟
- 搜狗单账号上限：10 页≈100 条，为平台硬限制
- 重要声明：仅能抓取搜索引擎已收录推文，无法获取公众号全部历史推送

缺省状态统一标注：原文已删 / 纯图片推文 / 时间未标注 / 周次估算（约），不编造信息。

### 采集路径选型表

表格

| 目标 | 操作入口 | 耗时 | 产出 |
| --- | --- | --- | --- |
| 快速预览某校活动 | 学校卡片「一键采集」 | 十几秒 | 链接入队，正文需手动跑队列 |
| 单校深度采集 | 学校卡片「深采」 | 5–6 分钟 | 2 个账号各 20 篇，正文直接入库 |
| 多校批量采集 | 批量深采 | 十几分钟～2h | 轮询采集，全部正文入库 |
| 公众号全量历史推文 | CSV/Excel 导入链接 | 随数量变化 | 外部导出的全量列表，再批量解析 |

### 全量历史推文方案

搜索引擎无法拿到公众号完整历史推文，采用分工模式：

1. 外部工具导出公众号历史推文表格（CSV/Excel）
2. 工作台「导入链接」上传表格，自动识别公众号并绑定学校
3. 识别失败时手动指定归属学校，预览列表
4. 按需启动队列抓取正文、抽取字段

分工设计：外部工具负责「拿到全部推文列表」，知枢负责「解析活动信息、对标分析」，解耦稳定，可随时替换导出工具。

## 📋 抽取字段说明

表格

| 字段 | 说明 |
| --- | --- |
| 活动类型 | 迎新晚会、毕业活动、竞赛、讲座、沙龙等 |
| 举办周次（约） | 基于开学日期推算，各校校历不同，仅作参考 |
| 时间 / 时长 / 地点 / 规模 | 原文有则记录，不脑补填充 |
| 组织方式 / 协办 | 独立承办、跨学院合办、筛选报名等 |
| 面向人群 / 参与方式 / 宣传渠道 | 受众、报名方式、宣传载体 |
| 议程 / 特色环节 | 议程为流程；特色为差异化创新点，两者分开 |
| 可迁移性 & 依据 | 可直接复用 / 协调后可行 / 门槛高 / 不适合落地，附带理由 |

## 📂 项目结构

```
app/                    Electron桌面端（React + TypeScript）
  src/main/services/benchmark/   采集、解析、抽取、对比、简报生成核心逻辑
  src/renderer/src/modules/      前端界面模块
tools/bench/            命令行工具，与前端共享同一套数据处理逻辑
docs/                   设计口径、需求文档
docs/assets/            截图等静态资源
```

命令行批量脚本（适合批量离线处理）

```
node tools/bench/dist/cli.mjs stats
node tools/bench/dist/cli.mjs discover 复旦大学 --limit 5
node tools/bench/dist/cli.mjs fetch --limit 20
node tools/bench/dist/cli.mjs extract
node tools/bench/dist/cli.mjs brief --out brief.md
```

## 🛠️ 本地开发

```
cd app
npm install
npm run dev             # 开发调试模式
npm run typecheck       # 全量类型检查
npm run dist:portable   # 打包便携exe
```

## 📚 配套文档

表格

| 文档 | 内容 |
| --- | --- |
| [`docs/07‑最终版口径对照.md`](docs/07%E2%80%91%E6%9C%80%E7%BB%88%E7%89%88%E5%8F%A3%E5%BE%84%E5%AF%B9%E7%85%A7.md) | 抽取口径、字段规则与代码映射 |
| [`docs/04‑软件能做什么.md`](docs/04%E2%80%91%E8%BD%AF%E4%BB%B6%E8%83%BD%E5%81%9A%E4%BB%80%E4%B9%88.md) | 功能清单，细化每一次点击行为 |
| [`docs/03‑行政版改造构想.md`](docs/03%E2%80%91%E8%A1%8C%E6%94%BF%E7%89%88%E6%94%B9%E9%80%A0%E6%9E%84%E6%83%B3.md) | 模块迭代方案、采集路线实测复盘 |

## 📄 许可声明

代码公开，便于查阅与二次开发；**未开源，保留所有权利**。
转载、二次分发、商用，必须提前联系维护者获取授权。


