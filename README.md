# Try To Break It: Claude skills

Claude skills from the **Try To Break It** channel: tested on real everyday tasks, with notes on where they fall short.

- TikTok / Instagram: [@trytobreak.it](https://www.tiktok.com/@trytobreak.it)
- YouTube: [@trytobreakit](https://www.youtube.com/@trytobreakit)

## Skills

| Skill | What it does | Video | Tested on | Known limits |
|---|---|---|---|---|
| [pre-publish-privacy-check](skills/pre-publish-privacy-check/) | Reviews files before you publish or push them publicly and flags secrets, personal info, and private paths | Coming soon | Claude Code | A second look, not a guarantee; pair with a secret scanner |

## Installing a skill

A skill is a folder with a `SKILL.md` file.

**Claude Code**
- Just for you, in every project: copy the skill folder into `~/.claude/skills/`
- For one project: copy it into that project's `.claude/skills/`

Example:
```bash
git clone https://github.com/trytobreakit/claude-skills
cp -r claude-skills/skills/pre-publish-privacy-check ~/.claude/skills/
```

**Claude apps (claude.ai / desktop)**
Zip the skill folder and upload it under Settings → Capabilities → Skills (where available on your plan).

Steps and menu names change; check Anthropic's current skills docs if something doesn't match.

## How skills here are tested
Every skill is run on real tasks before it's published, then pushed until it breaks. What broke goes in the
**Known limits** column and in the skill's own notes. Found a new way to break one? Open an issue.

## License
[MIT](LICENSE). Use, change, and share freely.
