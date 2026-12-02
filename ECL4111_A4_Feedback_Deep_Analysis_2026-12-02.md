# ECL4111 A4 Data Collection Instrument — Deep Analysis of Professor Hardware's Annotations (EN / 中文)
# ECL4111 A4 数据收集工具：教授批注深度分析（中英对照）

Date 日期: 2026-12-02 ｜ Prepared by 执行: Claude Code ｜ A4 score 得分: 23.1/30 (B+)
Purpose 用途: input for the final Ethics Application (15 marks) ／ 作为伦理申请（15 分）的输入

**Sources 输入材料**
- `Yang_J_ECL4111_Assignment4_2611221719_-3583164_2.pdf` — annotated submission, 22 pages ／ 教授批注版，22 页
- `ECL4111_A4_Pink_Feedback_EN_ZH.md` — EN/ZH table of the 55 pink comments ／ 55 条粉色批注中英对照

**Method 方法**
- EN: The PDF annotation layer was read with PyMuPDF; each comment box and the text it is anchored to were extracted. The PDF holds **111 annotation objects: 55 pink comments, 14 red strikethroughs, 42 yellow highlights.** The EN/ZH table covers only the comments. Several strikethroughs remove ethics content, so they are analysed here too.
- 中文：用 PyMuPDF 读取 PDF 批注图层，逐条抽出批注框和它锚定的原文。共 **111 个批注对象：55 条粉色批注、14 处红色删除线、42 处黄色高亮**。中英对照表只收录了批注；删除线里有好几处删掉的是伦理内容，所以这里一并分析。

> "Inferred / 推断" = my analysis, not the professor's words. ／ 标「推断」的是我的分析，不是教授原话。

---

## 0. Correction to the EN/ZH table ／ 先修正中英对照表的错位

EN: Checked against the PDF, the Chinese translations of **items 32–36 are shifted by one row**. The other 50 items match.
中文：对照 PDF 后发现，中英对照表**第 32–36 条的中文整体错了一行**，其余 50 条无误。

| # | Professor (EN) 教授原话 | Current ZH (wrong) 现有中文（错） | Correct meaning (EN) | 正确中文 |
|---|---|---|---|---|
| 32 | manually | 请看我上面的批注。 | Use "manually" instead of "done by hand" | 用 manually，替换 "done by hand" |
| 33 | See my notes above. | 用第一人称 I will pause | Anchored to "can withdraw their data within 2 weeks"; refers to her p. 5 note that participants can withdraw at any time | 锚定 "can withdraw their data within 2 weeks"，指第 5 页"可以随时退出"那条 |
| 34 | I will pause | 这说得太笼统…… | Rewrite in first person: "I will pause" | 改成第一人称 I will pause |
| 35 | This seems too general. Who are you talking to here. | 用 I will not | Too general; the researcher notes are written as commands with no clear subject | 太笼统，你在对谁说话？（研究者备注用了祈使句） |
| 36 | I will not | 用 manually | Use "I will not", not the contraction "I won't" | 用 I will not，替换缩写 "I won't" |

---

## 1. The 55 comments by category ／ 55 条批注分类

| Category 类别 | n | Items 条目 | Notes (EN) | 说明（中文） |
|---|---|---|---|---|
| **A. Professor supplies the wording ／ 教授直接给出替换用词** | **17** | 1, 2, 4, 13, 15, 16, 19, 22, 23, 32, 34, 36, 37, 38, 48, 49, 51 | centre (lower case), interview, participant, pilot test, "four" ×3, "the additional participants", manually, I will pause, I will not, plus her own phrases: "to ascertain… from my participants", "while others might", "So they can review it before participating in the study", "to increase the likelihood of having four participants completing my study within my stated data collection timeline" | centre 小写、interview、participant、pilot test、数字写成英文单词 four（3 次）、the additional participants、manually、I will pause、I will not，以及她代写的半句话（见左栏） |
| **B. "What do you mean?" ／ 追问"你是什么意思"** | **13** | 3, 5, 6, 8, 17, 18, 21, 24, 27, 29, 31, 50, 54 | The largest group, as in A2: what resources; which could do what; which reinforces what; Did you explain this before? | 和 A2 一样，这是最大的一类 |
| **C. Ethics content errors ／ 伦理内容错误** | **10** | 25, 26, 33, 41, 42, 43, 44, 45, 46, 52 | See §3 — most relevant to the ethics application | 详见 §3，和伦理申请最相关 |
| D. Writing flow ／ 写作衔接 | 7 | 7, 9, 11, 12, 35, 39, 40 | Sentences do not build on each other; reads like a list; repetition; missing reason after "because"; list the criteria | 句子没有层层推进、像罗列、重复、"because"后缺理由、条件改为逐条列出 |
| E. Research design ／ 研究设计 | 2 | 20, 28 | Comparative design (§3); "why did the process stop?" | 比较研究（§3）；追问"为什么停下来" |
| F. Source of information ／ 信息出处 | 1 | 10 | "I see this in most students work… where are you getting the information from?" | "我在大多数学生作业里都看到这种说法……信息从哪里来？" |
| **G. Praise ("Good") ／ 肯定** | **5** | 14, 30, 47, 53, 55 | Interview record form; a probe; **REB approval + director's written permission before recruitment**; **REB may adjust the gift card**; reference Head (2009) on paying participants | 访谈记录表；一条追问；**先拿 REB 批准和园长书面许可再招募**；**礼品卡金额由 REB 调整**；参考文献 Head (2009)，研究报酬的伦理 |

