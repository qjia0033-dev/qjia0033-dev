# 江倩 · Qian Jiang

我 Monash University 在读硕士，正在找 Forward Deployed Engineer 的工作。

## Newsroom AI · 编辑部工作台

[试用筛选器](https://qjia0033-dev.github.io/newsroom-ai-portfolio/demo/#filter) · [源码](https://github.com/qjia0033-dev/editer) · [项目介绍](https://qjia0033-dev.github.io/newsroom-ai-portfolio/) · [PDF](https://qjia0033-dev.github.io/newsroom-ai-portfolio/Newsroom-AI.pdf)

项目答辩时，我给马来西亚商业媒体 Business Media International（BMI）演示了用 Make.com 搭的采编原型。客户提到，编辑还需要一个筛选器。

课后我用 React、FastAPI 和 LangGraph 独立开发了这版工作台。点开下图，可以从 10 篇虚构来稿中筛出《槟城商业通讯》还没改写的 3 篇。

[五轮改写测试](https://qjia0033-dev.github.io/newsroom-ai-portfolio/#results)　我在本地用 DeepSeek 反复测试同一组 [30 篇真实财经新闻](https://github.com/qjia0033-dev/editer/blob/main/docs/bmi/evaluation-report.md)。一次改写就送审的篇数依次是 **25、25、30、30、29**。

[双窗口审稿](https://github.com/qjia0033-dev/newsroom-ai-portfolio/blob/main/ENGINEERING.md)　我在一个窗口把 12 家改成了 120 家。另一个窗口还显示旧标题，点「通过」时被拦下了。

<a href="https://qjia0033-dev.github.io/newsroom-ai-portfolio/demo/#filter">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="filter-dark.jpg">
    <img alt="打开文章库，查看按槟城商业通讯和未改写筛出的三篇来稿" src="filter.jpg" width="100%">
  </picture>
</a>

<sub>线上演示使用预设建议，不调用模型。</sub>

## 选稿计时

我做了一个[两轮选稿练习](https://qjia0033-dev.github.io/newsroom-ai-portfolio/trial/)。两组各 12 篇，一轮逐篇找，一轮可以用筛选器。做完就能看到自己用了多久、漏了几篇、选错了几篇。网页不会上传结果。

这项练习用的是虚构来稿。BMI 还没有上线试用，目前没有编辑实际节省工时的数据。

[试用方法](https://github.com/qjia0033-dev/editer/blob/main/docs/bmi/editor-pilot.md) · [计时工具源码](https://github.com/qjia0033-dev/editer/tree/main/frontend/trial) · [结果汇总脚本](https://github.com/qjia0033-dev/editer/blob/main/evaluation/editor_trial.py)

## 开发记录

第二轮测试有 5 篇稿件被打回重写，五篇都卡在新闻开头的日期上。来稿把发布日期和正文分开存，我的程序只查了正文。后来我让程序在核对日期时也读一下这个字段，没写日期的稿子就不再收到这条提醒。

[各轮原始记录](https://github.com/qjia0033-dev/editer/tree/main/evaluation/results) · [试审一篇稿](https://qjia0033-dev.github.io/newsroom-ai-portfolio/demo/) · [改写超时后的恢复过程](https://qjia0033-dev.github.io/newsroom-ai-portfolio/#replay)
