# Instructions for GitHub Copilot

The owner of this repository directs the work and does not read code. Changes here are
written by AI coding agents (mostly Claude Code). Copilot's main job in this repository is
to be an independent second reviewer on pull requests.

## When reviewing a pull request

- Look first for things that would hurt the owner: correctness bugs, data loss, security
  problems (leaked secrets, injection, unsafe input handling), broken builds or deploys,
  and changes that quietly do something different from what the pull request says.
- Check the change against the project's own rules in `CLAUDE.md`, `AGENTS.md` or other
  rule files at the repository root, if they exist. A broken project rule is a finding.
- Skip style nitpicks that a linter or formatter would catch, and personal preferences.
- For each finding, say in one or two plain sentences what goes wrong and when, so the
  agent fixing it, and the owner reading it, understand the effect without reading code.
- If you find nothing important, say so briefly rather than inventing minor comments.

## When working on an assigned issue

- Follow `CLAUDE.md` / `AGENTS.md` if present; they describe how this project is built
  and checked.
- Keep the change to what the issue asks for. Run the project's checks before finishing.
