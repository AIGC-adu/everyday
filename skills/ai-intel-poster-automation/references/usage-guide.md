# AI 情报局 Skill 用法教程

This guide is for users and agents who want to invoke `$ai-intel-poster-automation`.

## What This Skill Does

Use this Skill to run the full **AI 情报局** workflow:

- Collect current AI news.
- Select 1 lead story plus 4-6 secondary stories.
- Generate two 9:16 posters with the fixed AI 情报局 template:
  - weak-marketing version
  - normal information version
- Optionally push the two posters to a DingTalk group.
- Optionally create or update a Monday/Wednesday/Friday 10:00 recurring automation.

## Basic Preview Usage

Use this when you want to review the posters before sending:

```text
使用 $ai-intel-poster-automation，帮我出今天的 AI 情报局两张海报，先不要推送，等我确认。
```

Expected behavior:

- The agent searches current AI news.
- The agent generates two posters with `imagegen`.
- The agent does not send them to DingTalk.

## Push After Approval

Use this after reviewing the posters:

```text
使用 $ai-intel-poster-automation，把刚刚生成的两张 AI 情报局海报推送到钉钉群。
Webhook 是：<你的钉钉机器人 webhook>
```

Expected behavior:

- The agent uses the latest two poster images.
- The agent uploads them to HTTPS image URLs.
- The agent sends a DingTalk markdown message.
- The agent reports the DingTalk response.

## One-Off Generate And Push

Use this when no manual review is needed:

```text
使用 $ai-intel-poster-automation，今天直接生成并推送 AI 情报局两张海报。
Webhook 是：<你的钉钉机器人 webhook>
```

Expected behavior:

- The agent collects news, generates two posters, uploads them, and pushes them in one workflow.

## Create Or Update Scheduled Push

Use this after the user has already reviewed and approved at least one sample. If no sample has been approved yet, the agent should generate a preview first and ask for schedule confirmation before creating the task.

```text
使用 $ai-intel-poster-automation，刚刚这版内容和版式我确认了。帮我创建定时任务：每周一、三、五上午 10 点，自动生成并推送 AI 情报局两张海报。
Webhook 是：<你的钉钉机器人 webhook>
```

Expected behavior:

- The agent checks existing automations first.
- If a matching AI 情报局 automation exists, the agent updates it.
- If none exists, the agent creates one.
- The default schedule is Monday/Wednesday/Friday at 10:00.

## First-Time Setup

Use this when a new user wants the automation but has not approved a sample yet:

```text
使用 $ai-intel-poster-automation，帮我搭建 AI 情报局自动海报。先出今天的两张海报让我审核，通过后你再问我定时时间并创建自动推送任务。
Webhook 是：<你的钉钉机器人 webhook>
```

Expected behavior:

- The agent generates today's two posters first.
- The agent waits for approval.
- After approval, the agent asks for the schedule if not provided.
- The agent creates the automation only after schedule confirmation.

If the user does not provide a schedule, ask:

```text
你希望什么时候自动推送？默认建议每周一、三、五上午 10 点，也可以改成每天、工作日、或指定星期/时间。
```

## Approval-First Scheduled Mode

Use this if the user wants automation to generate drafts but not auto-push:

```text
使用 $ai-intel-poster-automation，帮我创建一个审批版定时任务：每周一、三、五上午 10 点先生成 AI 情报局两张海报，发给我预览，等我确认后再推送。
Webhook 是：<你的钉钉机器人 webhook>
```

Expected behavior:

- The automation should generate preview posters.
- It should not push until the user confirms in the thread.

## Custom Schedule Examples

```text
使用 $ai-intel-poster-automation，版式确认了。帮我设置成每个工作日上午 9 点自动推送。
Webhook 是：<你的钉钉机器人 webhook>
```

```text
使用 $ai-intel-poster-automation，版式确认了。帮我设置成每周二、四下午 6 点自动推送。
Webhook 是：<你的钉钉机器人 webhook>
```

## Change The Webhook

Use this when the DingTalk group changes:

```text
使用 $ai-intel-poster-automation，把 AI 情报局定时任务的 webhook 改成这个：
<新的钉钉机器人 webhook>
```

Expected behavior:

- The agent updates only the matching AI 情报局 automation.
- It preserves the schedule and poster rules unless the user asks to change them.

## Regenerate With Same News

Use this when the content is fine but the design needs another attempt:

```text
使用 $ai-intel-poster-automation，内容不变，重新生成两张 AI 情报局海报。骨架不要变，小机器人和图标可以更贴合今天的资讯。
```

Expected behavior:

- The agent keeps the selected news content.
- The agent calls `imagegen` again.
- The poster skeleton remains fixed.

## Important User Inputs

Provide these when relevant:

- DingTalk webhook for the current group.
- Whether to push immediately or preview first.
- Course date and banner copy if weak-marketing copy changes.
- Preferred topic focus, such as AI video, Agent tools, domestic tools, coding, office productivity, or model releases.

## Safety Notes

- Do not put private webhook tokens into the reusable Skill files.
- Do not send to DingTalk in preview mode.
- Do not reuse another user's webhook.
- Do not switch away from `imagegen` for final poster generation.
