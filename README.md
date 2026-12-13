# 江倩 · Qian Jiang

我在 Monash University 读硕士，正在找 Forward Deployed Engineer 的工作。

## Newsroom AI

我和同学给马来西亚商业媒体 Business Media International 做了这个课程项目。答辩时，我向客户演示了自己用 Make.com 搭的原型。客户提到，编辑还需要一个筛选器。

课程结束后，我用 React、FastAPI 和 LangGraph 自己写了现在这版，把筛选器放进了「文章库」。比如，编辑想看看某家媒体还有哪些稿子没改写，选好来源，再选「未改写」就行。

[试用工作台](https://qjia0033-dev.github.io/newsroom-ai-portfolio/demo/) · [源码](https://github.com/qjia0033-dev/editer) · [项目介绍](https://qjia0033-dev.github.io/newsroom-ai-portfolio/) · [PDF](https://qjia0033-dev.github.io/newsroom-ai-portfolio/Newsroom-AI.pdf)

<a href="https://qjia0033-dev.github.io/newsroom-ai-portfolio/demo/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="desk-dark.jpg">
    <img alt="Newsroom AI 中文审稿台，右侧是原文和核对建议" src="desk.jpg" width="100%">
  </picture>
</a>

<sub>演示用的是虚构来稿和预设建议。无需登录，也不调用模型。</sub>

我在本地拿 30 篇英文财经稿试了一轮，有 5 篇被打回重写。翻了翻记录，发现这 5 篇都卡在了新闻开头的日期上。

来稿把发布日期和正文分开存了。我写的程序只查正文，没找到日期，就当成是模型编的。后来我让它核对日期时也读一下发布日期，金额和门店数还是只看原文。

[五轮测试记录](https://qjia0033-dev.github.io/newsroom-ai-portfolio/#results) · [技术实测](https://github.com/qjia0033-dev/newsroom-ai-portfolio/blob/main/ENGINEERING.md) · [超时重试](https://qjia0033-dev.github.io/newsroom-ai-portfolio/#replay)