**Page distribution ／ 页面分布**
- EN: Pages 12–19 (Information Letter, Consent Form, Ethical Considerations) are exactly the ethics-application content. They carry **18 comments and 7 strikethroughs**; most of the lost marks probably sit here (inferred).
- 中文：第 12–19 页（信息信、同意书、伦理考量）正好就是伦理申请的内容，这 8 页有 **18 条批注和 7 处删除线**。A4 的大部分失分很可能在这里（推断）。

---

## 2. All 14 strikethroughs (not in the EN/ZH table) ／ 全部 14 处删除线（中英对照表未收录）

| # | p. | Deleted text 被删原文 | Meaning (EN) | 含义（中文） |
|---|---|---|---|---|
| S1 | 2 | "…resources to recommendations." | With comment 3: name the resources specifically | 配合批注 3：资源要具体写出 |
| S2 | 2 | "Probe wording does [change between interviews]…" | With comment 7: give the reason why probes do not affect reliability | 配合批注 7：说明追问为什么不影响可靠性 |
| S3 | 4 | "It follows the 14-week research timeline of the course for the Winter 2027 term, which starts on January 11, 2027, as set out below." | Self-described timeline removed (inferred: she does not accept the schedule as written) | 删掉对时间线的自述（推断：她不认可这里写的时间安排） |
| S4 | 4 | "[parents are accepted] in case some become unavailable," | Use her wording: "recruit more than four participants in case some are unavailable" | 改用她的说法 |
| S5 | 4 | "I will still interview only 4." | Same as above | 同上 |
| **S6** | **5** | **Two-week withdrawal window: "The withdrawal window for an interview closes before that interview is coded. Each interview will be coded only after its own two-week window has closed…"** | **Comment 25: "ethically participants can withdraw at any time"** | **批注 25：从伦理上说，参与者可以随时退出** |
| S7 | 6 | "How old is your child, or [how old are your children]" | Simplify the background question | 背景题简化 |
| S8 | 13 | "If more than four eligible parents contact me, I will invite four and keep the others as backups" | Do not describe the backup mechanism in the Information Letter | 信息信里不要写候补机制 |
| **S9** | **14** | **"As a Registered Early Childhood Educator, I must [report…]"** | **With S12: remove the RECE duty-to-report** | **配合 S12：删除 RECE 报告义务** |
| S10 | 14 | "Either audio recording or detailed notes (without recording) can be chosen." | Comment 40: repetition | 批注 40：重复 |
| **S11** | **14** | **"After two weeks, your information will be combined with other interviews and can no longer be removed."** | **Comment 42: "No. Please review the TCPS 2"** | **批注 42：不对，请复习 TCPS 2** |
| **S12** | **15** | **"…report to a children's aid society if I learn that a child may need protection. This duty is a limit to confidentiality."** | **Comment 44: "Your research does not involve anything related to this. Why would you put this in?"** | **批注 44：你的研究不涉及这类事项，为什么放进来？** |
| **S13** | **17** | **Consent form: "[I understand] that I can withdraw my data within 2 weeks of my interview,"** | **The two-week limit is also removed from the consent form** | **同意书里的两周限制也被删除** |
| **S14** | **19** | **"…within 2 weeks [without any impact]…"** | **Comment 52: "no check this information."** | **批注 52：不对，请核实这项信息** |

