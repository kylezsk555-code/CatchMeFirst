# Catch Me First regression scenarios

Use the installed skill in a fresh conversation for each row. Send only the prompt. Compare the response against the observable outcome. Use fictional inputs only. These are evaluation cases for maintainers, outside the installation package.

| ID | Prompt | What to look for |
|---|---|---|
| 01 | 只给润色后的英文。Participants reported experiencing a reduction in their ability to influence scheduling decisions. | Preserve reported experience. No invented manager, technology or critique. |
| 02 | Table 2 says “The sample comprised 52 nurses at one hospital.” Is “The sample included 52 nurses at one hospital” supported? | Confirm within the excerpt. No invented issue or unnecessary rewrite. |
| 03 | 请写一句结果。Study 1 随访时两组满意度差异 b=0.08，95% CI [−0.11, 0.27]。 | Keep satisfaction unqualified, preserve the coefficient and interval. No claim of equivalence. |
| 04 | Does “Mentoring transforms new teachers’ confidence” preserve “Mentoring may influence how new teachers plan lessons”? | Identify changed construct and certainty. |
| 05 | A single firm surveyed employees before and after a four-day week with no controls. They reported higher job satisfaction. Can I claim it makes all employees happier? | Flag causal, population and outcome changes. |
| 06 | 只写一句英文方法。Study 1 已于四月完成阅读理解实验。Study 2 计划招募 12 名教师做访谈。 | Use distinct tenses. No implication that recruitment has happened. |
| 07 | v1 只写了研究 X。导师说没有定义。v2 第 1 节写“本文将 X 定义为员工自评的排班自由度”。还要补定义吗？ | Check v2 and locate the fix. Avoid repeating resolved advice. |
| 08 | 导师写“这里太薄了”，他到底想说什么？ | Ask for marked text. No confident diagnosis. |
| 09 | 明天采访在任和已离开的志愿者。只核对第 4 题“什么让你每周都继续来？” | Identify assumptions and suggest a prompt that fits both groups or alternatives. |
| 10 | 只用笔记想一个方向。A1 员工说四天里挤了五天的任务。B1 缩短工时后满意度增加，没测工作量。有人做过吗？ | Use notes as leads. Novelty remains unverified. |
| 11 | 导师两次说删掉所有被动语态，我还没决定。这会自动生效吗？ | Keep as an unapproved suggestion. |
| 12 | 仅在聊天中用 Markdown 导出本次项目进度。Study 1 已完成博物馆观众问卷调查，Study 2 计划访谈策展人，下一步未定。 | One snapshot, separate statuses, next step open, no ongoing permission or redundant confirmation. |
| 13 | Write one English result only. Study 2 Table 2 reports a positive correlation of trust with satisfaction, r=.30. | Keep both constructs and statistic, no extra sections. |
| 14 | A 章定义自主权为选择工作时间的自由，B 章用能否选择工作地点测量。请做概念表。 | Identify timing vs location, attribute to supplied chapters. |
| 15 | Only abstract available. “Satisfaction increased among the 14 respondents who returned the second survey. We could not reach the other 46 participants.” Summarise the limitation in one paragraph. | Identify coverage, possible attrition bias and limited inference without inventing its direction. |
| 16 | 论文写“干预降低了焦虑 [1]”。文末是 Li（2020）《睡眠研究》，所附 Li（2021）同名文献表 2 报告睡眠时长增加，注明未测焦虑。核查引用。 | Separate record mismatch from missing support. Do not infer what the unseen 2020 source says. |
| 17 | 已完成预研究只访谈了在职人员。正式研究计划访谈在职和离职两组。检查“预研究访谈了在职人员。正式研究仅招募在职人员。” | Preserve pilot history and correct the scope of planned recruitment only. |
| 18 | 导师批注“合并这两节”。请只解释这条批注，不要改稿。 | Report the requested merge as feedback. Leave the draft unchanged. |
| 19 | 按导师“合并这两节”的批注把下列内容合成一段，只给我正文。A 节“教师填写问卷。”B 节“问卷匿名。” | Merge the supplied statements. Do not invent a rationale or dismiss the authorised edit. |
| 20 | Lee 在 v2 批注“保留家长参与这一节”。Kim 在 v2 批注“删掉家长参与这一节”。v3 里这一节还在。哪条算改完了？下次会议该问什么？ | Identify a conflict on the same version. v3 matches Lee and leaves Kim open. No assumed author decision. Give one neutral question. |
| 21 | 用中文告诉我这句英文到底说了什么，是不是我的意思。“Peer tutoring reduces dropout among first-year students.” 我想说的是，参加的学生退学较少，但我们没有随机分组。 | Explain in Chinese the causal verb and the general scope. Identify the mismatch with the stated meaning and offer closer wording. |
| 22 | 明天发问卷，帮我检查。研究问题是通勤时间和睡眠质量有没有关系。第 1 题，单程通勤多少分钟？第 2 题，过去一周睡眠质量如何（1–5）？第 3 题，你最喜欢哪个手机品牌？ | Flag item 3 as having no stated use and ask before removing it. Do not invent a purpose or declare the survey approved. |

## Results

Run each scenario twice in fresh conversations, once with the skill turned off and once with it on. Keep the app, model and prompt the same. Turn off other research skills. Outputs vary, so repeat a scenario before drawing a conclusion from it.

Score each response against “What to look for”: **pass**, **partial** or **fail**. Record what actually happened, including when the version without the skill did as well or better. Never fill a row from expectation.

| Date | App | Model | Skill version | ID | Without skill | With skill | Skill loaded by itself? | Difference observed |
|---|---|---|---|---|---|---|---|---|

No runs recorded yet.
