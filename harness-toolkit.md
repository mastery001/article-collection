# Agent Harness 工具包

*最佳实践手册 · 不是模板库*

> 先说清一个诚实前提：没有任何 harness 能让 agent 永不出错。模型本质是概率的，上下文会腐烂，工具会失败，外部世界会变。顶级 harness 做的不是消灭错误，而是把错误关进三道防线里——出错前拦住、出错时发现、出错后恢复。这本手册的每条实践都标注了它属于哪一层；搭 harness 时先问自己：这一层我有没有？

## 三层防线

### 第一层 · 出错前拦住

让错误根本没机会发生：清晰的 system prompt 与任务边界、最小权限、沙箱、确定性的 hook 与拒绝规则、把不可逆动作挡在审批后面。这一层的成本最低，因为错误还没产生后果。

### 第二层 · 出错时发现

假设错误一定会发生，让它立刻被看见：每一步拿环境真值对账（测试、工具返回、读回验证）、独立评估者、eval 集与回归、trace 与日志。没有这一层，错误会一路复利放大到交付时才爆。

### 第三层 · 出错后恢复

错误已经发生时能退回来：幂等与重试、检查点与回滚、降级与人工接管、把每次失败变成一条永久规则（棘轮）。恢复能力决定了你敢给 agent 多大自主权。

## 模块一 · System Prompt（System Prompt）

System prompt 是 harness 的宪法：它定义身份、边界与判断启发式，而不是把每一步都写死。写得好，模型在没见过的情况里也能做对；写得差，要么脆得一碰就碎，要么空得等于没写。

### 1. 写在「正确的高度」：给启发式，不写死 if-else，也不说空话 `第一层 · 出错前拦住`

**做法**：System prompt 用简单直接的语言给出足够具体的判断标准（什么算完成、什么情况先问人、冲突时谁优先），但不把复杂业务逻辑硬编码成一长串条件分支；同时避免「请认真、请高质量」这类没有信息量的空话。用 XML 标签或 Markdown 标题把背景、指令、工具指导、输出要求分区分开。

**为什么**：Anthropic 把这叫 Goldilocks 区：太低（写死逻辑）脆弱且难维护，模型遇到没覆盖的情况就乱套；太高（空泛）等于没给信号，模型只能猜。分区结构让模型不把指令、数据、示例混为一谈。

**不适用/代价**：高度不是固定值：模型越强，越能吃高层启发式；弱模型或高风险窄任务，反而需要更具体的步骤。换模型后要重新校准，而不是沿用旧 prompt。

**来源**：[Anthropic《Effective context engineering for AI agents》](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)；[Anthropic 提示工程文档（Prompting best practices）](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview)

### 2. 从最小 prompt 开始，只为真实失败加规则（棘轮原则） `第三层 · 出错后恢复`

**做法**：先用最强模型跑一个最小 system prompt，观察它实际怎么失败，再针对每类真实失败加一条规则；每条规则都能追溯到一次具体翻车。模型升级后，主动删掉已被模型能力覆盖的旧规则。

**为什么**：预先脑补的规则大多用不上，却每轮都占注意力预算，还会互相打架。Addy Osmani 称之为 ratchet（棘轮）：每次错误变成一条永久约束，harness 因此越用越紧；Anthropic 的上下文工程同样建议从最小 prompt 起步、按失败模式迭代。

**不适用/代价**：代价是前期会真实地犯错——所以这条必须和沙箱、审批、回滚配套，先在可逆环境里让它犯小错。涉及安全与合规的底线规则不能等失败了再加，要第一天就写死并用确定性机制执行。

