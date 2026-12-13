# 江倩 · Qian Jiang

Monash University 硕士在读　/　求职方向 **Forward Deployed Engineer**

[试用工作台](https://qjia0033-dev.github.io/newsroom-ai-portfolio/demo/) · [项目故事](https://qjia0033-dev.github.io/newsroom-ai-portfolio/) · [技术实测](https://github.com/qjia0033-dev/newsroom-ai-portfolio/blob/main/ENGINEERING.md) · [PDF](https://qjia0033-dev.github.io/newsroom-ai-portfolio/Newsroom-AI.pdf)

## Newsroom AI　编辑部工作台

**“槟城家具商明年再开 12 家店。”这个标题能发吗？**

12 家店第三季度就开了。至于明年，来稿只说「计划扩张」。我把原文放在稿件旁边，让编辑签发前能对照着改。

<a href="https://qjia0033-dev.github.io/newsroom-ai-portfolio/demo/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="desk-dark.jpg">
    <img alt="打开中文审稿台，在来稿和改写后的标题之间核对开店时间" src="desk.jpg" width="100%">
  </picture>
</a>

在 Monash 的团队项目里，我为马来西亚商业媒体 Business Media International 搭建了 Make.com 原型，主讲客户答辩。课后，我用 React、FastAPI 和 LangGraph 独立做出了这套工作台。

### 我怎么验证它

- [为什么有 5 篇稿件需要重写？](https://qjia0033-dev.github.io/newsroom-ai-portfolio/#results)　我追到新闻开头的日期，调整了数字核对规则，记录了五轮结果。
- [两个人同时审稿，谁签了哪一版？](https://github.com/qjia0033-dev/newsroom-ai-portfolio/blob/main/ENGINEERING.md)　我用两个浏览器窗口复现了误签，给改稿和审批加上版本核对。
- [改写超时，编辑要从头再来吗？](https://qjia0033-dev.github.io/newsroom-ai-portfolio/#replay)　我模拟了连续四次超时，确认重试时只重做失败的步骤。

<sub>在线演示使用虚构来稿和预设建议，无需登录。技术实测来自本地工程版。</sub>
