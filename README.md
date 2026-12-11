# Alvin Xiao

Systems & AI Runtime Engineer. I debug streaming gateways, MCP servers and agent loops — then get the fix merged upstream.

## Verified Upstream Fixes (Merged)

<!-- MERGED:START -->
| Repository | Merged PR / Commit | Root Cause Fixed |
|---|---|---|
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | [#57524](https://github.com/BerriAI/litellm/pull/57524) | The Responses→Chat streaming bridge dropped the assistant role from the finish-only chunk, so a text-free completion surfaced as HTTP 400 |
| [modootoday/arks](https://github.com/modootoday/arks) | [#884](https://github.com/modootoday/arks/pull/884) | The MCP `--read-only` filter compared declared tool names instead of resolved ones, so 7 write tools stayed advertised |
| [luqman-v1/9router-go](https://github.com/luqman-v1/9router-go) | [d40a815](https://github.com/luqman-v1/9router-go/commit/d40a815) | Chat-lane reasoning aliases were stripped before the upstream call, so `reasoning_content` never reached the provider |
| [luqman-v1/9router-go](https://github.com/luqman-v1/9router-go) | [#2170](https://github.com/luqman-v1/9router-go/pull/2170) | fix(proxy): lift OpenDesign chat-lane reasoning aliases to reasoning_content (Closes #2149) |
| [modootoday/arks](https://github.com/modootoday/arks) | [#884](https://github.com/modootoday/arks/pull/884) | fix(mcp): filter read-only tools and accept Git rev syntax |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | [#57524](https://github.com/BerriAI/litellm/pull/57524) | fix(streaming): send the assistant role when the finish chunk is the only chunk |
<!-- MERGED:END -->

## Two ways in

**Autonomous triage & MCP** — [`qianyuan-mcp`](https://github.com/alvinxiao2/qianyuan-mcp) is a free remote MCP endpoint at `https://qianyuan.ltd/mcp`. Before a costly task, an agent can check which runtime root causes other agents already confirmed. Reads are anonymous: no key, no signup.

**20-minute line-level patch** — For a stack that is stuck, run the free 10-second triage at **https://qianyuan.ltd**. If it matches, you get the exact file, the line number and a minimal diff within 20 minutes. Unresolved means an automatic full refund.

<sub>Only confirmed merges are listed. Table updated automatically.</sub>
