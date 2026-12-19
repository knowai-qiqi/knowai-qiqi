<a href="https://knowai.site/"><img src="./assets/knowai-orbit.gif" width="100%" alt="qiqi · Full-stack development and applied AI · A rotating robot rabbit beside the dunes of KnowAI"></a>

<p align="center">
  <a href="https://knowai.site/"><b>KnowAI</b></a>　·　<a href="https://knowai.site/#/ai-article">Articles</a>　·　<a href="https://knowai.site/#/ai-daily">AI Daily</a>　·　<a href="mailto:hello@knowai.site">Email</a>　·　<a href="./README.md">中文</a>
</p>

## Hi, I'm qiqi 👋

<a href="https://knowai.site/"><img align="right" width="37%" src="./assets/attention-en.svg" alt="An illustration of attention from the pronoun “it” back to “cat”. Open KnowAI to try the demo."></a>

I'm a full-stack developer working on **AI visualization** and **retrieval-augmented generation (RAG)**. I turn ideas from research papers into experiments you can try in a browser.

“The cat sat on the mat because it was tired.” What does “it” refer to? In [KnowAI's Attention Lab](https://knowai.site/), hover over the pronoun in the Chinese example and switch attention heads to see which words each one focuses on.

### Selected projects

**[KnowAI](https://knowai.site/#/ai-knowledge) · Interactive guides to AI**　[Source](https://github.com/19870034424/knowai)

I organized 74 AI concepts into nine learning paths. Start with [tokenization](https://knowai.site/#/ai-knowledge/token) to see how a sentence breaks down into tokens, or follow an [agent loop](https://knowai.site/#/ai-knowledge/agent-loop) as the model calls a tool, reads the result, and chooses its next action.

**[DocMind](https://github.com/19870034424/DocMind) · Textbook Q&A with source citations**

To answer questions that span chapters, I preserve section headings and page numbers with MinerU, then combine vector search with BM25 and rerank the passages. Readers can click a citation to highlight the original passage and check the answer against the textbook.

**[Weibo Hot Search](https://github.com/19870034424/weibo-hotsearch-analysis) · Trend analysis**

A scheduled Python service collects snapshots of Weibo's trending topics. I built a Vue dashboard to explore topic clusters, rank changes, and unusual spikes. Readers can also ask Qwen questions about the current rankings.

### How I work

- **Frontend**　I build learning interfaces with `React`, `TypeScript`, and `Tailwind CSS`. [LeiBox](https://knowai.site/leibox/) is my collection of interactive components, motion studies, and website prototypes.
- **Backend**　I build Q&A services with `Python` and `FastAPI`, stream responses over `SSE`, and write automated tests with `pytest`.

If you're building learning tools, document search, or interactive visualizations, [I'd love to hear from you](mailto:hello@knowai.site).

