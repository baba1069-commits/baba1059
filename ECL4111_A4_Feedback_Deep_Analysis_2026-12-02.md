# ECL4111 A4 数据收集工具：教授批注深度分析（给伦理申请用）

日期：2026-12-02　｜　执行：Claude Code　｜　A4 得分 23.1/30 (B+)
输入：
- `Yang_J_ECL4111_Assignment4_2611221719_-3583164_2.pdf`：教授批注版，22 页
- `ECL4111_A4_Pink_Feedback_EN_ZH.md`：55 条粉色批注的中英对照

方法：用 PyMuPDF 读取 PDF 的批注图层，逐条抽出批注框和它锚定的原文。PDF 里共有 111 个批注对象：**55 个粉色文字框**、**29 处红色删除线**（另有一处删除线锚到空白区域，没有计入）、**27 处黄色高亮**。中英对照表只统计了文字框，而删除线里有好几处直接改动了伦理内容，所以本文一并分析。

> 标「推断」的是我的分析，不是教授原话。

---

## 0. 先修正中英对照表的一处错位

对照 PDF 后发现，中英对照表**第 32–36 条的中文翻译整体错了一行**：

| # | 教授原话 | 对照表现在的中文（错） | 应为 |
|---|---|---|---|
| 32 | manually | 请看我上面的批注。 | 用 manually（手动），替换 "done by hand" |
| 33 | See my notes above. | 用第一人称 I will pause | 请看我上面的批注。锚定的原文是 "can withdraw their data within 2 weeks"，指的是第 5 页"可以随时退出"那条 |
| 34 | I will pause | 这说得太笼统…… | 改成第一人称 I will pause |
| 35 | This seems too general. Who are you talking to here. | 用 I will not | 太笼统，你在对谁说话？（这一段研究者备注用的是祈使句） |
| 36 | I will not | 用 manually | 用 I will not，替换缩写 "I won't" |

其余 50 条和 PDF 一致。

---

## 1. 55 条批注分类

| 类别 | 条数 | 条目 | 说明 |
|---|---|---|---|
| **A. 教授直接给出替换用词** | **17** | 1, 2, 4, 13, 15, 16, 19, 22, 23, 32, 34, 36, 37, 38, 48, 49, 51 | centre（小写）、interview、participant、pilot test、four（数字写成英文单词，共 3 次）、the additional participants、manually、I will pause、I will not，以及她写的半句话："to ascertain… from my participants"、"while others might"、"So they can review it before participating in the study"、"to increase the likelihood of having four participants completing my study within my stated data collection timeline" |
| **B. 追问"你是什么意思"** | **13** | 3, 5, 6, 8, 17, 18, 21, 24, 27, 29, 31, 50, 54 | 和 A2 一样，这是最大的一类：what resources、which could do what、which reinforces what、Did you explain this before? |
| **C. 伦理内容错误** | **10** | 25, 26, 33, 41, 42, 43, 44, 45, 46, 52 | 详见 §3。这一类和伦理申请最相关 |
| D. 写作衔接 | 7 | 7, 9, 11, 12, 35, 39, 40 | 句子没有层层推进、读起来像罗列、重复、缺少"because"后的理由、改为逐条列出 |
| E. 研究设计 | 2 | 20, 28 | 比较研究（详见 §3）、"为什么停下来" |
| F. 信息出处 | 1 | 10 | "I see this in most students work… where are you getting the information from?" |
| **G. 肯定（Good）** | **5** | 14, 30, 47, 53, 55 | 访谈记录表；Q 的追问；**REB 审批加园长书面许可的先后顺序**；**礼品卡金额由 REB 决定的处理方式**；参考文献 Head (2009)，研究报酬的伦理 |

**页面分布：** 第 12–19 页是信息信、同意书和伦理考量，正好就是伦理申请的内容。**这 8 页有 20 条批注和 13 处删除线**，A4 的大部分失分很可能在这里（推断）。

---

## 2. 29 处删除线（中英对照表没有收录）

| 页 | 被删原文 | 含义 |
|---|---|---|
| 2 | "…resources to recommendations." | 和批注 3 "what resources… focus on your research" 一起：资源要具体写出 |
| 2 | "Probe wording does [change between interviews]…" | 和批注 7 一起：追问不影响可靠性，要给出理由 |
| 4 | "It follows the 14-week research timeline of the course for the Winter 2027 term, which starts on January 11, 2027, as set out below." | 删掉了自己对时间线的引述（推断：她不认可这里写的时间安排） |
| 4 | "[parents are accepted] in case some become unavailable," / "I will still interview only 4." | 改用她的说法：recruit more than four participants in case some are unavailable |
| **5** | **整段两周撤回窗口："The withdrawal window for an interview closes before that interview is coded. Each interview will be coded only after its own two-week window has closed…"** | **批注 25：ethically participants can withdraw at any time** |
| 6 | "How old is your child, or [how old are your children]" | 背景题简化 |
| 13 | "If more than four eligible parents contact me, I will invite four and keep the others as backups" | 信息信里不要写候补机制 |
| **14** | **"As a Registered Early Childhood Educator, I must [report…]"** | 和第 15 页一起：**删除 RECE 报告义务** |
| 14 | "Either audio recording or detailed notes (without recording) can be chosen." | 批注 40：重复 |
| **14** | **"After two weeks, your information will be combined with other interviews and can no longer be removed."** | **批注 42：No. Please review the TCPS 2** |
| **15** | **"…report to a children's aid society if I learn that a child may need protection. This duty is a limit to confidentiality."** | **批注 44："Your research does not involve anything related to this. Why would you put this in?"** |
| **17** | **同意书："[I understand] that I can withdraw my data within 2 weeks of my interview,"** | 同意书里的两周限制也被删了 |
| **19** | **"…within 2 weeks [without any impact]…"** | **批注 52："no check this information."** |