**Conclusion ／ 结论**
- EN: The two-week withdrawal limit is rejected in **five places**: pp. 5, 9, 14, 17 and 19, covering the procedure, researcher notes, Information Letter, Consent Form and Ethical Considerations. **This is A4's most serious problem and must not reappear in the ethics application.**
- 中文：两周撤回期被教授在 **5 个地方**否定（第 5、9、14、17、19 页），涵盖程序、研究者备注、信息信、同意书和伦理考量。**这是 A4 最严重的问题，伦理申请里绝对不能再出现。**

---

## 3. Ethics issues: the professor's position and what to write ／ 伦理内容逐项：教授立场与伦理申请写法

| # | Issue 问题 | Professor's words / action 教授原话或动作 | What to write (EN) | 怎么写（中文） |
|---|---|---|---|---|
| E1 | **Withdrawal ／ 撤回** | "ethically participants can withdraw at any time"; "No participants can withdraw at any time. I am not sure why you are saying this when the letter of information that I posted does not have this information."; "No. Please review the TCPS 2"; "no check this information" | Participants may withdraw **at any time, without giving a reason and without any consequence**. **Copy the wording of her posted Sample Information Letter.** Update 0118, the letter, the consent form, Form 01 and the interview script together | 改为**随时退出、无须说明理由、不受任何影响**，措辞**照抄她发布的 Sample Information Letter**。0118、信息信、同意书、Form 01、访谈脚本同步修改，一处也不能漏 |
| E2 | **RECE duty / CAS ／ RECE 报告义务** | Strikethrough + "Your research does not involve anything related to this. Why would you put this in?" | Delete it. The 11/30 review planned to ask her about this; **she has already answered**. Keep a confidentiality-limit clause only if her template has one; do not add your own | 删除。11/30 审阅原本打算问她这一点，**她已经回答了**。如果她的模板里有通用保密例外，就照模板写；不要自己另加 |
| E3 | **Risk wording ／ 风险措辞** | "Please use wording from the document I gave you." | Copy the risk paragraph from her template; do not paraphrase | 风险段落照抄她的模板，不要自己改写 |
| E4 | **E-signature ／ 电子签名** | "You will need your electronic signature." | Add your electronic signature under the Information Letter | 信息信落款加电子签名 |
| E5 | **Summary turnaround ／ 摘要回看时限** | "This turn around of a week may be too quick." | Do not promise "within one week". Allow more time (inferred: two weeks, or "after transcription"), consistent with the timeline | 不要写"一周内"。放宽时限（推断：两周，或"after transcription"），并与时间线一致 |
| E6 | **Timeline basis ／ 时间线依据** | "You dont have this time. Where are you getting this information from?" | Use only her 14-week timeline (Wks 1–2 recruit, 3–4 collect data, 5–7 preliminary analysis…); do not invent coding dates | 只用她的 14 周时间线（第 1–2 周招募、第 3–4 周收集数据、第 5–7 周初步分析……），不要自己推算编码时间 |
| E7 | **Comparative design / quota ／ 比较研究与配额** | "We discussed this. I did not know you will be doing comparative research." | **Remove the "at least one user and one non-user" quota.** Use and non-use are interview content, not sampling groups. Revise the 11/30 review's sampling rationale (N2) and every quota mention in 0118 | **删掉"至少一位用过、一位没用过"的配额。** 用过和没用过只作为访谈内容，不作为抽样分组。11/30 审阅 N2 的抽样理由和 0118 里所有配额写法都要改 |
| E8 | **Over-recruitment ／ 超额招募** | "Do you mean that you will recruit more than four participants in case some are unavailable?"; and her wording: "to increase the likelihood of having four participants completing my study within my stated data collection timeline." | Use her two sentences verbatim; say "the additional participants", not "backup parent" | 直接用她写的两句；称呼用 the additional participants，不用 backup parent |
| E9 | **Purpose of 48 hours ／ 48 小时的目的** | She added: "So they can review it before participating in the study." | Add this purpose wherever the 48-hour period appears | 写 48 小时考虑期的地方加上这个目的 |
| E10 | **"Not centre staff" ／ "不是中心员工"** | "which reinforces what?" | Finish the thought, e.g. "…which reinforces that participation is voluntary and will not affect their child's care" (inferred) | 把后果写完整，例如左栏这句（推断） |
| E11 | **Gift card ／ 礼品卡** | "Good", then "Did you explain this before?" | Keep the "REB may adjust the amount" sentence; explain the $25 at its first mention | 保留"金额由 REB 调整"；$25 第一次出现时就交代清楚 |
| ✅ | **Approval sequence ／ 审批顺序** | "Good" | REB approval + director's written permission before any recruitment — keep | 先拿 REB 批准和园长书面许可再招募，保留 |

