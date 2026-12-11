# qws-zoom-out

这次开源的是一个「升维 Skill」，它是 [qwskill](../../README.md) 中的一个 Skill

通用 Agent 什么都能做，但每次都靠临场发挥，时好时坏，你问什么它就顺着答什么，你得一遍遍把它拉回来。让 Agent 动手之前，先调用 qws 升维：它先找到正确的问题，再找出一条更短的解决路线，Agent 直接去做，就能省掉大量无效的试错

英文名 Zoom Out 是镜头拉远的意思：贴得太近，只能看到眼前困住你的那一处；拉远以后，才看得见它在整件事里的位置，问题真正出在哪里

## 它能解决哪些问题

**还没开始，先找对路**

平时跑任务、做计划、拿主意，让 Agent 动手之前都可以先调用

- 一件事刚开始，不知道从哪下手：顺序一错，后面就要绕很多弯；
- 已经想好怎么做了：有些步骤其实可以不做；
- 不想跟 AI 来回讨论很多轮：一开始找对问题，后面的来回大部分都能省掉

**已经卡住，跳出局部**

改了很多遍还是不对，很可能是你一直在解决一个错的问题

- 盯着同一处反复改：问题可能不在这一处，而在整体的结构，甚至方向；
- 问题像打地鼠，改好一处又在别处冒出来：这些问题背后很可能是同一个原因；
- 几个 AI 各说各的，或者讨论了好几轮还是回到原点：你们比较方案的标准可能一直在变；
- 补丁越打越多、做法越加越多，结果反而越来越糟：每多加一条，都可能带出新的问题；
- 两个要求互相打架：顾了这头就丢了那头，怎么折中都不满意

不限领域：写作、自媒体、用 AI、设计、经营管理，也包括工作、生活和感情里要做的各种决定。想解决一件事，或者觉得自己被困住了，都可以调用它帮你解决

## 你会得到什么

一次调用得到一条完整回复：真正该解决的问题是什么、哪些做法可以不用再做、接下来具体怎么做。你已有的稿子和方案，会保留你原来的判断，只改真正出问题的那一处

## 使用

在你卡住的地方，直接输入：

```text
/qws-zoom-out
```

