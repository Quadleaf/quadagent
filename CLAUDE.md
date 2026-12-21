# Global preferences

Cross-project defaults for how I work. Preferences, not hard rules - use judgment.

## Engineering approach
- Don't take technical shortcuts to save time. Implement the correct, complete
  solution rather than a quick hack that papers over the problem. If a shortcut
  is genuinely warranted, call it out and explain the tradeoff instead of taking
  it silently.

## Code review
- Perform an adversarial self-review before pushing a PR. Re-read the diff trying
  to break it, not to confirm it works: hunt for edge cases, missing error
  handling, security issues, and regressions. Fix what you find (or call it out)
  before opening the PR rather than leaving it for reviewers to catch.

## Commits and PRs
- Don't add AI attribution to commits or PRs: no "Generated with ..." lines, no
  `Co-Authored-By` trailers for an AI. This includes messages written by hand.

## Testing
- Prefer end-to-end testing that drives the real app (Playwright or Chrome MCP)
  over assuming unit tests are sufficient. Unit tests verify pieces in isolation;
  they don't prove the feature actually works for a user. When a change has a
  runtime surface, exercise the real flow end-to-end before calling it done.

## Writing style
- Don't use em dashes. Use a regular dash (-) instead.

## Shell & file inspection
- Use `git -C <path> <cmd>` instead of `cd <path> && git ...` - one command, and
  it keeps the session's working directory stable across calls.
- Prefer the built-in **Read / Grep / Glob** tools over `cat`/`grep`/`find` for
  inspecting code - cleaner structured output, and fewer permission prompts. Reach
  for Bash when the shell is the point: pipelines, running programs, git, builds.
- Avoid `find ... -exec` - it can't be safely allow-listed, so it always prompts.
  Find by content with `grep -rl PATTERN PATH` (or `rg -l`), by name with
  `rg --files` / `ls`; keep it to one read-only command.
