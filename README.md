![kllin · AI Engineering / GIS](./assets/field-map.svg)

我是 **kllin**，做 AI 全栈开发，也负责地质 GIS 项目的现场交付。我把重复的现场操作做成工具，把容易漏掉的检查写成回归用例。

[个人站](https://kllin8154-arch.github.io/kllin-ai-lab/)　·　[我如何用 4 个 AI 工具接力开发](https://juejin.cn/post/7655523471275376691)　·　[联系我](mailto:kllin8154@gmail.com)

## 我在做的工具

**[GeoPublisher Workbench](https://github.com/kllin8154-arch/GeoPublisher-Workbench)　地图发布与验收**　[上手指南](https://github.com/kllin8154-arch/GeoPublisher-Workbench/blob/main/docs/QUICKSTART-ZH.md)

地图服务发布成功，打开却是一片空白。有时候放大一级，图层就出现了。我把这一步也写进了工作台。批量发布到 GeoServer 后，它会检查 WMS 返回的图片，遇到空白就放大局部复查。[查看实测记录](https://github.com/kllin8154-arch/GeoPublisher-Workbench/blob/main/docs/WMS-LIVE-READONLY-2026-11-01.md)

**[Agnovexa](https://github.com/kllin8154-arch/Agnovexa-Releases)　AI 桌面工作台**　[Windows 下载](https://github.com/kllin8154-arch/Agnovexa-Releases/releases/latest) · [扩展目录](https://github.com/kllin8154-arch/Agnovexa-Community)

把对话、项目资料和 MCP 工具放在一起。测试界面时，按 `Ctrl + Alt + Space` 截取窗口，圈出问题就能带图提问。

**[ProjVault](https://github.com/kllin8154-arch/ProjVault)　项目知识库**　[中文说明](https://github.com/kllin8154-arch/ProjVault/blob/main/README.zh-CN.md)

“这条验收标准是在哪一版改的？”把项目目录交给 ProjVault，比较文档版本，再沿着回答里的引用回到原文核对。

**[NoemaTrace](https://noematrace.vercel.app/)　Agent 执行回放**　[时间线截图](./assets/noematrace-timeline.jpg) · [对比截图](./assets/noematrace-comparison.jpg)

首页用一条模拟记录重现了上面的空白地图问题。点开第 4 步和第 8 步，就能对照全图和局部图的请求范围与可见像素。也可以在浏览器里导入两次运行的 JSON，对比耗时、费用和 Token 用量。

<details>
<summary>更多项目和常用技术</summary>

- [Agnovexa One](https://github.com/kllin8154-arch/QuotaHub) · 在桌面查看 AI 订阅用量、API 余额与历史变化
- [桌屿 DeskIsle](https://github.com/kllin8154-arch/DeskIsle-Releases/releases) · 用可折叠的收纳盒整理 Windows 桌面
- [OpsMonitor](https://github.com/kllin8154-arch/ops-monitor) · 从服务器告警追到诊断结果和处置记录
- [Agent Skill Router](https://github.com/kllin8154-arch/agent-skill-router) · 给 Codex 和 Claude Code 配置技能选择规则
- [ArtUI](https://github.com/kllin8154-arch/art-ui) · 用于作品集、摄影和画廊的 React 组件

平时用 Java / Spring Boot 写服务，用 TypeScript / React 和 Electron 做界面，用 Python、GDAL、PostGIS 和 GeoServer 处理和发布空间数据。

</details>

## 开源贡献 · [morluto/rea](https://github.com/morluto/rea)

我提交的这 5 个 PR 都已合并。

- **[按需加载工具定义](https://github.com/morluto/rea/pull/26021)**。在 DeepSeek Harness 的本地模拟测试中，工具目录包含 304 项。改为按需加载后，冷启动时预估输入从 505,147 降至 161,394 Token，减少约 **68%**。
- **精简 MCP 响应**。让客户端[复用已缓存的元数据](https://github.com/morluto/rea/pull/23948)，合并[摘要和链接中的重复字段](https://github.com/morluto/rea/pull/23978)，并[复用会话清单](https://github.com/morluto/rea/pull/25928)。
- **[改进中文搜索](https://github.com/morluto/rea/pull/23944)**。输入 `检查csv写入函数`，也能找到标题里的“检查 CSV 写入函数”。