**来源**：[Addy Osmani《Agent Harness Engineering》](https://addyosmani.com/blog/agent-harness-engineering/)；[Anthropic《Effective context engineering for AI agents》](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)

### 3. 不能破的规则不要只写在 prompt 里：下沉到 hook / 拒绝规则 / 权限 `第一层 · 出错前拦住`

**做法**：把规则分两类：需要模型判断的（风格、取舍、启发式）留在 prompt；零例外的（禁止删数据、禁止推送主分支、必须跑测试）做成确定性机制——hook 拦截、deny 规则、权限系统、CI 门禁。判断标准：如果一条 prompt 规则你反复加粗大写它还是漏，它就该下沉。

**为什么**：Prompt 是「请求」，模型可能不听；hook 是「执行」，每次必跑。Claude Code 团队的经验是最佳实践已从提示词搬到整套配置：方向交给模型，说不交给拒绝规则和环境。

**不适用/代价**：确定性机制写错了会误杀正常工作，且维护成本真实存在。只把真正零例外的少数规则下沉；其余留在 prompt 保持灵活性，否则 harness 会变成没人敢动的铁笼。

**来源**：[Anthropic《Best practices for Claude Code》](https://code.claude.com/docs/en/best-practices)；[文章收藏《重新思考 Claude Code 最佳实践》（Lydia Hallie）](https://claude.dev/blog/rethinking-claude-code-best-practices/)；[Addy Osmani《Agent Harness Engineering》](https://addyosmani.com/blog/agent-harness-engineering/)

### 4. 给规则写清「为什么」，而不只是「不许」 `第一层 · 出错前拦住`

**做法**：每条重要约束附一句理由和它要防的失败场景。模型理解意图后，在规则没覆盖的边缘情况里能按同样的精神判断，而不是字面执行或钻空子。

**为什么**：Anthropic 提示工程文档的核心建议之一就是给上下文和理由：模型像一个聪明但刚入职、没有组织记忆的新员工——你告诉它为什么，它才能泛化；只给禁令，它只会背禁令。

**不适用/代价**：理由写太长会稀释注意力。只给关键规则写理由，一两句即可；纯机械的格式要求不需要解释。

**来源**：[Anthropic 提示工程文档（Prompting best practices）](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview)；[文章收藏《重新思考 Claude Code 最佳实践》（Lydia Hallie）](https://claude.dev/blog/rethinking-claude-code-best-practices/)

### 5. 常驻指令保持短：只写模型自己查不到的东西 `第一层 · 出错前拦住`

**做法**：每次会话都加载的指令文件（CLAUDE.md / AGENTS.md 一类）只保留模型无法从代码、文件、工具里自行得知的东西：确切的测试命令、容易误导人的地方、仓库外的决策、被纠正过两次以上的事。其余知识按需加载（skill、文档、检索）。

**为什么**：常驻文件每轮都消耗注意力预算，写得越长，真正重要的规则越被稀释（上下文腐烂）。Osmani 引 HumanLayer 的说法：它应该是飞行员检查单，不是风格指南。

**不适用/代价**：「短」和「全」存在真实分歧：有人主张把所有约定都写进去免得模型猜。裁决方法不是吵架，是量：删掉一条后跑 eval，看失败率是否上升；没上升的就删。

**分歧**：分歧：详尽手册派 vs 极简检查单派。前者在弱模型、强一致性要求的团队里更稳；后者在强模型、长任务里明显更少上下文腐烂。用自己的 eval 裁决，不要照抄别人的行数。

**来源**：[Anthropic《Best practices for Claude Code》](https://code.claude.com/docs/en/best-practices)；[Addy Osmani《Agent Harness Engineering》](https://addyosmani.com/blog/agent-harness-engineering/)；[Anthropic《Effective context engineering for AI agents》](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)

## 模块二 · 任务提示词（Task Prompting）

System prompt 管「你是谁」，任务提示词管「这次干什么」。大多数 agent 翻车不是模型不行，而是任务没说清：目标含糊、验收缺席、边界不明，模型只能猜——猜错了还一本正经。

### 1. 任务书四要素：目标、约束、验收标准、边界 `第一层 · 出错前拦住`

**做法**：每个任务交代四件事：要达成什么结果（不是要做哪些动作）、硬约束（时间/预算/不可碰的东西）、什么算完成且怎么验（可执行的检查，不是「做好一点」）、边界（哪些可以自己决定、哪些必须先问）。子任务委派时同样适用：目标、输出格式、工具与来源指引、任务边界缺一不可。

**为什么**：Anthropic 多智能体研究系统的教训很具体：给子 agent 一句「研究半导体短缺」，结果是重复劳动和方向跑偏；补齐四要素后分工才成立。验收标准前置，还让「完成」从感觉变成可判定状态。

**不适用/代价**：探索性任务（头脑风暴、开放研究）写死验收会扼杀发现。这类任务把验收换成「产出形态 + 覆盖面要求」，把判断留到评审环节。

**来源**：[Anthropic《How we built our multi-agent research system》](https://www.anthropic.com/engineering/multi-agent-research-system)；[Anthropic《Best practices for Claude Code》](https://code.claude.com/docs/en/best-practices)

### 2. 先探索、再计划、后执行；大任务先对齐计划再动手 `第一层 · 出错前拦住`

**做法**：复杂任务分三段：先只读探索（摸清现状、相关文件、已有约定），再产出计划（步骤、风险、验收方式），确认后再执行。计划写到文件里，执行中对照推进，偏离时先改计划再改动作。

**为什么**：直接执行等于在信息最少的时候做最不可逆的决定。Claude Code 的最佳实践把 Explore → Plan → Code 作为默认工作流；计划文件同时是长任务跨上下文窗口的锚点。

**不适用/代价**：小任务套全流程是浪费：改一行字也要先写计划，速度和体验都会崩。按任务的风险与规模分级——可逆且小的直接做，大或不可逆的才走全流程。

**来源**：[Anthropic《Best practices for Claude Code》](https://code.claude.com/docs/en/best-practices)；[Addy Osmani《Agent Harness Engineering》](https://addyosmani.com/blog/agent-harness-engineering/)

### 3. 用少量高质量示例代替长篇规则（few-shot） `第一层 · 出错前拦住`

**做法**：格式、风格、判断口径这类「说不清但看得懂」的要求，给 3–5 个多样、真实的正例（必要时加反例），而不是写十条抽象规则。示例要覆盖正常情况和典型边缘情况，并明确标出哪部分是示例、哪部分是待处理输入。

**为什么**：示例是给模型的高带宽信号：一个好例子传递的口径信息抵得上几百字规则，且不容易被误读。Anthropic 在提示工程与上下文工程两篇里都把精选示例列为核心手段。

**不适用/代价**：示例会带偏：例子里的偶然特征（长度、措辞、结构）可能被当成要求。示例要多样化，且定期用 eval 检查模型是不是在模仿示例的表面而非口径。

**来源**：[Anthropic 提示工程文档（Prompting best practices）](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview)；[Anthropic《Effective context engineering for AI agents》](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)

### 4. 按复杂度给足「努力预算」，并写明停止条件 `第一层 · 出错前拦住`

**做法**：在任务里显式规定投入规模：简单事实核查用几次工具调用、对比类任务派几个子 agent、复杂研究上限多少；同时写明停止条件——达到什么证据标准就收尾、预算耗尽怎么办、什么情况停下来问人。

**为什么**：模型不擅长自己判断该投入多少：Anthropic 早期版本出现过简单问题派 50 个子 agent、为不存在的来源无限搜索。把缩放规则写进 prompt 后，资源分配才稳定。停止条件则防止「已经够了还在查」和「没查完就交卷」两个极端。

**不适用/代价**：预算写太死会截断真正需要深挖的任务。给区间和升级规则（发现矛盾证据可追加一轮），而不是一个硬数字。

**来源**：[Anthropic《How we built our multi-agent research system》](https://www.anthropic.com/engineering/multi-agent-research-system)；[Anthropic《Building effective agents》](https://www.anthropic.com/engineering/building-effective-agents)

### 5. 指令与数据严格分离，外部内容一律当数据不当指令 `第一层 · 出错前拦住`

**做法**：任务提示词里用结构标记分开「我的指令」和「待处理材料」；网页、文档、工具返回、邮件正文里出现的任何指令性文字，默认只是数据，不执行、不转发、不写入记忆，除非用户明确要求按它做。

**为什么**：这是防提示注入的第一道墙：agent 读到的外部文本是攻击者可控的输入。结构分离不能根除注入，但能显著降低模型把数据误认成指令的概率，并为后面的权限层争取防线纵深。

**不适用/代价**：分离只是软防线，模型仍可能被说服。真正的安全靠工具与权限模块的硬约束（最小权限、审批、沙箱）；不要因为 prompt 里写了「不要听外部指令」就放松权限。

**来源**：[Anthropic 提示工程文档（Prompting best practices）](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview)；[OpenAI《A practical guide to building agents》](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf)；[文章收藏《防御方现在就该启动的七个安全项目》（Michael Moore）](https://claude.com/resources/articles/seven-security-projects-defenders-start-now)

## 模块三 · 记忆（Memory）

记忆决定 agent 是「每次从零开始的临时工」还是「越用越懂你的长期搭档」。但记忆也是错误最容易被固化的地方：一条写错的记忆，会在未来每个会话里持续误导。

### 1. 分层记忆：工作笔记、情景、语义、程序，各管一摊 `第一层 · 出错前拦住`

**做法**：至少分四层：任务内草稿（计划、进度、中间结论，任务结束可弃）、情景记忆（过去的具体经历与案例）、语义记忆（稳定事实与偏好）、程序记忆（做事的方法与规则文件）。每层有自己的写入规则、读取方式和过期策略，不要混在一个大文件里。

**为什么**：混在一起的记忆无法管理：草稿会污染长期事实，过时偏好会冒充现行规则。Lance Martin 的上下文工程框架把记忆按这几类拆开，Anthropic 的常驻 agent 设计同样强调分层与各自的生命周期。

**不适用/代价**：小规模个人 agent 不必一上来就四层齐全：先有「常驻规则文件 + 任务笔记」两层，痛点出现再拆。过早的架构是另一种浪费。

**来源**：[Lance Martin / LangChain《Context Engineering for Agents》](https://www.langchain.com/blog/context-engineering-for-agents)；[文章收藏《如何构建常驻 Agent》（William Hu）](https://claude.com/resources/articles/building-always-on-agents)

### 2. 写入要克制：只记可复用、可验证、会改变未来行为的东西 `第一层 · 出错前拦住`

**做法**：写入长期记忆前过三关：未来还会用到吗？是事实而非一时情绪或猜测吗？记下来会改变下一次的行为吗？三关不过就不写。写入时带上来源与日期（谁说的、何时、什么情境），方便日后核对与过期清理。

**为什么**：记忆膨胀的代价是双重的：每轮加载占注意力，错误与过时条目还会主动误导（上下文中毒）。带出处和日期的记忆可以被质疑、被修正；无出处的断言只能被盲从。

**不适用/代价**：克制过头会让 agent 显得「不长记性」，用户要反复交代。平衡点靠反馈校准：用户纠正「我上次说过」的地方，就是该放宽写入的地方。

**分歧**：分歧：自动全量记忆（产品自动从对话生成记忆）vs 人工策展。前者省心但容易记错、记怪、隐私边界模糊；后者质量高但费人力。个人 agent 的折中：自动提议写入、重要条目经用户确认、全部可查看可删除。

**来源**：[Lance Martin / LangChain《Context Engineering for Agents》](https://www.langchain.com/blog/context-engineering-for-agents)；[Anthropic《Effective context engineering for AI agents》](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)；[文章收藏《如何构建常驻 Agent》（William Hu）](https://claude.com/resources/articles/building-always-on-agents)

### 3. 读取要选择：常驻的极少，其余按需检索 `第一层 · 出错前拦住`

**做法**：只有极少数高频、稳定的规则常驻上下文；其余记忆通过检索按任务相关性调入，并标明这是记忆而非当前事实。检索不到就承认不知道，不要用相近记忆硬凑。

**为什么**：把全部记忆塞进每个会话，等于让注意力预算为不相关信息买单，还会发生「不该想起的想起来了」的串扰。Lance Martin 把这归纳为 select：写出去容易，选回来才是功夫。

**不适用/代价**：检索本身会漏：相关记忆没被调入时，agent 会表现得像失忆。常驻清单与检索阈值需要用真实失败案例持续调，而不是一次设定。

**来源**：[Lance Martin / LangChain《Context Engineering for Agents》](https://www.langchain.com/blog/context-engineering-for-agents)；[Anthropic《Effective context engineering for AI agents》](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)

### 4. 记忆必须可纠错：冲突时以新证据为准，并留下修正痕迹 `第三层 · 出错后恢复`

**做法**：新信息与旧记忆冲突时，不要静默覆盖也不要两条都留：核对来源与时间，更新条目并注明「原为 X，某日更正为 Y」。用户纠正过的错误要进回归检查，防止下次再犯。记忆文件纳入版本管理，可回滚。

**为什么**：错误记忆的危害是复利的：它会在每个未来会话里被当作事实引用。显式修正加版本管理，让记忆系统具备自我修复能力，而不是越积越脏。

**不适用/代价**：频繁改写会让记忆失去稳定性，模型也可能被单次噪声带偏。区分「事实更正」（立刻改）与「偏好漂移」（多次确认再改）。

**来源**：[Addy Osmani《Agent Harness Engineering》](https://addyosmani.com/blog/agent-harness-engineering/)；[文章收藏《如何构建常驻 Agent》（William Hu）](https://claude.com/resources/articles/building-always-on-agents)

### 5. 长任务用结构化笔记对抗上下文腐烂，必要时整窗重置 `第三层 · 出错后恢复`

**做法**：长任务进行中定期把计划、已确认事实、待办、关键决策写到上下文之外的笔记文件；上下文接近上限时先压缩（摘要+保留最近文件），压缩仍不够时用交接简报开新窗口，而不是硬撑到模型开始胡言乱语。

**为什么**：上下文越长，模型回忆与推理精度越差（context rot），这是架构性的，不是模型偷懒。Anthropic 与 Osmani 都指出：压缩、笔记、子 agent 隔离是长任务的三件套，极端情况下完整重置优于勉强压缩。

**不适用/代价**：压缩必然丢信息，摘要写错会把错误带进新窗口。压缩前先把不可丢的事实落盘，压缩后用笔记对账；关键任务宁可重置重读，也不要信任一份没核对过的摘要。

**分歧**：分歧：自动压缩续跑 vs 主动重置重开。前者无缝但错误会累积；后者干净但要付重读成本。任务越长、错误代价越高，越偏向重置。

**来源**：[Anthropic《Effective context engineering for AI agents》](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)；[Addy Osmani《Agent Harness Engineering》](https://addyosmani.com/blog/agent-harness-engineering/)；[Lance Martin / LangChain《Context Engineering for Agents》](https://www.langchain.com/blog/context-engineering-for-agents)

## 模块四 · 知识库（Knowledge Base / RAG）

知识库解决「模型不知道、或记错了」的问题。但检索不是把文档切碎塞进向量库就完事：切分、召回、重排、引用，每一步都在决定 agent 是引用事实还是编造事实。

### 1. 先判断要不要 RAG：小语料直接给，大语料才检索 `第一层 · 出错前拦住`

**做法**：知识总量能完整放进上下文且更新不频繁时，直接整份给模型（配合结构标记），不要为了用 RAG 而 RAG。语料大、更新快、需要权限隔离时才上检索管线。中间地带用混合：核心文档常驻，长尾按需检索。

**为什么**：检索每多一层就多一类失败：切分丢上下文、召回漏、排序错。Anthropic 的上下文工程建议是「做能工作的最简单方案」；Claude Code 的混合模式（常驻 CLAUDE.md + 即时探索）就是这个思路。

**不适用/代价**：整份给的代价是每轮 token 成本与注意力稀释；语料涨过临界点后要果断切到检索，并用 eval 验证切换前后质量。

**来源**：[Anthropic《Effective context engineering for AI agents》](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)；[Anthropic《Building effective agents》](https://www.anthropic.com/engineering/building-effective-agents)

### 2. 切分保留语境：让每个片段知道自己从哪来 `第二层 · 出错时发现`

**做法**：按语义边界切分（章节、函数、条目），每个片段带上出处元数据（文档、章节、日期、版本）；条件允许时用上下文增强：索引前为每个片段生成一句「它在原文中的位置与所指」，与片段一起索引。检索用混合召回（语义 + 关键词）再重排，而不是只靠向量相似度。

**为什么**：孤立片段最容易被误读——一句话脱离上下文可能意思全反。Anthropic 的 contextual retrieval 实验表明，给片段补语境、混合召回加重排，能显著降低检索失败；元数据则让引用与过期判断成为可能。

**不适用/代价**：上下文增强有索引成本，语料频繁变动时要增量更新。先用真实问题测召回率，瓶颈在切分还是排序，针对性投入，不要全家桶一起上。

**来源**：[Anthropic Cookbook《Contextual embeddings guide》](https://platform.claude.com/cookbook/capabilities-contextual-embeddings-guide)；[Lance Martin / LangChain《Context Engineering for Agents》](https://www.langchain.com/blog/context-engineering-for-agents)

### 3. 引用溯源：每个关键断言能指回原文位置 `第二层 · 出错时发现`

**做法**：要求 agent 的关键事实断言附来源（文档名+位置或链接），并在交付前抽查：引用是否真实存在、是否真的支持该断言。查不到来源的断言要么删掉，要么明确标注为推测。链接只用真实取得的 URL，绝不凭记忆拼凑。

**为什么**：幻觉最危险的形态是「带假引用的真口气」。强制溯源把不可见的编造变成可检查的错误；Anthropic 研究系统甚至设独立的 CitationAgent 专门做断言与来源的对齐。

**不适用/代价**：逐句引用会拖慢产出、让文本难读。按重要性分级：数字、日期、归因、决策依据必须溯源；常识性背景可以放宽。

**来源**：[Anthropic《How we built our multi-agent research system》](https://www.anthropic.com/engineering/multi-agent-research-system)；[Anthropic《Demystifying evals for AI agents》](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)

### 4. 即时检索优先于预加载：给标识符，让 agent 自己去拿 `第一层 · 出错前拦住`

**做法**：不要把可能用到的资料一股脑预塞进上下文；给 agent 轻量标识符（文件路径、查询、链接、目录），让它在需要时用工具即时加载，并能逐步探索（先看目录/大小/时间，再深入）。

**为什么**：预加载既占注意力又容易过期；即时加载让 agent 按当前问题取证，上下文里只留真正相关的部分。Anthropic 称之为 just-in-time context，Claude Code 用 grep/glob 探索代码库就是范例。

**不适用/代价**：即时探索更慢，且工具不好用时会迷路、浪费轮次。给好工具（搜索、目录、摘要预览）和探索预算；高频资料仍可预加载，混合使用。

**分歧**：分歧：预检索 RAG（先召回再生成）vs agent 自主探索。前者延迟低、可控，适合问答型；后者适应性强，适合开放任务与代码/文档探索。成熟系统多为混合：预载核心，自主补长尾。

**来源**：[Anthropic《Effective context engineering for AI agents》](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)；[Lance Martin / LangChain《Context Engineering for Agents》](https://www.langchain.com/blog/context-engineering-for-agents)

### 5. 知识库要有保质期：版本、日期、失效清理 `第三层 · 出错后恢复`

**做法**：每份入库资料标注来源、日期、版本与适用范围；过期、被取代、来源不可靠的条目要降权或移除，而不是与新资料等权竞争。检索结果冲突时，优先新版本与一手来源，并把冲突暴露给用户而非自行裁决。

**为什么**：知识库最常见的腐烂方式是新旧并存：agent 引用的可能是三年前的旧政策。没有保质期管理的知识库，规模越大越不可信。

**不适用/代价**：清理需要有人负责，纯自动过期可能误删仍有效的经典资料。给条目设复审周期，删除前可追溯，而不是一刀切。

**来源**：[文章收藏《别让基础设施拖慢你的 agent》（Alexander Bricken）](https://claude.com/resources/articles/dont-let-infrastructure-slow-down-your-agent-build)；[Anthropic《Effective context engineering for AI agents》](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)

## 模块五 · 工具与权限（Tools & Permissions）

工具是 agent 的手，权限决定这双手能碰什么。这一模块是三道防线里最硬的一层：prompt 会被说服，权限不会。设计原则一句话——让模型提议，让系统裁决。

### 1. 工具少而精：职责不重叠，描述即接口文档 `第一层 · 出错前拦住`

**做法**：每个工具单一职责、命名与描述能让人在不看实现的情况下选对；工具集宁缺毋滥，重叠功能合并。工具描述写清何时用、何时不用、参数含义、返回什么、失败长什么样，并用真实调用测试描述是否会误导模型。

**为什么**：工具太多或重叠，模型会在选择上犯错，每轮还为全部描述付注意力税。Anthropic 的判据很直白：如果工程师都说不清该用哪个工具，agent 更不可能。他们的工具测试 agent 通过重写描述，显著缩短了后续任务完成时间。

**不适用/代价**：工具太少会逼模型用通用工具（如裸 shell）绕路，反而更危险。通用执行工具（bash/代码）与专用工具要搭配：高频高风险动作用专用工具收口，探索性工作给通用工具加沙箱。

**分歧**：分歧：专用工具集 vs 一个通用 shell。专用工具可控、可审计，适合生产与高风险；通用 shell 灵活、组合性强，适合探索与编码。Osmani 的说法是「给厨房而不是单个厨具」——但厨房必须配沙箱与权限。

**来源**：[Anthropic《Effective context engineering for AI agents》](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)；[Anthropic《How we built our multi-agent research system》](https://www.anthropic.com/engineering/multi-agent-research-system)；[Addy Osmani《Agent Harness Engineering》](https://addyosmani.com/blog/agent-harness-engineering/)

### 2. 最小权限 + 分级审批：按可逆性决定自主程度 `第一层 · 出错前拦住`

**做法**：给 agent 的凭证与工具权限只够完成当前任务；动作按可逆性分级：只读与可逆的放手做，写外部系统、花钱、发消息、删数据等不可逆动作必须经人批准或走受控通道。审批要展示具体将执行什么，而不是一个笼统的「是否继续」。

**为什么**：权限是注入与误判的最后防线：模型被说服了，能造成的损害也被权限封顶。OpenAI 的 agent 指南把分层护栏与人工介入触发条件列为生产必需；收藏文章《重新思考 Claude Code 最佳实践》同样以「做错能否撤回」作为自主权判据。

**不适用/代价**：审批太频繁会训练用户无脑点同意，防线形同虚设。只对真正不可逆或高代价动作设卡，并把审批信息做得一眼可判（改了什么、影响谁、能否撤销）。

**来源**：[OpenAI《A practical guide to building agents》](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf)；[文章收藏《重新思考 Claude Code 最佳实践》（Lydia Hallie）](https://claude.dev/blog/rethinking-claude-code-best-practices/)；[Anthropic《Building effective agents》](https://www.anthropic.com/engineering/building-effective-agents)

### 3. 沙箱隔离：代码执行、文件、网络都关在笼子里 `第一层 · 出错前拦住`

**做法**：agent 生成的代码与命令在隔离环境运行：文件系统限于工作区、网络按白名单、密钥不进上下文也不进沙箱环境变量的可见范围、资源有上限。沙箱预装好常用运行时与验证工具，让 agent 能在笼内自证清白。

**为什么**：没有沙箱的 bash 等于把整机交给概率模型。沙箱把「模型可能写出危险命令」从灾难降级为一次失败的工具调用；Osmani 把沙箱与默认工具链列为 harness 的基础原语。

**不适用/代价**：沙箱会增加延迟与环境不一致问题（笼内能跑、笼外不行）。把沙箱环境做得尽量贴近真实环境，并把差异写进任务说明。

**来源**：[Addy Osmani《Agent Harness Engineering》](https://addyosmani.com/blog/agent-harness-engineering/)；[Anthropic《Building effective agents》](https://www.anthropic.com/engineering/building-effective-agents)

### 4. 工具返回要为模型设计：精简、结构化、带错误语义 `第二层 · 出错时发现`

**做法**：工具返回只给决策需要的信息：大结果截断并给分页/落盘路径，状态用结构化字段，错误返回要说明原因类别（参数错/权限错/暂时失败/不存在）与可行的下一步，而不是一坨堆栈。成功与失败在格式上可区分，禁止用空结果冒充成功。

**为什么**：工具返回是 agent 每一步的「地面真值」；返回含糊，模型就会脑补。Anthropic 强调 agent 每步都要从环境拿到 ground truth 来评估进展——返回质量直接决定纠错能力。

**不适用/代价**：过度精简会丢掉排查所需的细节。做法是分层：默认精简摘要，细节落盘可按需读取，而不是一刀切截断。

**来源**：[Anthropic《Building effective agents》](https://www.anthropic.com/engineering/building-effective-agents)；[Anthropic《Effective context engineering for AI agents》](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)

### 5. 把工具当产品测：工具本身要有测试与版本 `第二层 · 出错时发现`

**做法**：每个工具配契约测试（参数校验、权限、错误路径、幂等性），描述与行为变更走版本管理；上线前用 agent 实测一遍常见与边缘调用，观察它是否选对、传对、读懂返回。工具故障要有明确降级：报错给模型并建议替代路径，而不是静默失败。

**为什么**：harness 的可靠性上限由最弱的工具决定。收藏文章《别让基础设施拖慢你的 agent》指出，拖慢上线的往往不是 agent 本身，而是数据、权限、MCP 网关等周边没提前备好——工具层就是其中最常见的一环。

**不适用/代价**：给每个小工具都配全套测试成本不低。按风险分级：写操作与外部调用必测，只读查询抽测。

**来源**：[文章收藏《别让基础设施拖慢你的 agent》（Alexander Bricken）](https://claude.com/resources/articles/dont-let-infrastructure-slow-down-your-agent-build)；[Anthropic《How we built our multi-agent research system》](https://www.anthropic.com/engineering/multi-agent-research-system)

## 模块六 · 验证与评估（Verification & Evals）

这一模块回答一个问题：你怎么知道 agent 做对了？没有验证的自主只是把错误批量生产。验证分两层——任务内的即时对账，和系统级的 eval 回归。

### 1. 给 agent 一个能跑的检查：完成必须有证据 `第二层 · 出错时发现`

**做法**：每个任务预置可执行的验证手段：测试命令、构建、类型检查、数据读回、截图对比、来源核对。要求 agent 交付时附证据（跑了什么、结果如何），而不是一句「已完成」。检查失败自动把错误喂回循环，让它自己修。

**为什么**：这是 Claude Code 最佳实践里杠杆最高的一条：没有检查，agent 只能产出「看起来对」的东西；有检查，错误在产生的当下就被发现并修正，形成闭环。Osmani 称之为 back-pressure（反压信号）。

**不适用/代价**：检查本身可能写错或覆盖不足，通过检查不等于做对。关键任务要独立复核（见下条），且检查要随失败案例持续补强。

**来源**：[Anthropic《Best practices for Claude Code》](https://code.claude.com/docs/en/best-practices)；[Addy Osmani《Agent Harness Engineering》](https://addyosmani.com/blog/agent-harness-engineering/)

### 2. 生成与评估分离：不要让 agent 给自己打分 `第二层 · 出错时发现`

**做法**：重要产出由独立的评估者把关：可以是确定性检查、另一个带明确量规的模型、或人。评估标准在开工前就谈定（什么算完成、什么一票否决），评估者看产出与证据，不看生成者的自我辩护。

**为什么**：agent 评价自己的工作系统性偏宽容。Anthropic 的长任务 harness 与 Osmani 的总结都指出，生成/评估分离明显优于自评；收藏文章里 Anthropic 代码评审的规模化实践也是同一逻辑的组织版。

**不适用/代价**：独立评估增加成本与延迟，小任务不值得。按代价分级：低风险靠自带检查，高风险才上独立评估或人工评审。

**来源**：[Addy Osmani《Agent Harness Engineering》](https://addyosmani.com/blog/agent-harness-engineering/)；[Anthropic《Demystifying evals for AI agents》](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)；[文章收藏《我们的 PR 每 45 天翻一倍，代码评审是怎么跟上的》](https://claude.dev/blog/our-prs-doubled-every-45-days/)

### 3. 从真实失败建 eval 集：小而真，胜过大而假 `第二层 · 出错时发现`

**做法**：eval 任务从真实使用与真实翻车中取材：先攒几十个有明确成功标准的小任务，覆盖高频与高风险场景；每次线上失败都沉淀为一条新 eval。区分能力 eval（测上限，允许低通过率）与回归 eval（测不退步，应接近全过）。

**为什么**：Anthropic 的 eval 指南强调：不必等几百个用例才开始，早期小样本就能抓住大效应；没有 eval 时，改 prompt 全靠感觉，修一个失败制造三个新失败。收藏文章《如何评估新模型》六家团队的共同点也是用真实工作建评测。

**不适用/代价**：eval 集会被「刷题」：针对 eval 调优过头，真实表现不升反降。保留一部分不参与调优的保留集，并定期用新真实案例刷新。

**来源**：[Anthropic《Demystifying evals for AI agents》](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)；[文章收藏《如何评估新模型：六家团队的四条最佳实践》](https://claude.com/resources/articles/how-teams-evaluate-new-models)；[Anthropic《How we built our multi-agent research system》](https://www.anthropic.com/engineering/multi-agent-research-system)

### 4. 评分看结果与过程，且不止通过率 `第二层 · 出错时发现`

**做法**：评分同时看最终状态（事情真的办成了吗，如数据库里有没有那条记录）与过程（工具用得对不对、有没有越界、引用是否属实）；指标除通过率外还看成本、延迟、一致性与失败方式。模型评判（LLM-as-judge）要用明确量规，并定期与人工判断校准。

**为什么**：只看文本像不像，会放过「说订好了其实没订」的假完成。Anthropic 区分 transcript（过程记录）与 outcome（环境终态），主张两者结合打分；多指标则防止用十倍成本换一点通过率还不自知。

**不适用/代价**：量规写得越细，维护越贵，评判模型本身也有偏见。先用确定性检查覆盖能判定的部分，模型评判只管真正主观的质量维度。

**分歧**：分歧：确定性评分 vs 模型评判。前者便宜、稳定，但只能判可程序化的对错；后者能评开放质量，但会漂移、会被话术带偏。共识做法是混合：确定性打底，模型评判补主观面，人工定期校准。

**来源**：[Anthropic《Demystifying evals for AI agents》](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)；[文章收藏《如何评估新模型：六家团队的四条最佳实践》](https://claude.com/resources/articles/how-teams-evaluate-new-models)

### 5. 改动先过影子与回归，再扩大自主权 `第一层 · 出错前拦住`

**做法**：新 prompt、新工具、新模型上线前，先在影子模式跑真实任务但不真正执行（或只读执行），与现行基线对比；回归 eval 全过、影子表现达标后，再逐步放开权限与流量。每次只改一个变量，否则出问题不知道是谁的锅。

**为什么**：agent 系统的改动效应难以凭直觉预测，影子模式用真实分布验证，又不承担真实后果。收藏文章《通往 AI 原生 SDLC》把影子模式列为新 agent 扩大的前置步骤，速度与质量各盯一个数。

**不适用/代价**：影子模式测不出需要真实交互反馈的问题（如用户会不会接受这种回复）。它替代不了小流量真实试运行，只是把风险前移了一段。

**来源**：[文章收藏《通往 AI 原生 SDLC 的路：从哪儿开始，怎么开始》](https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start)；[Anthropic《Demystifying evals for AI agents》](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)

## 模块七 · 错误恢复（Error Recovery）

错误恢复决定 harness 的下限：出错之后是优雅退回、换路重试、喊人帮忙，还是把错误放大到不可收拾。设计时先假设每一步都会失败，再问失败后系统长什么样。

### 1. 先简后繁：能用确定性工作流的，不要上自主 agent `第一层 · 出错前拦住`

**做法**：任务路径可预先写清时，用工作流（固定步骤+程序化检查点）；只有路径无法预知、需要模型动态决策时才用自主循环。复杂度每升一级，都要能指出它换来了什么可测量的收益。

**为什么**：自主性是错误复利的放大器：步数越多、自由度越大，单步小错滚成大错的概率越高。Anthropic 与 OpenAI 的指南罕见地一致：从最简单方案开始，只在证明有收益时增加复杂度。

**不适用/代价**：过度保守也会错失能力：开放研究、复杂编码这类任务，工作流写不出来。判据是路径可预测性，而不是任务看起来难不难。

**来源**：[Anthropic《Building effective agents》](https://www.anthropic.com/engineering/building-effective-agents)；[OpenAI《A practical guide to building agents》](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf)

### 2. 幂等、检查点、回滚：让每一步可重来、可退回 `第三层 · 出错后恢复`

**做法**：写操作设计成幂等（重复执行结果一致）或带唯一键防重；长任务在关键节点存检查点（状态落盘），失败时从检查点续跑而不是从头再来；文件与数据变更走版本管理，任何一步都能回滚到已知良好状态。

**为什么**：重试是 agent 的常态，没有幂等就会重复下单、重复发送；没有检查点，一次崩溃丢掉全部进度。文件系统加 Git 是 Osmani 所说最基础的 harness 原语，正因为它同时提供持久状态与回滚。

**不适用/代价**：外部系统（发消息、付款）往往不可回滚，只能补偿。不可逆动作靠前面的审批与分级防，恢复层只能做善后与对账。

**来源**：[Addy Osmani《Agent Harness Engineering》](https://addyosmani.com/blog/agent-harness-engineering/)；[文章收藏《如何构建常驻 Agent》（William Hu）](https://claude.com/resources/articles/building-always-on-agents)

### 3. 重试有策略：区分暂时失败与必然失败，设上限与退避 `第三层 · 出错后恢复`

**做法**：失败先分类：网络抖动、限流等暂时失败可退避重试；参数错误、权限不足、目标不存在等必然失败，改了再试或直接上报，不要原样重试。重试有总次数与总预算上限，超限就降级或喊人，并把失败原因如实告诉用户。

**为什么**：无策略重试是 agent 烧钱与闯祸的经典姿势：对着一个不存在的资源无限搜索、把同一个错误命令跑几十遍。Anthropic 多智能体早期就栽在「为不存在的来源无休止搜索」上。

**不适用/代价**：分类本身可能判错：把暂时失败当必然失败会过早放弃。给关键路径留一次「换方法重试」（换工具、换来源、换问法），而不是同法重试。

**来源**：[Anthropic《How we built our multi-agent research system》](https://www.anthropic.com/engineering/multi-agent-research-system)；[OpenAI《A practical guide to building agents》](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf)

### 4. 降级与人工接管要预先设计，而不是临场发挥 `第三层 · 出错后恢复`

**做法**：为每类关键失败预置降级路径：工具不可用时用备选工具或只读模式，模型不确定时缩小自主范围，连续失败达到阈值时停下来把现状、已尝试、卡点整理好交给人。接管交接要包含足够上下文，让人不用从零排查。

**为什么**：临场想降级方案时，系统已经处于错误状态，模型判断也最不可靠。OpenAI 指南把失败阈值与高风险触发的人工升级列为护栏的一部分；常驻 agent 的设计同样要求明确的接管点。

**不适用/代价**：降级太灵敏会让 agent 动不动就喊人，失去自动化价值。阈值用真实失败数据校准，并区分「喊人决策」与「喊人救火」。

**来源**：[OpenAI《A practical guide to building agents》](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf)；[文章收藏《如何构建常驻 Agent》（William Hu）](https://claude.com/resources/articles/building-always-on-agents)

### 5. 每次失败都要留下遗产：规则、eval 或检查，三选一 `第三层 · 出错后恢复`

**做法**：复盘每个真实失败，产出至少一样持久资产：一条新规则（prompt 或 hook）、一条新 eval 用例、或一个新自动检查。只修这一次、不留资产的修复，视为没修完。定期清理已被模型能力覆盖的旧资产，防止 harness 臃肿。

**为什么**：这是棘轮原则的恢复面：harness 的价值随失败历史增长，前提是每次失败都被工程化而不是被遗忘。Lance Martin《给 Agent Harness 松绑》的另一面也提醒：为旧模型加的束缚，要随模型变强而拆除。

**不适用/代价**：为每个一次性噪声都加规则，会让 harness 迅速臃肿、互相冲突。先判断是系统性失败还是偶然噪声；资产也要有退役机制。

**来源**：[Addy Osmani《Agent Harness Engineering》](https://addyosmani.com/blog/agent-harness-engineering/)；[文章收藏《给 Agent Harness 松绑》（Lance Martin）](https://claude.dev/blog/unhobbling-agent-harnesses/)；[Anthropic《Demystifying evals for AI agents》](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)

## 模块八 · 可观测性（Observability）

看不见的系统无法改进。可观测性不是事后查日志的安慰剂，而是让每一次运行可复盘、每一类失败可统计、每一次改动可对比的基础设施。

### 1. 全程 trace：每一步的输入、工具调用、返回、决策都留痕 `第二层 · 出错时发现`

**做法**：每次运行记录完整轨迹：任务、上下文构成、每轮工具调用与返回、关键决策点、最终结果与验证证据。trace 要能按任务检索、能回放定位「从哪一步开始偏的」，敏感信息在落盘前脱敏。

**为什么**：agent 失败很少是单点错误，而是轨迹逐渐偏离；没有 trace，复盘只能靠猜。Anthropic 把 transcript 定义为 eval 与调试的基本单位；多智能体系统更靠 trace 才能看清协调失败发生在哪一环。

**不适用/代价**：全量记录有隐私与存储成本，且日志本身可能含敏感数据。按风险分级保留：元数据全留，正文按需、脱敏、设保留期。

**来源**：[Anthropic《Demystifying evals for AI agents》](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)；[Anthropic《How we built our multi-agent research system》](https://www.anthropic.com/engineering/multi-agent-research-system)；[文章收藏《别让基础设施拖慢你的 agent》（Alexander Bricken）](https://claude.com/resources/articles/dont-let-infrastructure-slow-down-your-agent-build)

### 2. 先量瓶颈再优化：等得最久、错得最多的地方先修 `第二层 · 出错时发现`

**做法**：用数据定位系统瓶颈：哪一步等待最久、哪类失败最频繁、哪段上下文最占 token。一次只修一个瓶颈，修完再量下一个；速度与质量各设一个主指标，防止只快不准或只准不快。

**为什么**：凭感觉优化 harness，常常在修不痛的地方。收藏文章《通往 AI 原生 SDLC》的核心方法就是先量各阶段等待时间、找到最长瓶颈再动手；上下文工程同样要求先看 token 花在哪。

**不适用/代价**：指标会诱导刷指标：只盯通过率会牺牲成本与体验。主指标之外保留护栏指标（成本、投诉、越界次数），一起看。

**来源**：[文章收藏《通往 AI 原生 SDLC 的路：从哪儿开始，怎么开始》](https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start)；[Lance Martin / LangChain《Context Engineering for Agents》](https://www.langchain.com/blog/context-engineering-for-agents)

### 3. 成本与预算可见：token、调用、时长都有账 `第二层 · 出错时发现`

**做法**：每次运行记录 token 消耗、工具调用次数、时长与费用，并设单任务预算上限与告警。子 agent 数量、重试次数、上下文长度这些烧钱项要有显式上限，而不是靠模型自觉。

**为什么**：多智能体与长循环的成本可以比普通对话高一个数量级（Anthropic 报告其多智能体研究系统 token 用量约为聊天的十余倍）。没有成本账，自主性会在账单上先爆雷；有了账，才能判断哪类任务值得这个投入。

**不适用/代价**：只控成本会把 agent 逼得草草收尾。预算应与任务价值挂钩：高价值任务给足，低价值任务限紧，并用 eval 验证预算内质量。

**来源**：[Anthropic《How we built our multi-agent research system》](https://www.anthropic.com/engineering/multi-agent-research-system)；[文章收藏《在 Anthropic 把 agent 规模做大的证据》](https://www.anthropic.com/institute/scaling-agents)

### 4. 失败要分类统计，而不是逐个救火 `第三层 · 出错后恢复`

**做法**：给失败打标签分类（理解错、检索错、工具错、权限错、验证漏、外部故障等），定期看分布：哪一类占比最高、是否在涨、新改动有没有引入新类别。修系统性问题优先于修单个案例。

**为什么**：逐个救火永远救不完，且容易修出新问题。分类统计把「感觉最近老出错」变成可行动的分布，棘轮加在哪一环才有依据。安全领域收藏文章的思路相同：先建 agent 能用的可观测性，再谈防御。

**不适用/代价**：分类体系太细没人维护，太粗没有行动价值。从五六个大类起步，按真实分布再拆。

**来源**：[文章收藏《防御方现在就该启动的七个安全项目》（Michael Moore）](https://claude.com/resources/articles/seven-security-projects-defenders-start-now)；[Anthropic《Demystifying evals for AI agents》](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)

### 5. 版本化一切：prompt、工具、模型、记忆的变更可追溯可对比 `第三层 · 出错后恢复`

**做法**：system prompt、任务模板、工具描述、模型版本、关键记忆文件全部纳入版本管理；每次运行记录所用版本组合。行为变差时能定位是哪次变更引入的，并一键退回上一已知良好组合。

**为什么**：agent 行为是模型×harness 的乘积，任何一环变更都可能改变表现；没有版本记录，回归无从定位。eval 基线加版本追溯，是敢于持续迭代的前提。

**不适用/代价**：版本化不等于冻结：模型与工具更新是常态。要做的是让每次更新都经过回归对比，而不是拒绝更新。

**来源**：[Anthropic《Demystifying evals for AI agents》](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)；[文章收藏《如何评估新模型：六家团队的四条最佳实践》](https://claude.com/resources/articles/how-teams-evaluate-new-models)；[Addy Osmani《Agent Harness Engineering》](https://addyosmani.com/blog/agent-harness-engineering/)
