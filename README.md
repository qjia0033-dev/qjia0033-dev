# 江倩 · Qian Jiang

Monash University 在读硕士，正在找 Forward Deployed Engineer 的工作。

## Newsroom AI · 编辑部工作台

答辩时，马来西亚商业媒体 BMI 提到，**编辑要先筛稿，再决定把哪篇交给 AI。**

## 10 篇来稿 → 筛出 3 篇 → 只改写 1 篇

**[试选一篇](https://qjia0033-dev.github.io/newsroom-ai-portfolio/demo/#filter)　·　[看项目](https://qjia0033-dev.github.io/newsroom-ai-portfolio/)　·　[源码](https://github.com/qjia0033-dev/editer)　·　[PDF](https://qjia0033-dev.github.io/newsroom-ai-portfolio/Newsroom-AI.pdf)**

<a href="https://qjia0033-dev.github.io/newsroom-ai-portfolio/demo/#filter">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="filter-dark.jpg">
    <img alt="AI 改写前选稿。点击打开筛选器，从三篇候选来稿中选一篇模拟改写。" src="filter.jpg" width="100%">
  </picture>
</a>

点图试用。示例来稿为虚构，不调用模型。

## 我做了什么

我用 Make.com 搭了答辩原型，课后用 React、FastAPI 和 LangGraph 独立开发了工作台。

### [五轮实测](https://qjia0033-dev.github.io/newsroom-ai-portfolio/#results)　25 → 25 → 30 → 30 → 29 篇

我用同一组 30 篇真实财经新闻测试了五轮。上面是每轮一次改写就送审的篇数。

### [双窗口审稿](https://github.com/qjia0033-dev/newsroom-ai-portfolio/blob/main/ENGINEERING.md)　防止误签新版

我在一个窗口把 12 家改成 120 家，另一个窗口的审批被拦下了。

<details>
<summary>查看测试记录与试用方法</summary>

- [AI 改写前的选稿测试](https://github.com/qjia0033-dev/editer/blob/main/backend/tests/test_before_rewrite.py)
- [30 篇真实财经新闻的五轮测试](https://github.com/qjia0033-dev/editer/blob/main/docs/bmi/evaluation-report.md)
- [两轮选稿练习](https://qjia0033-dev.github.io/newsroom-ai-portfolio/trial/)使用虚构来稿，只测选稿。暂无客户工时数据。

</details>
