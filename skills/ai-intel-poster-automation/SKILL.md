---
name: ai-intel-poster-automation
description: Create, preview, schedule, and push the user's “AI 情报局” daily AI-news poster workflow. Use when the user asks for AI 情报局海报, AI 情报局海报模板, daily AI news posters, two-version DingTalk poster pushes, Monday/Wednesday/Friday scheduled AI poster automation, weak-marketing vs normal AI资讯版 posters, or asks Codex to keep the fixed poster skeleton while updating news/icons/robot decorations. Always coordinate with the imagegen skill for raster poster generation.
---

# AI 情报局海报自动化

## Core Rule

Use this skill to produce and operate the user's fixed **AI 情报局海报模板** workflow.

Always use the `imagegen` skill and the built-in `image_gen` path for final poster images. Do not replace the poster with HTML, SVG, canvas, or deterministic code-rendered art unless the user explicitly asks for a non-image prototype.

For current news, browse and verify sources before selecting items. Prefer official announcements, product blogs, company newsroom posts, and reputable reporting.

## Load References

- For visual layout and exact template rules, read `references/poster-template.md`.
- For scheduled automation and DingTalk push setup, read `references/automation-tutorial.md`.
- For user-facing example prompts and usage patterns, read `references/usage-guide.md`.

## Workflow

1. Determine the mode:
   - **First-run onboarding mode**: if the user has not already approved a content/style sample, generate the first two posters for review before creating an auto-push schedule.
   - **Preview mode**: user wants to see posters first. Generate two posters, show them, and do not push until the user confirms.
   - **Push mode**: user explicitly asks to push. Upload the final two images to HTTPS URLs and send them to the DingTalk webhook.
   - **Automation mode**: user asks for recurring posting. Use `automation_update` to create or update a cron automation.
2. Collect current AI news:
   - Use today's date and the user's timezone.
   - Prioritize AI video tools, practical agents, office/productivity tools, coding agents, and domestic AI tools.
   - Select 1 lead story plus 4-6 secondary stories.
   - Avoid stale repeat stories unless there is a meaningful new update.
3. Build two poster prompts:
   - Weak-marketing version: includes the course banner.
   - Normal information version: no marketing, only a trend strip.
4. Generate both posters with `imagegen` / built-in `image_gen`.
5. Validate:
   - The skeleton remains fixed.
   - The date is correct.
   - Text is concise and not overloaded.
   - The footer says `AI短视频课程教研组`.
   - The normal version contains no course marketing copy.
6. If this is the first setup:
   - Ask the user to approve the poster content/style first.
   - Ask the user to choose the schedule after approval if they have not provided one.
   - Offer the default schedule: Monday/Wednesday/Friday at 10:00.
   - Create or update the automation only after the user approves the sample and confirms the schedule.
7. If pushing:
   - Upload both images to HTTPS-accessible URLs.
   - Send one DingTalk markdown message with both images embedded.
   - Confirm the robot response, especially `errcode: 0`.

## Automation Defaults

Default recurring schedule:

```text
RRULE:FREQ=WEEKLY;BYDAY=MO,WE,FR;BYHOUR=10;BYMINUTE=0;BYSECOND=0
```

Default automation behavior:

- Run every Monday, Wednesday, and Friday at 10:00 in the user's local timezone.
- Generate two posters: weak-marketing and normal information.
- Push directly to the configured DingTalk group unless the user asks for approval-first mode.
- Use the workspace related to the AI 情报局 project if available.

Do not create a first-time auto-push schedule until the user has approved at least one sample content/style output and confirmed the schedule. If the schedule is missing, ask for it instead of guessing silently.

When updating an existing automation, prefer modifying the matching AI 情报局 / AI news poster automation instead of creating a duplicate.

## DingTalk Notes

DingTalk custom robot webhook messages cannot read local image files directly. For image posters, first upload the generated PNGs to HTTPS-accessible image URLs, then embed them in a markdown message:

```markdown
### AI情报局｜YYYY.MM.DD

**弱营销版**

![](https://example.com/poster-marketing.png)

**正常资讯版**

![](https://example.com/poster-normal.png)

AI短视频课程教研组
```

If the webhook returns an error, report the exact response and likely cause: keyword mismatch, signature/security setting, expired image URL, inaccessible host, rate limit, or invalid markdown.
