# Drama Skills

Vendored copy of the [drama-skills](https://github.com/zenstory-ai/drama-skills)
suite by ZenStory AI (MIT licensed).

- Upstream: https://github.com/zenstory-ai/drama-skills
- Commit: `86c2aa1bb163207ecb75d14fb29a88cce24c78e0`
- Installed: 2026-09-15

Eleven skills covering AI short-drama production: project init and routing,
development, writing, asset extraction, image prompts, storyboarding, video
prompts, production, editing, review, and novel analysis.

| Skill | Purpose |
| --- | --- |
| `short-drama` | Project init, routing, dashboard, look development |
| `short-drama-novel-analyze` | Read-only structural analysis of long-form source material |
| `short-drama-develop` | Adaptation plan, story engine, episode map |
| `short-drama-write` | Episode scripts |
| `short-drama-assets` | Character / location / prop visual specs |
| `short-drama-image-prompts` | Copy-ready image prompts |
| `short-drama-storyboard` | Shot lists and frozen keyframes |
| `short-drama-video-prompts` | Copy-ready video prompts |
| `short-drama-produce` | Executes confirmed generation jobs |
| `short-drama-edit` | Cuts produced shots into a film |
| `short-drama-review` | Reviews any stage's output |

Requires Python 3.9+ for the helper scripts bundled with several skills.
Skill content and prompts are in Chinese; the README above is upstream's
English translation.

## Updating

```bash
git clone https://github.com/zenstory-ai/drama-skills.git /tmp/drama-skills
rm -rf .claude/skills/short-drama*
cp -r /tmp/drama-skills/skills/. .claude/skills/
```

Upstream license: see each skill's `SKILL.md` frontmatter (`license: MIT`).
