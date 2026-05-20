# AI 资讯日推

一个用于 Codex 的 **AI 情报局日更海报 Skill**。

它可以帮助你完成：

- 抓取当天真实 AI 资讯。
- 生成两张固定版式的 9:16 海报。
- 首次先让用户审核内容和版式。
- 用户确认后，再创建定时任务。
- 按用户自己的钉钉机器人 webhook 推送到群。

> 重要：本仓库不包含任何私人 webhook。每个使用者都要使用自己的钉钉机器人 webhook。

## 仓库结构

```text
.
├── README.md
├── examples/
│   ├── README.md
│   └── images/
│       ├── ai-intel-2026-05-18-normal.png
│       ├── ai-intel-2026-05-18-weak-marketing.png
│       ├── ai-intel-2026-05-20-normal.png
│       └── ai-intel-2026-05-20-weak-marketing.png
└── skills/
    └── ai-intel-poster-automation/
        ├── SKILL.md
        ├── agents/openai.yaml
        └── references/
            ├── automation-tutorial.md
            ├── poster-template.md
            └── usage-guide.md
```

## 安装

把 Skill 复制到本机 Codex skills 目录：

```bash
mkdir -p ~/.codex/skills
cp -R skills/ai-intel-poster-automation ~/.codex/skills/
```

重启或刷新 Codex 后，就可以用：

```text
$ai-intel-poster-automation
```

## 推荐使用机制

第一次使用时，不要直接定时推送。建议按这个流程：

1. 先生成今天的两张海报。
2. 让用户审核内容、版式、字体和信息密度。
3. 用户确认后，询问定时时间。
4. 用户给出 webhook 和定时时间后，再创建自动化任务。

示例：

```text
使用 $ai-intel-poster-automation，帮我搭建 AI 情报局自动海报。先出今天的两张海报让我审核，通过后你再问我定时时间并创建自动推送任务。
Webhook 是：<你的钉钉机器人 webhook>
```

如果用户没有给定时间，默认建议提问：

```text
你希望什么时候自动推送？默认建议每周一、三、五上午 10 点，也可以改成每天、工作日、或指定星期/时间。
```

## 常用指令

先出图，不推送：

```text
使用 $ai-intel-poster-automation，帮我出今天的 AI 情报局两张海报，先不要推送，等我确认。
```

审核后推送：

```text
使用 $ai-intel-poster-automation，把刚刚生成的两张 AI 情报局海报推送到钉钉群。
Webhook 是：<你的钉钉机器人 webhook>
```

创建定时任务：

```text
使用 $ai-intel-poster-automation，刚刚这版内容和版式我确认了。帮我创建定时任务：每周一、三、五上午 10 点，自动生成并推送 AI 情报局两张海报。
Webhook 是：<你的钉钉机器人 webhook>
```

更换 webhook：

```text
使用 $ai-intel-poster-automation，把 AI 情报局定时任务的 webhook 改成这个：
<新的钉钉机器人 webhook>
```

## 海报模板规则

固定骨架：

- 大标题：`AI情报局`
- 副标题：`3 分钟看懂 AI 新变化`
- 日期：当天日期
- 右上角：3D 小机器人
- 中部：1 个「今日重点」大卡片
- 下方：2 排共 4-6 个次要模块
- 底部：弱营销版课程横幅，正常资讯版趋势条
- 页脚：`AI短视频课程教研组`

动态变化：

- 每日资讯内容
- 图标和卡片插画
- 小机器人手持物和状态
- 装饰元素
- 分类标签

固定要求：

- 必须用 `imagegen` / 内置 `image_gen` 出最终海报图。
- 不要用 HTML、SVG、canvas 替代最终海报。
- 不要把任何人的 webhook 写入 Skill 文件。

## 示例海报

更多图片见 [examples](./examples/README.md)。

![2026-05-20 弱营销版](./examples/images/ai-intel-2026-05-20-weak-marketing.png)

![2026-05-20 正常资讯版](./examples/images/ai-intel-2026-05-20-normal.png)