**结论：** 两周撤回期被教授在 **5 个地方**否定，分别是第 5、9、14、17、19 页，涵盖程序、研究者备注、信息信、同意书和伦理考量。**这是 A4 最严重的问题，伦理申请里绝对不能再出现。**

---

## 3. 伦理内容逐项：教授的立场，以及伦理申请该怎么写

| # | 问题 | 教授原话 / 动作 | 伦理申请怎么写 |
|---|---|---|---|
| E1 | **撤回** | "ethically participants can withdraw at any time"；"No participants can withdraw at any time. I am not sure why you are saying this when the letter of information that I posted does not have this information."；"No. Please review the TCPS 2"；"no check this information" | 全部改为**随时退出、无须说明理由、不受任何影响**。具体措辞**照抄她发布的 Sample Information Letter**。0118、信息信、同意书、Form 01、访谈脚本都要同步改，一处也不能漏 |
| E2 | **RECE 报告义务 / CAS** | 删除线，加上 "Your research does not involve anything related to this. Why would you put this in?" | 删除这一段。11/30 审阅原本打算问她"是否写明 RECE 报告义务"，**这个问题她已经回答了**。如果她的模板里有通用的保密例外条款，就照模板写；不要自己另加 |
| E3 | **风险措辞** | "Please use wording from the document I gave you." | 风险段落照抄她的模板，不要自己改写 |
| E4 | **研究者电子签名** | "You will need your electronic signature." | 信息信落款加电子签名 |
| E5 | **摘要回看时限** | "This turn around of a week may be too quick." | 不要写"一周内"。改成更宽松的时限（推断：两周，或"after transcription"），并和时间线一致 |
| E6 | **时间线依据** | "You dont have this time. Where are you getting this information from?" | 只用她的 14 周时间线：第 1–2 周招募、第 3–4 周收集数据、第 5–7 周初步分析……不要自己推算编码时间 |
| E7 | **比较研究 / 配额** | "We discussed this. I did not know you will be doing comparative research." | **删掉"至少一位用过、一位没用过"的配额。** 用过和没用过的经历只作为访谈内容，不作为抽样分组。11/30 审阅 N2 的抽样理由，以及 0118 里所有配额的写法，都要跟着改 |
| E8 | **超额招募** | "Do you mean that you will recruit more than four participants in case some are unavailable?"；她还代写了理由："to increase the likelihood of having four participants completing my study within my stated data collection timeline." | 直接用她写的这两句；称呼改为 "the additional participants"，不用 "backup parent" |
| E9 | **48 小时的目的** | 她补了一句："So they can review it before participating in the study." | 写 48 小时考虑期的地方加上这个目的 |
| E10 | **"不是中心员工"** | "which reinforces what?" | 把后果写完整：例如 "…which reinforces that participation is voluntary and will not affect their child's care"（推断） |
| E11 | **礼品卡** | "Good"，但紧接着 "Did you explain this before?" | 保留由 REB 调整金额的写法；$25 第一次出现时就交代清楚，不要到后面才解释 |
| ✅ | **审批顺序** | "Good" | 先拿到 REB 批准和园长书面许可，再开始招募。这一段保留 |

---

## 4. 跨作业规律（A2 + A4 合计）

1. **说清楚。** A2 有 12/24 条、A4 有 13/55 条是"你是什么意思"类的追问。
2. **按她的文件写。** 她明确说了两次："use wording from the document I gave you"、"the letter of information that I posted does not have this information"。**偏离她的模板就会扣分。**
3. **她直接改的字词，要全篇统一替换。**
   - centre 一律小写（标黄的有 9 处）
   - 数字写成英文单词 four
   - participant，不用 parent 作为研究称谓
   - pilot test、manually、I will（第一人称，不用缩写）
4. **段落要有论证链，不要罗列。**（批注 9、12、40）
5. **研究设计以她认可的为准。** A4 出现了她没有认可过的比较设计，结果被点名。

---

## 5. 对伦理申请（0118）和两张表单的直接影响

⚠️ **11/30 审阅把"两周撤回"列在「🟢 不改」里，这个判断现在被教授的反馈推翻了。** 那份审阅写于拿到 A4 批注之前。

| 优先级 | 0118 和表单要做的改动 | 依据 |
|---|---|---|
| 🔴 | 所有"两周撤回 / 两周后无法删除"改为随时可退出，措辞照她的模板 | E1 |
| 🔴 | 删除 RECE 报告义务和 CAS 段落（除非她的模板里有） | E2 |
| 🔴 | 风险段落照抄她的模板 | E3 |
| 🔴 | 删除用过 / 没用过的配额，改写抽样理由 | E7 |
| 🟠 | 超额招募改用她代写的那两句 | E8 |
| 🟠 | 摘要回看时限放宽；时间线严格使用 14 周版本 | E5, E6 |
| 🟠 | 加电子签名；48 小时写明目的 | E4, E9 |
| 🟡 | 全文替换：centre / four / participant / pilot test / manually / I will | §4.3 |
| 🟡 | 资格条件逐条列出（批注 39） | D 类 |

**还需要核对：** 我手上没有 0118 最新稿、两张 Google 表单，也没有她发布的 Sample Information Letter 原件。拿到之后，我会逐处标出上面每一项在 0118 和表单里的位置。

**另一个风险（推断）：** A4 的 AI Disclosure 写的是 Claude 用于 "suggest and refine interview questions and probes"。A1 的 AI 政策禁止 AI 撰写任何部分。伦理作业的 AI Disclosure 建议只写课程允许的用途，并先核对这份作业自己的 AI 条款。