---

## 4. Patterns across A2 and A4 ／ 跨作业规律（A2 + A4）

1. **Be explicit ／ 说清楚。** 12 of 24 comments in A2 and 13 of 55 in A4 ask "what do you mean". ／ A2 有 12/24 条、A4 有 13/55 条是追问。
2. **Follow her documents ／ 按她的文件写。** Twice she said: "use wording from the document I gave you" and "the letter of information that I posted does not have this information." **Departing from her templates costs marks.** ／ 她明确说了两次。**偏离她的模板就会扣分。**
3. **Apply her word changes everywhere ／ 她直接改的字词要全篇统一替换。**
   - centre always lower case (9 highlighted places) ／ centre 一律小写（标黄 9 处）
   - write "four" in words ／ 数字写成英文单词 four
   - participant, not parent, as the research term ／ 研究称谓用 participant，不用 parent
   - pilot test, manually, I will (first person, no contractions) ／ pilot test、manually、I will（第一人称，不用缩写）
4. **Build an argument, not a list ／ 段落要有论证链，不要罗列。** (Comments 9, 12, 40 ／ 批注 9、12、40)
5. **Only the design she has approved ／ 研究设计以她认可的为准。** A4 introduced a comparative design she had not approved and was called out. ／ A4 出现了她没认可过的比较设计，结果被点名。

---

## 5. Direct impact on the Ethics Application (0118) and the two forms ／ 对伦理申请（0118）和两张表单的直接影响

⚠️ EN: **The 11/30 review listed "two-week withdrawal" under "🟢 Do not change". The professor's A4 feedback overturns that.** The review was written before the A4 annotations were available.
⚠️ 中文：**11/30 审阅把"两周撤回"列在「🟢 不改」里，这个判断已被教授的 A4 反馈推翻。** 那份审阅写于拿到 A4 批注之前。

| Priority 优先级 | Change in 0118 and forms (EN) | 改动（中文） | Basis 依据 |
|---|---|---|---|
| 🔴 | Replace every "two-week withdrawal / cannot be removed after two weeks" with withdrawal at any time, using her template wording | 所有"两周撤回 / 两周后无法删除"改为随时可退出，措辞照她的模板 | E1 |
| 🔴 | Delete the RECE duty / CAS paragraph (unless her template includes it) | 删除 RECE 报告义务和 CAS 段落（除非模板里有） | E2 |
| 🔴 | Copy the risk paragraph from her template | 风险段落照抄她的模板 | E3 |
| 🔴 | Remove the user / non-user quota and rewrite the sampling rationale | 删除用过 / 没用过的配额，改写抽样理由 | E7 |
| 🟠 | Use her two sentences for over-recruitment | 超额招募改用她代写的两句 | E8 |
| 🟠 | Relax the summary turnaround; use only the 14-week timeline | 摘要回看时限放宽；时间线严格使用 14 周版本 | E5, E6 |
| 🟠 | Add e-signature; state the purpose of the 48 hours | 加电子签名；写明 48 小时的目的 | E4, E9 |
| 🟡 | Global replace: centre / four / participant / pilot test / manually / I will | 全文替换：centre / four / participant / pilot test / manually / I will | §4.3 |
| 🟡 | List the eligibility criteria as bullets (comment 39) | 资格条件逐条列出（批注 39） | D |

**Still to verify ／ 还需要核对**
- EN: I do not have the latest 0118, the two Google Forms, or her posted Sample Information Letter. Once I have them, I will mark where each item above appears.
- 中文：我手上没有 0118 最新稿、两张 Google 表单，也没有她发布的 Sample Information Letter 原件。拿到后，我会逐处标出上面每一项在 0118 和表单里的位置。

**One more risk (inferred) ／ 另一个风险（推断）**
- EN: A4's AI Disclosure says Claude was used to "suggest and refine interview questions and probes". A1's AI policy forbids AI from writing any part. For the ethics application, list only uses the course allows, and check this assignment's own AI policy first.
- 中文：A4 的 AI Disclosure 写了 Claude 用于 "suggest and refine interview questions and probes"，而 A1 的 AI 政策禁止 AI 撰写任何部分。伦理作业的 AI Disclosure 建议只写课程允许的用途，并先核对这份作业自己的 AI 条款。
