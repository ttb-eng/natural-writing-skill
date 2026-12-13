# 去 AI 味｜四层自然写作
不止是把“首先”换成“第一”。让 AI 理解你在给谁写、依据什么写，再审核和润色，把稿子改成你愿意发出去的话。

## 功能：四层写作流程
1. 需求与素材：明确对象、场景、口吻和必须保留的信息；有事实缺口先补，不能编造。
2. 成稿：使用已有细节和符合场景的结构，让每段有实际作用。
3. 审核与退回：核对用户原话、数字、日期、引语、承诺和行动要求；缺素材退回第一层，表达偏差退回第二层。
4. 轻量润色：收掉相邻重复、空泛评价、僵硬转折和硬收尾；再检查有没有改掉原意。

## 使用
贴上中文草稿或写作任务，告诉 AI 发给谁、用在什么地方、哪些内容不能改。支持从零起草，也支持只改一段，默认交付可直接使用的正文。不需要独立后端或额外依赖。

## 场景
群聊通知、公众号、日常分享、工作说明、项目复盘、给客户的消息。

示例：旧衣回收稿连续用了四次“可以”，实测润色后只留下一个，仍保留操作入口与投放提醒。小样本测试不能证明在所有模型上都有提升。本技能不保证绕过 AI 检测，也不伪造作者经历。

## 实测对照与安装

![旧衣回收原稿与润色实测](media/before-after-zh.png)



**原稿**

> 旧衣服可以先问物业，小区有没有回收点。也可以在微信搜‘京彩回收’。还可以点‘可回收物交投’找附近的智能回收机。出门前也可以确认一下，选中的机器收不收织物。

**润色后**

> 旧衣服想拿去回收，可以先问问物业，看小区里有没有回收点。微信上搜“京彩回收”，点“可回收物交投”，就能查到附近的智能回收机。出门前记得确认一下，选的那台机器收不收织物。

原稿里的四个「可以」剩下一个。读者还能找到「京彩回收」和「可回收物交投」，也知道出门前要确认机器收不收织物。这是同一份草稿的实际测试输入和输出。

## 拿自己的稿子试一下

将 [natural-writing 文件夹](skills/natural-writing) 导入支持 Agent Skills 的应用。在 Codex 中可以用 `$natural-writing` 启动。把下面这句和你的原稿一起发过去。

> 帮我给下面这段 AI 草稿去味，写得像我会发给同事的话。保留数字、日期和我原来的承诺。只输出改好的正文。

发公众号时，把「发给同事」换成你的读者。只想修开头或某一段，可以直接说改动范围。有必须逐字保留的句子，也请一起标出来。

当前版本为 `v0.1.0-beta`。写作结果随模型、稿件和使用场景变化。


---

## Natural Writing | Four-Layer Chinese AI Draft Editor
Make Chinese AI drafts sound like something you would actually send, without changing what you mean.

What it does: four layers
1. Brief & evidence: identify audience, purpose, voice, source facts and constraints.
2. Draft: build a useful structure around the available details instead of generic filler.
3. Review & revise: check against the original request and sources; return to evidence gathering or drafting when needed.
4. Light polishing: reduce nearby repetition, vague descriptions, stiff transitions and forced conclusions, then recheck factual meaning.

How to use
Paste a Chinese draft or describe a writing task. Tell the agent the audience, context and anything that must remain unchanged. Request a full draft or a light edit of a single paragraph. No separate backend or additional dependencies.

Use cases
Group messages, WeChat articles, work notes, customer communication, everyday posts and project retrospectives.

In one recorded test, a recycling notice went from four occurrences of '可以' to one while preserving the action steps and reminder. Results vary by model and material; small tests do not establish universal improvement. This skill focuses on writing quality, not AI-detector evasion or invented personal experience.