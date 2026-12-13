# Newsroom AI · 同一篇稿，三种写法

我独立开发了这套采编工作台。RSS 收稿后，编辑选好要写的内容，AI 按绑定的风格起草。

**[试着换一种写法 ↗](https://qjia0033-dev.github.io/newsroom-ai-portfolio/demo/#write)**　·　[源码](https://github.com/qjia0033-dev/editer)　·　[项目故事](https://qjia0033-dev.github.io/newsroom-ai-portfolio/)　·　[5 页 PDF](https://qjia0033-dev.github.io/newsroom-ai-portfolio/Newsroom-AI.pdf)

<a href="https://qjia0033-dev.github.io/newsroom-ai-portfolio/demo/#write/faq">
  <picture>
    <source media="(max-width: 620px) and (prefers-color-scheme: dark)" srcset="story-phone-dark.jpg">
    <source media="(max-width: 620px)" srcset="story-phone-light.jpg">
    <source media="(prefers-color-scheme: dark)" srcset="story-dark.jpg">
    <img src="story-light.jpg" width="100%" alt="同一篇书店夜读来稿，切换为读者问答，标题改成周末想去书店夜读，几点能去？">
  </picture>
</a>

我用 [React 做改写台](https://github.com/qjia0033-dev/editer/blob/main/frontend/src/pages/Pipeline.jsx#L317-L355)，用 [FastAPI 绑定来源和风格](https://github.com/qjia0033-dev/editer/blob/main/backend/app/routers/sources.py#L62-L76)，用 [LangGraph 找范文、写初稿](https://github.com/qjia0033-dev/editer/blob/main/backend/app/agents/editorial_graph.py#L136-L166)。