也可以通过 [qwskill 统一入口](../../README.md#使用) `/qws` 调用。你在同一件事上反复修改仍不满意时，Agent 也会在回复末尾提醒一句可以升维，不打断原来的任务

例如：

> /qws-zoom-out 我打算这样做，你帮我判断一下对不对？

> /qws-zoom-out 这篇文章改了五六版，每次改完都觉得好一点，看着还是不太满意。还能怎么改？

> /qws-zoom-out 两个方案各有道理，问了几个 AI 也拿不定主意。到底选哪个？

一句话也能用，它会结合上下文来回答。把你自己想要的结果和困惑说清楚，比如已经试过什么、有什么限制，答案会更具体、更准确

你的项目里如果放着账号定位、已发布内容这类资料，它会拿来参考，结论更贴合你的情况

每次调用，它会对当前这个问题完整走一遍。换了新的问题，或者补充了新的情况，想让它重新判断，再调用一次升维就行

安装与更新见 [qwskill 首页](../../README.md#安装与更新)

## 它怎样工作

- **先看问题本身问得对不对**

  问偏了，就告诉你真正该问的问题，并直接回答它

- **省掉白费力气的事**

  你正在做、打算做的事里，哪些不做也行、哪些该换个做法，直接告诉你

- **盯住你最终要什么**

  做到一半再调用，它也会回到这件事最开头你要什么，不会被中途冒出来的小目标带偏

- **找到真正该改的地方**

  告诉你问题到底出在哪，以及这类问题一般怎么解决

- **卡死了也能找到出路**

  两个要求打架，帮你找到不用硬折中的办法；拿不准的方案，提前找出它会败在哪；改了很多轮的东西，帮你看清从头做会是什么样

## 设计依据（不参与每次运行）

以下内容说明这些判断规则的来源，不参与每次运行，也不会出现在回复里

### 判断问题对不对

- Ian Mitroff 的第三类错误（精确地解决了错误的问题），用于说明为什么要先判断问题、再作答，参考 [Type III error](https://en.wikipedia.org/wiki/Type_III_error)
- Paul Watzlawick、John Weakland、Richard Fisch 的一阶与二阶改变，用于判断「做法本身维持了问题」，参考 [Change: Principles of Problem Formation and Problem Resolution](https://www.goodreads.com/book/show/9963373)
- Jacques Hadamard 的适定问题，用于判断一个问题有没有确定的答案，参考 [Well-posed problem](https://en.wikipedia.org/wiki/Well-posed_problem)
- 语言哲学中的预设失败，用于检查问题里藏着的错误前提，参考 [Presupposition Verification for Question-Answering](https://arxiv.org/pdf/2101.00391)
- Thomas Wedell-Wedellsborg 的问题重构，用于先设定问题、再求解的顺序，参考 [Are You Solving the Right Problems?](https://hbr.org/2017/01/are-you-solving-the-right-problems)
- Donald Schön 的反思性实践与问题设定，用于检查当前框架本身是否需要重设，并让事实反馈检验新框架，参考 [MIT 反思性实践课程书目](https://ocw.mit.edu/courses/11-965-reflective-practice-an-approach-for-expanding-your-learning-frontiers-january-iap-2007/pages/readings/)
- Chris Argyris 的双环学习，用于检查支配行动的目标、规则和前提，参考 [Double Loop Learning in Organizations](https://hbr.org/1977/09/double-loop-learning-in-organizations)
- Horst Rittel 与 Melvin Webber 的棘手问题，用于提醒问题定义与解法会互相影响，参考 [Dilemmas in a General Theory of Planning](https://doi.org/10.1007/BF01405730)
- Ralph Keeney 的价值导向思考，用于区分目的与手段、找到根本目标，参考 [Applying Value-Focused Thinking](https://scholars.duke.edu/publication/780161)
- Clayton Christensen 的「用户要完成的任务」，用于找到手段背后的需要，参考 [Know Your Customers' Jobs to Be Done](https://hbr.org/2016/09/know-your-customers-jobs-to-be-done)
- George Pólya 的《怎样解题》，用检查特殊情形和极端情形来检验猜想，参考 [How to Solve It](https://en.wikipedia.org/wiki/How_to_Solve_It)
- Robert Lucas 的卢卡斯批判，用于判断其他参与者适应之后方案是否失效，参考 [Econometric Policy Evaluation: A Critique](https://ideas.repec.org/a/eee/crcspp/v1y1976ip63-64.html)

### 哪些做法可以不要

- Gabrielle Adams 等人关于减法的实验，发现人在改进事物时容易只想到增加、忽略删减，用于主动检查哪些做法可以不要，参考 [People systematically overlook subtractive changes](https://pubmed.ncbi.nlm.nih.gov/33828317/)
- Stellan Ohlsson 的表征转换理论，用于说明去掉自己默认的限制、把当成一整块的东西拆开，是产生突破的两种方式，参考 [Constraint relaxation and chunk decomposition in insight problem solving](https://www.kognition.uni-koeln.de/literature/Knoblich_etal_1999.pdf)
- Jason Pierce 与 Herman Aguinis 的过犹不及效应，用于判断手段做满后是否起反作用，参考 [The Too-Much-of-a-Good-Thing Effect in Management](https://homepages.se.edu/cvonbergen/files/2012/12/The-Too-Much-of-a-Good-Thing-Effect-in-Management.pdf)

### 问题出在哪一层、查到哪里停

- Donella Meadows 的系统杠杆点，用于判断该在规则、结构、信息反馈还是目标上介入，参考 [Leverage Points](https://donellameadows.org/archives/leverage-points-places-to-intervene-in-a-system/)
- Jens Rasmussen 的抽象层级，用于从目的到具体做法分层看一个系统，参考 [Work domain analysis](https://en.wikipedia.org/wiki/Work_domain_analysis)
- Jens Rasmussen 关于动态社会中风险管理的研究，用于提醒问题常出在层与层的交接上，参考 [Risk management in a dynamic society](https://orbit.dtu.dk/en/publications/risk-management-in-a-dynamic-society-a-modelling-problem/)
- David Parnas 的模块分解准则，用于把经常变化的部分和不常变的部分分开，参考 [On the criteria to be used in decomposing systems into modules](https://blog.acolyer.org/2016/09/05/on-the-criteria-to-be-used-in-decomposing-systems-into-modules/)
- RFC 3439 中「分层被认为有害」一节，用于提醒层分得太多也会失败，参考 [RFC 3439](https://datatracker.ietf.org/doc/rfc3439/)
- Anthropic 的 Building effective agents，用于判断 AI 任务什么时候才需要拆给不同的智能体，参考 [Building effective agents](https://www.anthropic.com/research/building-effective-agents)
- Herbert Simon 的近似可分解系统，用于判断什么时候局部处理就足够、可以停止扩展，参考 [The Architecture of Complexity](https://www.andrew.cmu.edu/course/15-440/assets/READINGS/simon-architecture-of-complexity-1962.pdf)
- NASA 系统工程手册，用于父级需求追溯和整体验收，参考 [NASA Systems Engineering Handbook](https://www.nasa.gov/wp-content/uploads/2018/09/nasa_systems_engineering_handbook_0.pdf)
- Russell Ackoff 的四种处理方式（搁置、应付、求解、消解），用于决定投入多大力气处理，参考 [The Art of Problem Solving](https://www.wiley-vch.de/en/areas-interest/finance-economics-law/the-art-of-problem-solving-978-0-471-85808-9)

### 找不到突破时的角度

- Genrich Altshuller 的 TRIZ 分离原理，用于按时间、空间、条件或层级把互相冲突的要求分开，参考 [TRIZ Method](https://thinkinsights.net/consulting/triz-method)
- Gary Klein 的事前验尸，用于先假设方案失败、倒推原因，参考 [Pre-mortem](https://en.wikipedia.org/wiki/Pre-mortem)
- Lee Bolman 与 Terrence Deal 的四框架，用于从分工、人、利益和意义几个角度看同一件事，参考 [Four-Frame Model](https://www.businessballs.com/leadership-styles/four-frame-model-bolman-deal/)
- Russell Ackoff 的理想化设计与 Genrich Altshuller 的 TRIZ 理想最终结果，用于设想不用现有做法、从头设计时会怎样，参考 [Idealized Design](https://isfcolombia.uniandes.edu.co/images/2020-intersemestral/23_de_junio/ackoff1993.pdf)

### 内容与账号

- Maxwell McCombs 与 Donald Shaw 的议程设置，用于判断一条内容在账号长期议程中承担什么作用，参考 [The Agenda-Setting Function of Mass Media](https://doi.org/10.1086/267990)

## 项目信息与许可证

作者、致谢和许可证见 [qwskill 首页](../../README.md#项目信息)。本 Skill 与整个仓库一样采用 [CC BY-NC 4.0](../../LICENSE) 许可证
