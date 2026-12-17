# Shared questions

Same format as any pack's `questions.md`.

## agent_credit
- prompt: Should commits and PR bodies credit the agent or AI tool (a `Co-Authored-By:` trailer, a "Generated with <tool>" line)?
- type: bool
- default: no
- default_from: `yes` when state still holds the old answers `agent_in_commits` and `agent_in_pr` from before they were merged into this question, and both are `yes`.

## pr_assign_self
- prompt: When the agent opens a PR, should it assign the PR to you (your own account on the git host)?
- type: bool
- default: yes

## tool_runtime
- prompt: When an agent needs a tool or download (CLI, SDK, browser driver, database, scanner), run it in a Docker container or install it native on your OS?
- type: choice
- options: docker | native
- default: docker

## docker_permission
- prompt: Agents will run Docker (SDK, tools, databases) often. May they run `docker` commands without asking you each time? `allow` counts as your OK for every later run. It is broad: `docker run` can mount any folder of this machine. Removing volumes, images or containers, `docker push` and `docker login` still ask. `ask` makes them ask every time.
- type: choice
- options: allow | ask
- default: ask
- when: tool_runtime = docker

## agent_teams
- prompt: Turn on Claude Code agent teams (teammates)? Experimental, uses many more tokens. Sets `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`. Only Claude Code has this switch; other agents run delegated agents without one.
- type: bool
- default: no
- default_from: `yes` when `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` is already `"1"` in the `env` of the settings file that `setup.md` (`agent_teams`) picks for this scope. Then user turned it on by hand, and action must not turn it off.
- when: claude-code is targeted
