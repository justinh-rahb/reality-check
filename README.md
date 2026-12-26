# Reality Check

Reality Check is an agent skill for deciding whether an idea is worth pursuing before you spend time building it. It challenges assumptions, checks what already exists, and recommends the smallest useful next step.

## Install

Reality Check uses the [Agent Skills format](https://agentskills.io/specification). All instructions live in [SKILL.md](SKILL.md). The optional `agents/openai.yaml` supplies display settings for OpenAI clients. No API key, plugin, or runtime is required by the skill itself.

Choose a personal install location for your harness. These commands use Git and a POSIX shell.

### Codex, Gemini CLI, OpenCode, and GitHub Copilot CLI

One checkout works across [Codex](https://developers.openai.com/codex/skills/), [Gemini CLI](https://geminicli.com/docs/cli/skills/), [OpenCode](https://opencode.ai/docs/skills/), and [Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills).

```sh
git clone https://github.com/justinh-rahb/reality-check.git ~/.agents/skills/reality-check
```

### Claude Code

For [Claude Code](https://code.claude.com/docs/en/skills), install directly into its personal skills directory.

```sh
git clone https://github.com/justinh-rahb/reality-check.git ~/.claude/skills/reality-check
```

If you already installed the shared checkout above, link it instead of cloning again.

```sh
mkdir -p ~/.claude/skills
ln -s ~/.agents/skills/reality-check ~/.claude/skills/reality-check
```

### Other harnesses

For any other Agent Skills client, copy the folder into its skills directory so the file is at `reality-check/SKILL.md`. For a chat tool without skill discovery, attach [SKILL.md](SKILL.md) and ask it to apply the instructions to your proposal. If it lacks web access, ask it to identify which alternatives still need verification.

## Try it

Start a fresh session. In Claude Code, type `/reality-check`. In Codex, use `$reality-check`. In clients with automatic skill selection, ask by name and include the problem, current workaround, and constraints.

> Use Reality Check to assess this idea. Our team spends two hours a week copying GitHub issues into a status report. Should we build a dashboard? We can't send issue data to another service.

## What to expect

The skill asks the agent to lead with a recommendation and explain the evidence behind it. For the dashboard example, the key question is who needs the report and what decisions they make with it. If the team only needs a weekly summary, testing a saved issue query for one reporting cycle could be enough to decide whether a dashboard is worth maintaining.

For larger decisions, the skill asks the agent to compare existing tools, configuration changes, upstream contributions, and custom builds. It also asks the agent to flag anything it couldn't verify and explain what evidence would change its recommendation.

## More prompts

- **Rewrite** — “Our test suite takes 20 minutes. What should we measure before switching frameworks?”
- **Fork** — “We need one feature the upstream project lacks. Compare a plugin, a pull request, and a fork.”
- **Learning project** — “I want to write a database to learn how indexes work. What's the smallest experiment that would teach me something?”

Read the full [skill instructions](SKILL.md) for how the agent weighs tradeoffs and handles decisions you've already made.

## Credits and license

Adapted from [Ponytail](https://github.com/DietrichGebert/ponytail/blob/main/skills/ponytail/SKILL.md) by DietrichGebert under the [MIT License](LICENSE).
