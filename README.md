# Newsroom AI

答辩时，马来西亚媒体 BMI 提到，编辑想先挑稿，再让 AI 改写。结课后，我自己写了这套工作台。

我觉得最好用的其实是**风格匹配**。给 RSS 来源选好范文，就不用每次都跟 AI 解释一遍该怎么写了。

**[对比三种写法 ↗](https://qjia0033-dev.github.io/newsroom-ai-portfolio/demo/#write/compare)** · [用自己的稿子试试](https://qjia0033-dev.github.io/newsroom-ai-portfolio/demo/#write/paste) · [源码](https://github.com/qjia0033-dev/editer) · [项目介绍](https://qjia0033-dev.github.io/newsroom-ai-portfolio/#case) · [两件作品](https://qjia0033-dev.github.io/newsroom-ai-portfolio/projects/) · [PDF](https://qjia0033-dev.github.io/newsroom-ai-portfolio/Newsroom-AI.pdf)

<a href="https://qjia0033-dev.github.io/newsroom-ai-portfolio/demo/#write/faq">
  <picture>
    <source media="(max-width: 620px) and (prefers-color-scheme: dark)" srcset="story-phone-dark.jpg">
    <source media="(max-width: 620px)" srcset="story-phone-light.jpg">
    <source media="(prefers-color-scheme: dark)" srcset="story-dark.jpg">
    <img src="story-light.jpg" width="100%" alt="同一篇书店夜读来稿，切换为读者问答，标题改成周末想去书店夜读，几点能去？">
  </picture>
</a>

[改写台 · React](https://github.com/qjia0033-dev/editer/blob/main/frontend/src/pages/Pipeline.jsx#L317-L355) · [来源设置 · FastAPI](https://github.com/qjia0033-dev/editer/blob/main/backend/app/routers/sources.py#L62-L76) · [范文匹配 · LangGraph](https://github.com/qjia0033-dev/editer/blob/main/backend/app/agents/editorial_graph.py#L136-L166)
