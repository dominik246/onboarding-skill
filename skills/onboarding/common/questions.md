# Shared questions

Same format as any pack's `questions.md`.

## agent_in_commits
- prompt: Should commit messages credit the agent or AI tool (a `Co-Authored-By:` trailer, for example)?
- type: bool
- default: no

## agent_in_pr
- prompt: Should PR bodies say the agent or AI tool wrote or co-wrote the PR ("Generated with <tool>", for example)?
- type: bool
- default: no

## pr_assign_self
- prompt: When the agent opens a PR, should it assign the PR to you (your own account on the git host)?
- type: bool
- default: yes

## tool_runtime
- prompt: When an agent needs a tool or download (CLI, SDK, browser driver, database, scanner), run it in a Docker container or install it native on your OS?
- type: choice
- options: docker | native
- default: docker

## agent_teams
- prompt: Turn on Claude Code agent teams (teammates)? Experimental, uses many more tokens. Sets `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`. Only Claude Code has this switch; other agents run delegated agents without one.
- type: bool
- default: no
- default_from: `yes` when `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` is already `"1"` in the `env` of the settings file that `setup.md` (`agent_teams`) picks for this scope. Then user turned it on by hand, and action must not turn it off.
- when: claude-code is targeted
