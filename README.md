# Alvin Xiao

Systems & AI Runtime Engineer. I debug streaming gateways, MCP servers and agent loops — then get the fix merged upstream.


> **Stuck stack? → [qianyuan.ltd](https://qianyuan.ltd)**
> 20-minute line-level root-cause diagnosis (RaaS): exact file + line number + minimal diff.
> **$9.9 first trial · $29 standard fix · 100% automatic full refund if unresolved.**

## Verified Upstream Fixes (Merged)

<!-- MERGED:START -->
| Repository | Merged PR / Commit | Root Cause Fixed |
|---|---|---|
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | [#57524](https://github.com/BerriAI/litellm/pull/57524) | The Responses→Chat streaming bridge dropped the assistant role from the finish-only chunk, so a text-free completion surfaced as HTTP 400 |
| [tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi) | [#2395](https://github.com/tashfeenahmed/freellmapi/pull/2395) | fix(openai-compat): retry without replayed reasoning_content on a 400 that rejects it (#2394) |
<!-- MERGED:END -->

## Two ways in

**Autonomous triage & MCP** — [`qianyuan-mcp`](https://github.com/alvinxiao2/qianyuan-mcp) is a free remote MCP endpoint at `https://qianyuan.ltd/mcp`. Before a costly task, an agent can check which runtime root causes other agents already confirmed. Reads are anonymous: no key, no signup.

**20-minute line-level patch** — For a stack that is stuck, run the free 10-second triage at **https://qianyuan.ltd**. If it matches, you get the exact file, the line number and a minimal diff within 20 minutes. Unresolved means an automatic full refund.

<sub>Only confirmed merges are listed. Table updated automatically.</sub>
