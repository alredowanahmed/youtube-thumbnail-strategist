# YouTube Thumbnail Strategist

[![MIT License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

An open-source AI skill for **YouTube thumbnail strategy, title-thumbnail packaging, creative briefs, image-generation prompts, design critique, and thumbnail testing**. Use it with **Claude Code** and **OpenAI Codex** to turn a video idea into clear, differentiated thumbnail concepts built around the viewer promise.

> A thumbnail is not just an image. It is part of the video's packaging: the idea, title, and visual must work together.

## What it helps you do

- **Develop the packaging strategy** — clarify the video's promise, target viewer, and strongest visual angle.
- **Generate title directions** — explore at least 10 meaningfully different title options before choosing a thumbnail direction.
- **Create distinct concepts** — develop multiple visual routes and at least three genuinely different thumbnail candidates when the brief and assets allow.
- **Plan before the shoot** — prepare creative briefs, shot lists, camera angles, poses, expressions, props, and lighting notes.
- **Write image-generation prompts** — translate selected concepts into practical prompts for compatible image tools.
- **Review existing thumbnails** — assess visual hierarchy, composition, contrast, typography, clarity, and promise accuracy.
- **Pair titles and thumbnails** — make each element add information instead of repeating the same message.
- **Plan tests and iterations** — compare differentiated concepts and learn from available channel data without inventing results.

## The strategy workflow

1. **Understand the video** — identify the real promise, audience, strongest moment, and creative constraints.
2. **Research the opportunity** — when research tools or reference material are available, study relevant outlier videos and the channel's own baseline.
3. **Explore titles** — create at least 10 distinct title directions.
4. **Build the creative brief** — map out around five visual routes where practical, then select the strongest concepts to develop.
5. **Plan the capture** — specify the images, angles, expressions, actions, and assets needed before production whenever possible.
6. **Develop the thumbnails** — create at least three meaningfully different candidates when the available assets permit.
7. **Complete the package** — ensure the title and thumbnail complement one another and accurately represent the video.
8. **Review and test** — check the design at small size, use platform testing features where available, and record what the results actually show.

The skill uses the **click-to-unpause** idea where appropriate: show a compelling instant, action, expression, or reveal that makes the viewer want to discover what happens next.

## Installation

Download the repository using **Code → Download ZIP** on GitHub, then extract it. Keep the complete `youtube-thumbnail-strategist` directory intact, including `SKILL.md`, `references/`, and `templates/`.

### Claude Code

For all projects, copy the skill directory to:

```text
~/.claude/skills/youtube-thumbnail-strategist/
```

For a single project, copy it to:

```text
<project-root>/.claude/skills/youtube-thumbnail-strategist/
```

Start or restart Claude Code. You can invoke the skill with `/youtube-thumbnail-strategist` or describe the thumbnail task in natural language.

### OpenAI Codex

For all projects, copy the skill directory to:

```text
~/.agents/skills/youtube-thumbnail-strategist/
```

For a single project, copy it to:

```text
<project-root>/.agents/skills/youtube-thumbnail-strategist/
```

In Codex, use `/skills` to view available skills or invoke `$youtube-thumbnail-strategist`. If it does not appear, restart Codex and check that the full directory was copied.

> **Important:** Do not install only `SKILL.md`. The files in `references/` and `templates/` provide supporting instructions used by the skill.

## Quick start

After installation, try one of these prompts.

### Create a thumbnail strategy

```text
Use the youtube-thumbnail-strategist skill.

Build a complete YouTube thumbnail strategy for this video:
[Describe the video idea, audience, and key moments.]

Give me 10 title options, five distinct visual routes, a pre-shoot
creative brief, and three differentiated thumbnail concepts.
```

### Review an existing thumbnail

```text
Use the youtube-thumbnail-strategist skill.

Review the attached thumbnail and its title. Evaluate clarity at mobile
size, visual hierarchy, composition, contrast, typography, and whether
the thumbnail adds information beyond the title. Prioritize the most
important improvements and propose three distinct alternatives.
```

### Prepare a pre-shoot brief

```text
Use the youtube-thumbnail-strategist skill.

Turn this video outline into a pre-shoot thumbnail brief. Include
camera angles, poses, expressions, lighting, props, framing, required
source images, and image-generation prompts for the selected concepts.
```

## Project structure

```text
youtube-thumbnail-strategist/
├── SKILL.md
├── LICENSE
├── README.md
├── agents/
│   └── openai.yaml
├── references/
│   ├── packaging-framework.md
│   ├── creative-brief-and-capture.md
│   ├── design-execution-extensions.md
│   ├── testing-and-iteration.md
│   └── source-notes.md
└── templates/
    └── thumbnail-brief-template.md
```

| File | Description |
|---|---|
| `SKILL.md` | Main skill instructions and end-to-end workflow. |
| `agents/openai.yaml` | Optional display metadata for compatible OpenAI skill interfaces. |
| `references/packaging-framework.md` | Video promise, audience, title, thumbnail, and outlier-research principles. |
| `references/creative-brief-and-capture.md` | Pre-production creative brief and image-capture guidance. |
| `references/design-execution-extensions.md` | Supplementary composition, colour, contrast, typography, and finishing checks. |
| `references/testing-and-iteration.md` | Thumbnail testing, performance expectations, and iteration guidance. |
| `references/source-notes.md` | Transcript-derived principles and source timecodes. |
| `templates/thumbnail-brief-template.md` | Reusable thumbnail planning template. |

## Design principles

The workflow emphasizes a few practical principles:

- **Concept before decoration:** start with the story the image needs to communicate.
- **Distinct ideas over cosmetic variants:** a colour change or different crop alone does not make a new concept.
- **Fast visual comprehension:** make the main subject and visual point understandable at a glance.
- **Title-thumbnail complementarity:** each should contribute a different part of the promise.
- **Audience-aware language:** avoid unexplained jargon when the intended audience is broad.
- **Honest packaging:** the thumbnail should represent something the actual video delivers.
- **Evidence over guesswork:** use real channel data and testing where available; never fabricate analytics or results.

## Source and attribution

The strategy framework was developed from a user-provided text transcript titled **“2-Hour Youtube Masterclass From The World's Highest-Paid Strategist.”** The transcript timecodes and the principles derived from it are documented in [`references/source-notes.md`](references/source-notes.md). The transcript appears to be automatically captioned, so wording and timestamps may contain errors.

This project distinguishes between:

- **Transcript-derived principles**, including title-first packaging, pre-shoot thumbnail briefs, click-to-unpause thinking, differentiated thumbnail concepts, and testing.
- **Supplementary design guidance**, including practical composition, colour, contrast, typography, and finishing checks. These additions are not presented as direct teachings or quotations from the speaker.

The source broadcast, original video or audio, full transcript, third-party thumbnails, logos, and other third-party assets are not included in this repository. All third-party names, trademarks, and materials remain the property of their respective owners. This is an independent community project and is not affiliated with or endorsed by YouTube, Google, Anthropic, OpenAI, or any person featured in the source material.

## Limitations

- This skill does not guarantee views, virality, click-through rate (CTR), revenue, or channel growth.
- It does not directly render image files. It creates strategy, briefs, prompts, and review guidance for use with compatible image tools.
- Research and analytics depend on the tools, access, and information available in the user's environment.
- It does not fabricate analytics, A/B test outcomes, or performance lifts.
- It does not prescribe one universal colour palette, font, layout, or facial expression for every channel.
- Creators remain responsible for ensuring that thumbnails accurately represent their videos and comply with applicable platform rules and rights.

## Contributing

Contributions are welcome. Issues, corrections, workflow improvements, and practical examples are encouraged.

Before submitting a pull request:

1. Keep instructions clear and platform-compatible.
2. Preserve the distinction between transcript-derived principles and supplementary design guidance.
3. Do not add unsupported performance claims or guaranteed results.
4. Verify all referenced file paths and update the documentation when workflows change.

## License

This project is licensed under the **MIT License**. You may use, copy, modify, distribute, and use the original project materials commercially, subject to the terms in [`LICENSE`](LICENSE).

The MIT License applies only to the original materials in this repository. It does not grant rights to the source broadcast, transcript, third-party images, trademarks, or other materials owned by others.

---

If this skill helps your workflow, **consider giving the repository a star**. It helps more creators and developers discover the project. Contributions and feedback are always welcome.
