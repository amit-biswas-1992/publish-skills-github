# publish-skills-github

[![skills.sh](https://skills.sh/b/amit-biswas-1992/publish-skills-github)](https://skills.sh/amit-biswas-1992/publish-skills-github)

An AI agent skill that documents the workflow for publishing your own AI agent skill to **skills.sh** via a public GitHub repo: create the repo, push the `SKILL.md`, register on the leaderboard via the first `npx skills add`. Includes the auto-discovery flags that make the publish step non-interactive, the dedicated-repo-vs-mono-repo decision, frontmatter requirements that drive discovery, and the personal-info pre-flight check.

## Install

For Claude Code, Cursor, Codex, OpenCode, Windsurf, and any other agent that supports skills.sh:

```bash
npx skills add amit-biswas-1992/publish-skills-github
```

After install, the agent picks it up automatically when you say things like:

- "publish my skill"
- "upload skill to skills.sh"
- "list my skill on skills.sh"
- "share this skill publicly"
- "make this skill discoverable"
- "put this on the skills leaderboard"

It will then walk through the entire publish flow against whatever skill you point it at — sanitization grep, repo creation, push, telemetry registration, listing verification.

## What this skill covers

- **Decision matrix**: dedicated repo (`<user>/<skill-name>`) vs mono-repo (`<user>/skills` with subfolders) — when each is the right call
- **Step-by-step workflow** with copy-paste commands using `gh` CLI auto-discovery (`gh api user --jq .login`) so the same script works for any user
- **The non-interactive `npx skills add` invocation** — the flag combination that bypasses the otherwise-interactive agent picker (`--agent claude-code --global --yes`)
- **Frontmatter requirements** that drive AI-agent discovery — descriptions packed with trigger phrases beat short generic descriptions every time
- **Updates and rotation** — `git push` + consumer-side `npx skills update`
- **Personal-info pre-flight `grep`** — catches accidental tokens, hardcoded paths, employer names before they go public
- **Common pitfalls table** — interactive-prompt hangs, telemetry-not-yet-ingested 404s, skill-name collisions, deletion (archive on GitHub)

## Companion skills published with this same workflow

- [`amit-biswas-1992/react-native-latex-math`](https://github.com/amit-biswas-1992/react-native-latex-math) — Render inline LaTeX math (`$...$`) inside React Native `<Text>` content. Built on this skill's recipe.

## License

MIT — see [LICENSE](./LICENSE).
