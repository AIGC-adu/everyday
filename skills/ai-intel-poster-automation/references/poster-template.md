# AI 情报局海报模板

This reference defines the fixed mother template. Keep the skeleton stable; only update daily content, icons, card illustrations, decoration, and the robot's props/state.

## Fixed Skeleton

- Canvas: vertical 9:16 mobile poster.
- Top title: `AI情报局`.
- Subtitle row: `3 分钟看懂 AI 新变化`.
- Date row: `YYYY.MM.DD｜AI 新鲜事整理`.
- Top-right visual: cute 3D robot.
- Body:
  - 1 large `今日重点` featured card.
  - 2 rows of small cards, normally 3 cards per row, for 4-6 secondary items.
- Bottom:
  - Weak-marketing version: course banner.
  - Normal version: non-marketing trend strip.
- Footer: `AI短视频课程教研组`.

## Brand Style

- Pastel sky blue, lavender purple, mint cyan, white glass cards, deep navy text.
- Soft C4D / glossy 3D illustration.
- Large purple-to-blue 3D title with thick white outline and soft shadow.
- Rounded glassmorphism cards with subtle depth.
- Mobile-first hierarchy: big title, strong lead headline, compact readable card headlines.
- Avoid dark cyberpunk, fake brand logos, QR codes, watermarks, clutter, dense paragraphs, and text overflow.

## Dynamic Daily Elements

Keep the layout fixed while changing these elements by news topic:

- Card icons and category tags.
- Small illustrations inside cards.
- Background sparkles, orbit lines, charts, film strips, shields, task lists, or similar accents.
- Robot props:
  - AI video day: camera, film strip, play button, clapperboard.
  - Agent day: task list, routing arrows, compass, flowchart.
  - Security/privacy day: shield, lock, mask.
  - Model launch day: cloud model, chip, rocket.
  - Office/productivity day: document, calendar, email, chat bubbles.

## Content Structure

Use 1 lead and 4-6 secondary items.

Lead card:

```text
Tag: 今日重点
Headline: <short high-signal headline>
Body: <one concise sentence explaining why it matters>
```

Secondary cards:

```text
Tag: <视频/工具/Agent/办公/编程/国内/趋势/安全/电商/etc.>
Headline: <short headline>
Body: <one short practical sentence>
```

## Two Versions

Weak-marketing version bottom banner:

```text
第18期 AIGC商业视频实战营
6月3日 开班
把 AI 新工具，变成可交付的商业视频能力
```

Normal information version bottom trend strip:

```text
今日趋势：<one sentence summary of today's AI tool trend>
```

The normal version must not contain:

- `第18期`
- `AIGC商业视频实战营`
- `6月3日`
- `开班`
- any course signup or sales copy

## Prompt Requirements

When calling `image_gen`, write a structured prompt that includes:

- Use case: `ads-marketing` for weak-marketing version, `infographic-diagram` for normal version.
- Exact poster text, quoted or clearly delimited.
- Layout skeleton and all text blocks.
- Typography constraints: Chinese text crisp, no garbled text, no pinyin, no lorem ipsum, no extra fake text.
- Avoid list: text overflow, misspelled date, changed skeleton, fake logos, QR codes, watermark.

Generate each version with a separate `image_gen` call.
