# Reality Check

Reality Check is an agent skill for deciding whether an idea is worth pursuing before you spend time building it. It challenges assumptions, checks what already exists, and recommends the smallest useful next step.

## Try it in Codex

Install the skill for your user account on macOS or Linux with Git.

```sh
git clone https://github.com/justinh-rahb/reality-check.git ~/.agents/skills/reality-check
```

Start a new Codex session and mention `$reality-check` in your prompt. Include the problem, what you do today, and any constraints that could change the answer.

> $reality-check Our team spends two hours a week copying GitHub issues into a status report. Should we build a dashboard? We can't send issue data to another service.

## What to expect

The skill asks the agent to lead with a recommendation and explain the evidence behind it. For the dashboard example, the key question is who needs the report and what decisions they make with it. If the team only needs a weekly summary, testing a saved issue query for one reporting cycle could be enough to decide whether a dashboard is worth maintaining.

For larger decisions, the skill asks the agent to compare existing tools, configuration changes, upstream contributions, and custom builds. It also asks the agent to flag anything it couldn't verify and explain what evidence would change its recommendation.

## More prompts

- **Rewrite** — “$reality-check Our test suite takes 20 minutes. What should we measure before switching frameworks?”
- **Fork** — “$reality-check We need one feature the upstream project lacks. Compare a plugin, a pull request, and a fork.”
- **Learning project** — “$reality-check I want to write a database to learn how indexes work. What's the smallest experiment that would teach me something?”

Read the full [skill instructions](SKILL.md) for how the agent weighs tradeoffs and handles decisions you've already made.

## Credits and license

Adapted from [Ponytail](https://github.com/DietrichGebert/ponytail/blob/main/skills/ponytail/SKILL.md) by DietrichGebert under the [MIT License](LICENSE).
