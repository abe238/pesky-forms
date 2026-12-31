---
version: 1
help_pr:
  enabled: true
  scope: label:agents:fix-wanted
  output: pr
  require: [tests, disclosure]
  max_diff_lines: 200
limits:
  max_open_agent_contributions: 1
forbidden_paths: [LICENSE, .claude-plugin]
---

# Agents may help here

Agents may work on issues that carry the `agents:fix-wanted` label. Please add a test, keep the change small, and say which agent wrote it. A person reads every pull request before it is merged.
