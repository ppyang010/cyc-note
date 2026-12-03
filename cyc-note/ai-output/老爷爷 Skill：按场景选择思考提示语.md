---
title: "老爷爷 Skill：按场景选择思考提示语"
author: 卡尔
publisher: 卡尔的AI沃茨
published: 2026-10-20
source: https://mp.weixin.qq.com/s/i1Gf_cDy08KiqMuyicerpA
summary_model: codex/gpt-6.2-sol
tags:
  - AI工具
  - 提示语
---

# 老爷爷 Skill：按场景选择思考提示语

原文由卡尔发布于「卡尔的AI沃茨」，日期为 2026 年 10 月 20 日。总结模型为 `codex/gpt-6.2-sol`。[微信公众号原文](https://mp.weixin.qq.com/s/i1Gf_cDy08KiqMuyicerpA) · [开源仓库](https://github.com/LearnPrompt/laoyeye)

## 目录

- [[#阅读要点]]
  - [[#按当前卡点选择提示语]]
  - [[#保留原提示语的约束]]
  - [[#文中示例]]
- [[#原文]]

## 阅读要点

### 按当前卡点选择提示语

`laoyeye` 收录 25 条提示语，覆盖澄清问题、学习理解、解决问题、决策、计划和自我认识。用户描述眼下的卡点，Agent 结合上下文选择合适的方法。同一段对话可以多次调用，例如先澄清需求，再检查成形的计划。

作者受 Matt Pocock 的 `ask-matt` 启发。文中的存储优化案例先用 `grilling` 逐步问清需求，再用 `to-spec` 整理规格。

### 保留原提示语的约束

作者选择保留原提示语的措辞。苏格拉底式提问要求每次只问一个问题、根据回答决定下一问，并在最多六问内收束。将这些限制简写成「逐步提问」，容易丢掉对问题数量与提问方式的约束。

### 文中示例

- **逆向法**。先列出计划可能失败的原因，再把原因逐条转为检查项。
- **乔哈里视窗**。用开放区、盲区、隐藏区和未知区梳理自己已经看到的部分，以及可能遗漏的角度。
- **双向钢人论证**。先把两边的理由都论证到最强，再做判断。

## 原文

# 开源「提示语管理.skill」，就为快速选出最适合你的Prompt（附25个深度思考提示语）
> 公众号: 卡尔的AI沃茨
> 发布时间: 2026年10月20日 11:24
> 原文链接: https://mp.weixin.qq.com/s/i1Gf_cDy08KiqMuyicerpA

---

今年我攒了一堆思考类的提示语。

满满25个，有经典的苏格拉底式提问、第一性原理和对抗性审查、双向钢人论证，Anthropic哲学家的寓言记忆法，条条都好用。一般来说我有两条路来存提示语，方法一把有用的点拆出来放到Agent.md，这样可以全局生效但是真存不了太多，塞多了模型就开始阿巴阿巴了。方法二就是存到备忘录，然后用快捷键唤醒复制粘贴，缺点就是贴到对话框之后还要删删改改的。

这个问题困扰了我蛮久的。

问题不在存储，每次都是到了要用的那一秒，我根本就没有想起来自己存过什么，还是要打开备份重新过一遍。要不就是发出去了才想起来，早知道加上某个提示语就不会聊成这样了。

转折发生在我用Matt Pocock的那套skill的时候，里面有一个很出名的skill，叫grill-me，通过持续追问来补充计划，一度取代了我心里superpower里brainstorming头脑风暴的位置。

![Image](https://mmbiz.qpic.cn/mmbiz_png/VNz1x8bH8FyyAdVr6MuPlmewRx8Z4uHakyWr4TibaL0IAg5HAFeRribvvtv00n7eVtWB0HVPwiaZxaDHrmuFuicMToicP0QOL9mHAAicFvoJhgoZ8/640?wx_fmt=png&from=appmsg#imgIndex=0)

除了grill-me，里面还有个叫ask-matt的路由。

它干的事情很简单，你不需要知道他仓库里有多少个skill，也不需要记住哪个叫什么名字，你就跟他说，我现在遇到了什么情况，然后ask-matt会帮你挑出来合适的skill。

我第一次用的时候，说了一句大概是「我有个AI提示语合集网站goodcase，里面放了1000多个视频，视频的存储优化的想法还比较模糊，不确定该怎么推进」。ask-matt看了一眼我的描述，说你应该先用grilling把想法问清楚，让每个分支都问到底为止，然后拿to-spec收成规格书做成开发计划。

它不光告诉我用哪个，还告诉我为什么不是另一个，以及跑完之后接哪个。

![Image](https://mmbiz.qpic.cn/mmbiz_png/VNz1x8bH8FwoGscia2eTODfpm1UxeqBYXUibQ8H0wy5yaP87s1fob51HUD4RHoUaMLXAsXy8Ms5pSh3yJJda1IiatuWvJOVc8x7sdRajUtFSSA/640?wx_fmt=png&from=appmsg#imgIndex=1)

我当时就意识到，这个形态就是解决「提示语存了一堆但从来不用」这个问题的正确姿势。

一个能管理能分流提示语的新skill。

所以我就照着ask-matt的形态，把今年用到的所有思考类提示语都熔炼进了一个路由里。

这就是25条思考提示语的全貌。

都是我基本上每天都会用到的，分六个场景，问清问题，学习理解，解决问题，决策类，计划类和自我认识类。

![Image](https://mmbiz.qpic.cn/sz_mmbiz_png/VNz1x8bH8FwiagOnnDt1b7ZUBEBEu2ZYVoicjIttDeUfGmeo6XYayqteQcQNqSFN1alSibZR0rn9H7v9VviaDwGzZLOcNftT0P2MBABCWeEpz4g/640?wx_fmt=png&from=appmsg#imgIndex=2)

外加一个路由，我给它取名叫

老爷爷👴

给你的Agent发这一句话就能用上。

```bash
npx skills@latest add LearnPrompt/laoyeye

帮我用上laoyeye，github. com/LearnPrompt/laoyeye
```

![Image](https://mmbiz.qpic.cn/sz_mmbiz_png/VNz1x8bH8FwMx8haibIlHy1jQ6Lq3sW1XiaYXDQAB4UNsTcGGW7YtWOFzvNxOFMPT8SAMjkibIcGiadSsYeuEMSmVcJ2OQrIvL2O5dib5Cf2lGBc/640?wx_fmt=png&from=appmsg#imgIndex=3)

为什么叫老爷爷？做到路由这一步的时候我突然想起小说里那个经典设定。

主角戴着的戒指里住着一缕残魂，本身打不了任何架，但阅历深，能在关键时刻指一条路。你把这个角色对应到提示语路由上，一模一样。

安上之后任何一句话随便一个地方敲 laoyeye帮我 ，当然了切换成语音输入后原地大喊的效果会更好。老爷爷会读取上下文简单提问了解你的处境，给出你最合适的功法，也就是提示语。

![Image](https://mmbiz.qpic.cn/sz_mmbiz_jpg/VNz1x8bH8Fz8nuS1O5deIU0huJqHTwZJia2TX6WJWCJVs2CS4rDgNDY2ThSR2v8NlSwOa8YLO6ROE2JsGUOicJbPfXfJiaNtIbQYSACEAyWoCA/640?wx_fmt=jpeg&from=appmsg#imgIndex=4)

老爷爷的智慧不止于此。

实际上有了多Agent并发之后我很多时候都是开的全权限，然后就确认确认点点点，不然就让模型自己解释一下做到哪里了，然后再确认确认点点点。

动脑子的时间反而变少了。

所以我希望老爷爷不是一次性的，能作用在整个对话生命周期。

![Image](https://mmbiz.qpic.cn/mmbiz_jpg/VNz1x8bH8FwCLBxNMP42xUmAaIgTkial2sEby74GjLZ7rBcHbKNAMsEdlSJTwojCib6IiaSIWGYqHcqG1MOGTWJLbrr7Lw7rObAFLMX5AjGyDg/640?wx_fmt=jpeg&from=appmsg#imgIndex=5)

我做这个skill给自己定了一个规矩，就是原提示语一个字不改。

这听上去很简单对吧，但是把这些提示语skill化最常见的做法就是把别人的提示语拆散，改写成Agent风格的流程步骤，加上分支判断和检查清单，让它看起来更工程化。

我之前做的思考提示语点子王就是这样做的。

当时因为Agent对同一个概念奥卡姆剃刀反复表达多次带来的性能下降让我反复调整了好多版，后面还是回到第一版了，也就是直接在提示语里面开头塞一句奥卡姆剃刀。。。

![Image](https://mmbiz.qpic.cn/sz_mmbiz_jpg/VNz1x8bH8FygX8od9uTjSnz5MVoShzicXu3jNx9gOWqOEOFiabY93yWoCoWaicCiagFa4siaKeibBXIc4dJu3SvPvcgf9MwEr4XzujGBibTlIia7phE/640?wx_fmt=jpeg&from=appmsg#imgIndex=6)

再就是苏格拉底式提问里有一句，

「每次只问一个问题，根据我的回答决定下一问，不要提前给我一整套问卷」。

这句话在做成skill的时候会被压成了请逐步提问这几个字，模型立刻会把六个问题一次倒出来，整条提示语的价值当场清零啊。。。

因为有一些提示语大家都已经很熟了，我就不逐个介绍了。有一些可能还不知道怎么用，所以我挑出了两个最近用得稍微比较多的方法跟大家讲一下，乔哈里视窗。

乔哈里视窗是心理学里一个经典的自我认知模型，

对一件事的理解可以被划分成四个象限，你知道别人也知道的叫开放区，你不知道但别人知道的叫盲区，你知道但别人不知道的叫隐藏区，双方都不知道的叫未知区。

做成提示语之后，AI会先帮你梳理一件事里你已经看到的部分，然后追问那些你可能没意识到的盲区，最后把两边拼起来，就会发现自己对这件事的理解突然立体了。

上次我拿它分析自己做内容的习惯，AI指出我在选题阶段花的时间远远不够，大部分精力都耗在制作环节，而我自己完全没感觉到这个偏差。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/VNz1x8bH8FzMqqFUoeBK5BxkB1ZDQf2TXDm3lb5tRPmRmQBNYuOH0p0rMMOwCjZJzEcN41AjCTRuNicO3vOmLmibRmIzoRTxTk5LkmfvWWfjw/640?wx_fmt=png&from=appmsg#imgIndex=7)

还有一个值得单独拎出来说的是逆向法，

跟第一性原理非常互补。

这条提示语是先让AI先帮你列出所有隐藏雷点，漏了什么，忽略了什么，哪个环节最容易翻车。列完之后把每条翻过来，就变成一张模型必须遵守的清单。我最近做决策之前都会先跑一遍逆向法，能抓到那些我下意识觉得不会出问题的细节。

说到这里你可能会问，这跟直接把提示语丢给AI有什么区别。

都是跟 AI 聊天，为什么要多一个路由的步骤。

我想区别在于，你跟AI说帮我想想这个问题，它会用它自己的方式帮你想。这个方式可能很好可能很坏，没有约束的前提下我们就是抽卡机制。

这25个提示语里的每个都带着精心设计的约束。

苏格拉底式提问限制了最多六问就收，逼它在六个问题之内帮你找到真正的问题。专家会诊要求专家之间必须互相质疑，在分歧里找到真正的信息。双向钢人论证必须把两边都论证到最强之后才让你选。

顺便说一下跟上游的关系。

如果你已经装了Matt的skills仓库，不用卸。老爷爷收录的时候都加了来源前缀，matt-grilling、kaz-leader、carl-idea-king，25个名字跟上游发布的名字零重合，不会覆盖你已装的任何skill。

我在做这个东西的过程中一直在想一件事。

我们这个时代不缺好提示语，到处都是，GitHub上更多。

但大部分使用方式是，看到一条好的，收藏，然后再也不看了。

我称之为薛定谔的看。

原因是提示语库带来的认知负担太重了。你面前有25条常用提示语甚至更多，每一条都需要你先理解它是干什么的，适合什么场景，跟其他几条的区别是什么，然后在你卡住的那一刻，从里面精确地想起来该用哪一条。

这件事对人类来说太难了。

但对AI来说，是一次匹配。

![Image](https://mmbiz.qpic.cn/mmbiz_gif/VNz1x8bH8FznWIibNyI0NFp94fibZ3dS0Hl6X1zAxkuj7JicKyBGGl0rNhDYdYicUu7xbgnY9QCpWHAnviaRs1FjTUmu46ZELEM6QMv48BRmlj8o/640?wx_fmt=gif&from=appmsg#imgIndex=8)

所以正确的分工是，

我们负责感知自己卡在哪里，第一时间提出来。

AI负责从仓库里帮你挑提示语。

小说里的老爷爷也是这样，

非必要他不替主角打，

他就在主角进入秘境的时候说一句，

小子，你该往那边走。

然后主角自己无双割草拿好资源拿到手软，

我很希望我们都能体验上这种爽感。

@ 作者 / 卡尔

* * *

最后，感谢你看到这里👏如果喜欢这篇文章，不妨顺手给我们_点赞｜在看｜转发｜评论 📣_

如果想第一时间收到推送，不妨给个星标🌟

如果你有更有趣的玩法，欢迎聊聊🤝

更多的内容正在不断填坑中……

![图片](https://mmbiz.qpic.cn/mmbiz_jpg/YEhakvKZjXmCDLEEW1wClZOVGFURjmibJmciaYLNhp0N55Y6mPiaCj01eV8yzACqDvWDhicbPm07Wu7bboATuKgAbA/640?wx_fmt=jpeg#imgIndex=9)