<a href="https://knowai.site/"><img src="./assets/knowai-orbit.gif" width="100%" alt="qiqi · 全栈开发与 AI 应用 · 旋转的机器人兔子与 KnowAI 沙丘上的旅人"></a>

<p align="center">
  <a href="https://knowai.site/"><b>KnowAI</b></a>　·　<a href="https://knowai.site/#/ai-article">技术文章</a>　·　<a href="https://knowai.site/#/ai-daily">AI 日报</a>　·　<a href="mailto:hello@knowai.site">联系我</a>　·　<a href="./README.en.md">English</a>
</p>

## 你好，我是 qiqi 👋

<a href="https://knowai.site/"><img align="right" width="37%" src="./assets/attention-zh.svg" alt="注意力示意图，从代词「它」回看「猫」。点击前往 KnowAI 首页体验。"></a>

我是一名全栈开发者，专注于 **AI 可视化** 和 **检索增强生成（RAG）**。我喜欢把论文里的抽象概念做成能在浏览器里动手试的实验。

「猫坐在垫子上，因为它很累。」这里的「它」指的是谁？在 [KnowAI 的注意力实验室](https://knowai.site/) 里，把鼠标移到「它」上，再切换注意力头，就能看到同一个词在不同视角下与哪些词联系更紧密。

### 代表项目

**[KnowAI](https://knowai.site/#/ai-knowledge) · AI 交互学习站**　[源码](https://github.com/19870034424/knowai)

我把 74 个 AI 概念编排成 9 条学习路线。你可以从 [Token](https://knowai.site/#/ai-knowledge/token) 开始，了解一句话如何拆成词元，再跟着 [Agent Loop](https://knowai.site/#/ai-knowledge/agent-loop) 看模型怎样调用工具、读取结果并决定下一步。

**[DocMind · 智学伴](https://github.com/19870034424/DocMind) · 可溯源的教材问答**

为回答跨章节的问题，我用 MinerU 解析教材，保留标题层级和页码，再将向量检索与 BM25 召回的段落融合、重排。点击回答中的引用编号，就能回到教材中高亮的原文，核对结论的依据。

**[微博热搜分析](https://github.com/19870034424/weibo-hotsearch-analysis) · 数据采集与可视化**

一个话题是什么时候冲上热搜的？我用 Python 定时记录榜单，在 Vue 看板上展示排名变化、话题聚类和异常波动，并接入 Qwen，让读者可以直接向当前榜单提问。

### 开发工具与实践

- **前端交互**　用 `React`、`TypeScript` 和 `Tailwind CSS` 开发交互图解，在 [LeiBox](https://knowai.site/leibox/) 分享动效组件和网页原型。
- **后端服务**　用 `Python` 和 `FastAPI` 构建问答接口，通过 `SSE` 流式输出，用 `pytest` 编写自动化测试。

如果你也在做 AI 教学工具、文档检索或交互可视化，欢迎 [写信给我](mailto:hello@knowai.site)。

