# Verify Patterns

Review AI agent code for the bugs linters tend to miss: loops that never end, retries with no limit, tools the prompt mentions but nobody defined, and graphs that can't reach an exit.

## Purpose

Agent code fails in its own ways. A `@retry` with no stop condition, a tool name in the system prompt that was never registered, or a LangGraph cycle with no path to `END` can all pass review and only show up at runtime.

This skill walks the project through a fixed checklist for those failures and reports each finding with its location and a suggested fix.

## When to Use

- Before merging or shipping AI agent code
- After adding tools, retries, or graph edges
- When an agent loops, stalls, or calls a tool that doesn't exist
- Trigger phrases: "verify agent patterns", "check loops", "verify tools", "check retry limits"

## What It Checks

| Check | Looks for |
|-------|-----------|
| Loop safety | `while True` with no `break`, recursion with no base case |
| Retry limits | tenacity, backoff, urllib3, httpx, async-retry, p-retry, and custom retry loops with no explicit limit |
| Tool consistency | Tools referenced in prompts but never defined, and tools never passed to the model |
| Context size | System prompts and tool descriptions over token thresholds |
| Graph cycles | LangGraph cycles with no reachable `END` |

It detects LangGraph, CrewAI, AutoGen, and LangChain projects, and also works on plain OpenAI or Anthropic SDK code.

## Output

A Markdown report with passes, warnings, and issues. Each finding includes a file and line, and is tagged:

- `[P]`: an explicit pattern rule
- `[H]`: a judgment call

The model applies both kinds of check, so results can vary between runs. Treat the report as a review aid, not a guarantee.

## Prerequisites

None. The skill only reads files, and has no scripts, telemetry, or network calls of its own.

## Source

Maintained in [Aurite-ai/agent-verifier](https://github.com/Aurite-ai/agent-verifier) (MIT, Copyright (c) 2026 Aurite AI), which also has skills for security, code quality, and language-specific checks.
