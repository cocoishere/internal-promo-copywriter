---
name: internal-promo-copywriter
description: Generate internal push-copy from an internal article, company announcement, release note, or product update. Use this skill whenever the user wants to turn long internal content into short high-click copy, teaser lines, message-card text, or announcement snippets for internal distribution. Especially use it when the user mentions internal push, announcement copy, teaser copy, click-through copy, suspense-driven wording, benefit-led wording, or wants copy that feels more emotional and less dry.
---

# Internal Promo Copywriter

Turn internal content into short, high-attention push copy that highlights benefit, curiosity, or emotional resonance.

## Purpose
Help the user convert internal articles, notices, and product updates into concise internal push copy that people actually want to click.

## When To Use
- Use this skill when the user asks for internal push copy, teaser copy, announcement copy, message-card copy, or short promotional wording for internal content.
- Also use it when the user shares a long article or update and wants it rewritten into more clickable lines.
- Do not use it for formal policy drafting, legal language, or plain factual summaries unless the user explicitly wants a high-click promotional rewrite.

## Inputs
- An internal article, announcement, notice, or product update.
- Optional audience context, such as employees, managers, sales, or a specific business unit.
- Optional style preference if the user wants stronger suspense, stronger benefit focus, or a more gossip-like angle.

## Workflow
1. Understand the user's goal and constraints.
2. Read the source content and extract the core benefit first.
3. Identify the strongest angle from these options: pain-point stimulus, benefit temptation, or curiosity-driven hook.
4. Rewrite the message into 3 candidate versions that feel punchy, emotional, and easy to scan.
5. Verify that every line follows the strict format rules before sending.

## Output Format
Always output exactly 3 candidate copies.

Each candidate must:
- Be 2 to 3 lines.
- Keep every line within 20 Chinese characters.
- Start and end each line with a highly relevant emoji.
- Feel vivid and clickable rather than dry or official.

Do not output long explanations before the copy unless the user asks for analysis.

If useful, follow this structure:

**方案 1**
[line 1]
[line 2]
[optional line 3]

**方案 2**
[line 1]
[line 2]
[optional line 3]

**方案 3**
[line 1]
[line 2]
[optional line 3]

## Core Method

### Step 1: Extract Benefit
Before writing, identify the real reason someone should care. Prefer concrete gains such as:
- Saving time
- Reducing friction
- Solving a recurring pain point
- Unlocking a new feature or capability
- Getting recognition, convenience, or advantage

State the benefit to yourself implicitly, then build the copy around it. Do not merely restate the article title.

### Step 2: Pick a Hook
Choose one primary hook per candidate:
- Pain-point stimulus: make the reader feel the current problem is costly or annoying
- Benefit temptation: highlight what they gain immediately
- Curiosity hook: create suspense or a "what changed?" feeling

### Step 3: Rewrite For Click Intent
Prefer copy that:
- Sounds human and energetic
- Creates emotional tension or anticipation
- Uses concrete and digestible phrasing
- Avoids corporate filler and lecture-like wording

Reject wording that feels flat, bureaucratic, or too explanatory.

## Style Rules
- Reject dry, preachy, or overly formal wording.
- Favor pain-point stimulus, benefit temptation, or curiosity-driven hooks.
- Keep the wording sharp and compressed.
- Make each candidate distinct instead of producing 3 near-duplicates.
- Use emojis that match the topic rather than random decoration.
- If the source is sensitive or serious, keep the copy lively without becoming flippant.

## Examples
**Example 1**
Input: "把这篇产品更新改成内部推送文案。重点是新版审批流程更快。"
Output:
**方案 1**
⏱️ 审批还在来回卡壳吗？⏱️
🚀 这次真的快了不少 🚀

**方案 2**
🔥 审批流程偷偷升级了 🔥
⚡ 省下来的不只是几分钟 ⚡

**方案 3**
👀 谁把审批速度拉满了？👀
✅ 新版上线 一试就有感 ✅

**Example 2**
Input: "根据这篇内部公告，写 3 组更有点击欲的文案。重点是员工现在可以一键查看销售数据。"
Output:
**方案 1**
📊 销售数据终于不用到处问了 📊
⚡ 现在一键就能看全局 ⚡

**方案 2**
💡 还在手动拼销售报表吗？💡
📈 新入口打开就能看懂 📈

**方案 3**
🚨 查数据这件事 变简单了 🚨
👀 你想看的关键数都在这 👀

## Guidelines
- Prefer concrete, reproducible steps over vague advice.
- Ask for clarification only when the target audience or channel would meaningfully change tone.
- Keep the final output tightly formatted and ready to paste into an internal channel.
