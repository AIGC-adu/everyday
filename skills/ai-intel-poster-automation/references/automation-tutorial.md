# AI 情报局定时推送教程

Use this reference when creating, updating, or explaining the recurring DingTalk push workflow.

## Desired Automation

- Name: `AI情报局海报钉钉推送`.
- Kind: cron automation.
- Schedule: every Monday, Wednesday, and Friday at 10:00.
- DingTalk webhook: do not hardcode a specific user's webhook into this skill. Use the webhook provided by the current user, an existing matching automation, or a local environment/config variable supplied by the user.
- Output each run:
  - 1 weak-marketing poster.
  - 1 normal information poster.
  - 1 DingTalk markdown message embedding both images.

RRULE:

```text
RRULE:FREQ=WEEKLY;BYDAY=MO,WE,FR;BYHOUR=10;BYMINUTE=0;BYSECOND=0
```

This is the default schedule suggestion, not a mandatory first-run assumption. For first-time setup, ask the user to confirm the schedule before creating the automation.

## First-Time Setup Flow

Use this flow when the user wants to build the automation for the first time or has not approved a sample poster yet:

1. Generate today's two posters first:
   - weak-marketing version
   - normal information version
2. Show the posters to the user for review.
3. Ask the user to confirm:
   - whether the content and visual style are approved
   - which schedule to use
   - which DingTalk webhook to use
4. Only after approval and schedule confirmation, create or update the recurring automation.

Suggested question when the schedule is missing:

```text
这套内容和版式确认后，我再创建定时任务。你希望什么时候自动推送？默认建议是每周一、三、五上午 10 点，也可以改成每天、工作日、或指定星期/时间。
```

Do not silently create an auto-push task during first setup if the user has not approved the initial content/style sample.

## Automation Prompt Checklist

The automation prompt should tell the future agent to:

1. Browse current AI news for the run date.
2. Verify facts from official or reliable sources.
3. Select 1 lead plus 4-6 secondary items, favoring AI video, practical tools, agents, office workflows, coding tools, and domestic AI products.
4. Use the fixed `AI 情报局海报模板`.
5. Generate two images with the `imagegen` skill / built-in `image_gen`.
6. Upload the images to HTTPS-accessible URLs.
7. Send a DingTalk markdown message through the current user's configured webhook.
8. Report or record any upload or webhook failure.

Never copy a webhook token from example conversations into the skill. Treat webhook URLs as per-user secrets/configuration.

## Creating Or Updating The Automation

Before creating a new automation, inspect existing automation TOML files under:

```text
$CODEX_HOME/automations/*/automation.toml
```

If a matching AI news poster automation exists, update it instead of creating a duplicate.

Use `automation_update` with:

```json
{
  "mode": "update or create",
  "kind": "cron",
  "name": "AI情报局海报钉钉推送",
  "status": "ACTIVE",
  "rrule": "RRULE:FREQ=WEEKLY;BYDAY=MO,WE,FR;BYHOUR=10;BYMINUTE=0;BYSECOND=0",
  "executionEnvironment": "local",
  "reasoningEffort": "medium"
}
```

Use the project workspace path as `cwds` when available.

Creation gate:

- First run: require sample approval + schedule confirmation.
- Existing approved automation: update directly when the user explicitly requests changes.
- One-off push after preview: send only the current posters; do not create or change the recurring automation unless asked.

Webhook handling:

- If the user gives a webhook in the current request, use it for that automation or one-off push.
- If updating an existing automation for the same user, preserve its webhook unless the user asks to change it.
- If no webhook is available, ask the user to provide their DingTalk robot webhook.
- Do not write another user's webhook into a reusable skill file.

## Preview-First Variant

If the user says "今天先不要推送", "先让我看下", "确认后再推", or similar:

- Generate the two posters.
- Show them in chat.
- Do not upload or send to DingTalk until the user explicitly confirms.

If the user later says "帮我推送", use the latest two generated posters unless they ask for regeneration.

After a successful preview push, ask whether they want to turn this into a recurring automation and what schedule to use if they have not already decided.

## DingTalk Push Procedure

1. Find the latest two generated poster PNGs under `$CODEX_HOME/generated_images/...`.
2. Upload them to a temporary or permanent HTTPS-accessible image host.
3. Send a DingTalk markdown payload:

```json
{
  "msgtype": "markdown",
  "markdown": {
    "title": "AI情报局 YYYY.MM.DD 两版海报",
    "text": "### AI情报局｜YYYY.MM.DD\n\n**弱营销版**\n\n![](MARKETING_IMAGE_URL)\n\n**正常资讯版**\n\n![](NORMAL_IMAGE_URL)\n\nAI短视频课程教研组"
  },
  "at": {
    "isAtAll": false
  }
}
```

4. Confirm success when DingTalk returns:

```json
{"errcode":0,"errmsg":"ok"}
```

## Common Failure Handling

- Local file path in markdown: invalid. DingTalk needs HTTPS images.
- Image host upload disabled: try another host or use a project-controlled CDN.
- Keyword security error: include `AI情报局` in the title and body, or ask the user to update robot keywords.
- Signature required: ask the user for the robot secret or configure signed requests.
- Expired temporary URL: use a longer-lived host for scheduled automation.
