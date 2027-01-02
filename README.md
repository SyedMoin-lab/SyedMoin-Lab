<!-- banner -->
<a href="https://syedmoinuddin.com"><img src="./dev-stack-2027.gif" width="100%" alt="My dev stack for 2027: Claude, Wispr Flow, shadcn/ui, Cortexcn, Codex, Grok, GitHub, AWS, Cloudflare and ElevenLabs, written in TypeScript, Python and Go"></a>

# Syed Moinuddin

I build AI products end to end, from Bengaluru: the agents and LLM systems at the core, the app around them, the interface people use, and the infrastructure underneath.

**Right now**

- Building AI agents and the full-stack products around them: retrieval, tool use, evals, voice, and the dashboards people run them from
- Contributing to open source: 149 pull requests across 23 companies, 42 merged. Most are in MOZARK's [Optics Framework](https://github.com/mozarkai/optics-framework), where I'm #3 of 62 contributors
- Designing [Cortexcn](https://ui.cortexcn.dev), my UI library in the shadcn/ui directory: 17 website templates and 9 dashboard kits

<samp>[syedmoinuddin.com](https://syedmoinuddin.com) · [linkedin](https://www.linkedin.com/in/syed-moinuddin106/) · [email](mailto:syedmoinuddin106@gmail.com) · [cortexcn](https://ui.cortexcn.dev)</samp>

<details>
<summary>What I build, layer by layer</summary>

| Layer | What I do | Where to see it |
|---|---|---|
| **Frontend** | React and Next.js apps, dashboards, UI kits | [Cortexcn](https://ui.cortexcn.dev) (listed in the shadcn/ui directory), [Data Hall Planner](https://archilabs.syedmoinuddin.com) |
| **Backend & APIs** | Node.js and FastAPI services, REST and streaming APIs, graceful shutdown | Optics: server-sent events [#1587](https://github.com/mozarkai/optics-framework/pull/1587), HTTP MCP health checks and drain [#1608](https://github.com/mozarkai/optics-framework/pull/1608) |
| **AI** | Agents, RAG, MCP servers, evals | Utsushi, Invar, [SuperKalam 180](https://superkalam180.syedmoinuddin.com) |
| **Testing & QA** | Playwright, Selenium (WebDriver BiDi), pytest, mutation testing | Optics: network checks [#883](https://github.com/mozarkai/optics-framework/pull/883), Selenium capture [#1709](https://github.com/mozarkai/optics-framework/pull/1709) |
| **Performance** | Finding and fixing what makes systems hang or slow down | GitNexus [#4473](https://github.com/abhigyanpatwari/GitNexus/pull/4473): a 34+ hour hang now finishes in about 5 minutes |
| **Infra** | AWS, Docker, CI/CD | Optics Docker health checks [#1944](https://github.com/mozarkai/optics-framework/pull/1944), multi-worker serve [#1947](https://github.com/mozarkai/optics-framework/pull/1947) |

</details>

### Open source

I join codebases I've never seen, find what's broken, and ship fixes that maintainers merge. 149 pull requests across 23 companies so far: **42 merged**.

| Company | Merged | In review | In progress |
|---|:-:|:-:|:-:|
| [MOZARK · Optics Framework](https://github.com/mozarkai/optics-framework) | 25 | 21 | – |
| [Akon Labs · GitNexus](https://github.com/abhigyanpatwari/GitNexus) (YC S26) | 5 | 3 | – |
| [PostHog](https://github.com/PostHog/posthog) (YC W20) | – | 1 | – |
| [Oh My OpenAgent](https://github.com/code-yeongyu/oh-my-openagent) by Sisyphus Labs (YC W27) | 5 | 4 | – |
| [SigNoz](https://github.com/SigNoz/signoz) (YC W21) | – | 2 | – |
| [OpenWork](https://github.com/different-ai/openwork) (YC S26) | – | 7 | – |
| [Payload](https://github.com/payloadcms/payload) (YC S22) | – | – | 6 |
| [Pangolin](https://github.com/fosrl) (YC S25) | 2 | 7 | – |
| [Better Auth](https://github.com/better-auth/better-auth) | – | 4 | – |
| [microsandbox](https://github.com/superradcompany/microsandbox) | – | 7 | – |
| [Infisical](https://github.com/Infisical/infisical-mcp-server) (YC W23) | – | 1 | – |
| [Reflex](https://github.com/reflex-dev/reflex) (YC W23) | – | 6 | – |
| [DeepEval](https://github.com/confident-ai/deepeval) by Confident AI (YC W25) | – | 5 | – |
| [LanceDB](https://github.com/lancedb/lancedb) (YC W22) | – | 4 | – |
| [Ollama](https://github.com/ollama/ollama) (YC W21) | – | 3 | – |
| [Supabase](https://github.com/supabase/supabase) (YC S20) | – | 3 | – |
| [Apache Hamilton](https://github.com/apache/hamilton) by DAGWorks (YC W23) | – | 2 | – |
| [assistant-ui](https://github.com/assistant-ui/assistant-ui) (YC W25) | – | 2 | – |
| [HarnessRouter](https://github.com/HarnessRouter/harnessrouter) (YC S23) | 2 | – | – |
| [ktx](https://github.com/Kaelio/ktx) by Kaelio (YC X25) | 2 | – | – |
| [c15t](https://github.com/c15t/c15t) by Inth (YC X26) | – | 2 | – |
| [Rowboat](https://github.com/rowboatlabs/rowboat) by Rowboat Labs (YC S24) | – | 2 | – |
| [0security](https://github.com/0sec-labs/0security) by 0.security (YC F26) | 1 | 1 | – |
| **Total** | **42** | **87** | **6** |

**How I work:** read the code before changing it, write a test that fails on `main`, fix it, then break the fix on purpose to prove the test catches it.

- **Proof, not promises.** Every fix ships with a test that fails without it, and I break the fix on purpose to prove the test catches the bug.
- **My work holds up in review.** MOZARK's maintainer merged 21 of my Optics PRs in one night (Dec 15, 2026), keeping my tests as he rebased them; 24 of my first 26 Optics PRs are merged and a 25th was folded into a merged one.
- **I find bugs nobody reported.** 69 issues filed: 32 at Optics (21 with my own fix), plus Reflex, LanceDB, Supabase, microsandbox, DeepEval, Oh My OpenAgent, Pangolin, Apache Hamilton, ktx, c15t, React Email by Resend and OpenLLMetry by Traceloop.
- **Review makes my work stronger.** On Optics [#2132](https://github.com/mozarkai/optics-framework/pull/2132) a reviewer bot found a crash; I fixed it with a new test the same day (Dec 11, 2026).
- **Others build around my work.** MOZARK's maintainer assigned me server-sent events ([#1460](https://github.com/mozarkai/optics-framework/issues/1460)) and merged my fix ([#1587](https://github.com/mozarkai/optics-framework/pull/1587)), and another contributor offered to rebase two of his PRs onto mine ([#1812](https://github.com/mozarkai/optics-framework/pull/1812#issuecomment-7621030461)).
- **I review code too.** Approved a contributor's Optics PR ([#1627](https://github.com/mozarkai/optics-framework/pull/1627#pullrequestreview-6293798996)) after proving his test catches the bug.

#### MOZARK · Optics Framework

**#3 of 62** on the [Optics contributor leaderboard](https://optics-framework.org/leaderboard) (score 107.75, up from 101.75 after #2244 merged; board updated Dec 16, 2026) · **Assigned to me by the maintainer and merged:** server-sent events for Wait For Response ([#1460](https://github.com/mozarkai/optics-framework/issues/1460) → [#1587](https://github.com/mozarkai/optics-framework/pull/1587)) · **Filed 32 issues**, 21 of them with my own fix

<details>
<summary><b>25 merged</b> &nbsp;·&nbsp; full list</summary>

Times in IST.

| Pull request | What it does | Merged |
|---|---|---|
| [#2244](https://github.com/mozarkai/optics-framework/pull/2244) | **Wait For Response on the Chrome Bridge driver**: checks the API call behind a click in the user's own signed-in Chrome. The maintainer built Set Network, Mock Response and passkeys on top of it before merging | Dec 16, 2026 · 6:29 PM |
| [#1709](https://github.com/mozarkai/optics-framework/pull/1709) | Selenium tests can wait for network responses over WebDriver BiDi, as Playwright tests do | Dec 15, 2026 · 4:56 AM |
| [#2047](https://github.com/mozarkai/optics-framework/pull/2047) | Decision models core, first used to clean up recordings | Dec 15, 2026 · 4:55 AM |
| [#2132](https://github.com/mozarkai/optics-framework/pull/2132) | Dry runs warn when an API's `max_ms` is not below its request timeout | Dec 15, 2026 · 4:54 AM |
| [#1815](https://github.com/mozarkai/optics-framework/pull/1815) | A prompt answer typed through MCP, `optics live` or the builder is recorded as a secret | Dec 15, 2026 · 4:51 AM |
| [#1922](https://github.com/mozarkai/optics-framework/pull/1922) | Lease Selenium sessions from a provider's WebDriver hub, like Appium devices | Dec 15, 2026 · 4:48 AM |
| [#2053](https://github.com/mozarkai/optics-framework/pull/2053) | Dry runs fail a Condition every run fails and warn about targets only a branch reaches (a bug I found) | Dec 15, 2026 · 4:46 AM |
| [#1615](https://github.com/mozarkai/optics-framework/pull/1615) | Go Back from another site works in a Playwright tab and the Chrome driver instead of closing the tab | Dec 15, 2026 · 4:43 AM |
| [#2050](https://github.com/mozarkai/optics-framework/pull/2050) | Dry runs accept a name a skipped step may define inside an element value | Dec 15, 2026 · 4:41 AM |
| [#1920](https://github.com/mozarkai/optics-framework/pull/1920) | A workspace stream's snapshot waits for a running keyword | Dec 15, 2026 · 4:40 AM |
| [#1817](https://github.com/mozarkai/optics-framework/pull/1817) | Dry runs refuse every Run Loop the real run refuses, with the same error | Dec 15, 2026 · 4:38 AM |
| [#2052](https://github.com/mozarkai/optics-framework/pull/2052) | Dry runs catch an undefined name in an API's endpoint, headers or body (a bug I found) | Dec 15, 2026 · 4:36 AM |
| [#1947](https://github.com/mozarkai/optics-framework/pull/1947) | `optics serve --workers` drains every worker and adds up their metrics | Dec 15, 2026 · 4:33 AM |
| [#1812](https://github.com/mozarkai/optics-framework/pull/1812) | Every DOM visibility check clips an element only by the ancestors that contain it, across web, phone and TV | Dec 15, 2026 · 4:32 AM |
| [#2051](https://github.com/mozarkai/optics-framework/pull/2051) | Dry runs catch a misspelled name inside an Evaluate, Read Data or Condition (a bug I found) | Dec 15, 2026 · 4:29 AM |
| [#2049](https://github.com/mozarkai/optics-framework/pull/2049) | Dry runs refuse `store_as` on a keyword that returns nothing | Dec 15, 2026 · 4:25 AM |
| [#1944](https://github.com/mozarkai/optics-framework/pull/1944) | Docker health checks on the API containers' `/readyz`, with the probes documented | Dec 15, 2026 · 4:24 AM |
| [#1608](https://github.com/mozarkai/optics-framework/pull/1608) | HTTP MCP gets health probes, graceful drain and metrics | Dec 15, 2026 · 4:22 AM |
| [#1809](https://github.com/mozarkai/optics-framework/pull/1809) | Dry runs accept a name that a Condition branch sets, as the real run does | Dec 15, 2026 · 4:22 AM |
| [#1952](https://github.com/mozarkai/optics-framework/pull/1952) | A clean drain no longer ends with a false uvicorn error (a bug I found) | Dec 15, 2026 · 4:20 AM |
| [#1942](https://github.com/mozarkai/optics-framework/pull/1942) | The TLS test's certificates pass Python 3.13's stricter checks (a bug I found) | Dec 15, 2026 · 4:15 AM |
| [#1951](https://github.com/mozarkai/optics-framework/pull/1951) | `optics serve --workers` writes each log line once instead of three times (a bug I found) | Dec 15, 2026 · 4:15 AM |
| [#1587](https://github.com/mozarkai/optics-framework/pull/1587) | Server-sent events reach Wait For Response: each streamed event can be matched and checked like a normal response (closes [#1460](https://github.com/mozarkai/optics-framework/issues/1460), assigned to me by the maintainer) | Dec 14, 2026 · 4:37 PM |
| [#1613](https://github.com/mozarkai/optics-framework/pull/1613) | A secret's `@:` prefix no longer leaks into browser prompts or test reports (fixes my own bug report [#1611](https://github.com/mozarkai/optics-framework/issues/1611)) | Dec 7, 2026 · 4:58 AM |
| [#883](https://github.com/mozarkai/optics-framework/pull/883) | Wait For Response: tests can check the API response behind a click, not just the screen | Dec 5, 2026 · 8:08 AM |



**Closed:** [#1923](https://github.com/mozarkai/optics-framework/pull/1923) was folded into the merged [#1812](https://github.com/mozarkai/optics-framework/pull/1812); [#2024](https://github.com/mozarkai/optics-framework/pull/2024) was closed with a maintainer write-up that turned it into [#2216](https://github.com/mozarkai/optics-framework/issues/2216), with my test as the acceptance test. I withdrew [#1916](https://github.com/mozarkai/optics-framework/pull/1916) and [#1921](https://github.com/mozarkai/optics-framework/pull/1921) because earlier PRs fixed the same issues ([#1853](https://github.com/mozarkai/optics-framework/pull/1853), [#1846](https://github.com/mozarkai/optics-framework/pull/1846)).

</details>

<details>
<summary><b>21 in review</b> &nbsp;·&nbsp; full list</summary>

**A response is claimed even when the page leaves**: Wait For Response no longer misses a response when the page navigates away before reading it [#2540](https://github.com/mozarkai/optics-framework/pull/2540) (fixes my own issue [#2539](https://github.com/mozarkai/optics-framework/issues/2539)) · **Requests from a new tab on Playwright**: Wait For Response now sees what a new tab requests while it is still opening [#2542](https://github.com/mozarkai/optics-framework/pull/2542) (fixes my own issue [#2541](https://github.com/mozarkai/optics-framework/issues/2541)) · **New keyword, Get Network Calls**: lists the calls a page made since the last action [#2544](https://github.com/mozarkai/optics-framework/pull/2544) (for my issue [#2543](https://github.com/mozarkai/optics-framework/issues/2543)) · **Lowercase methods**: Wait For Response now matches a request sent as `patch` or `get`, not only `PATCH` [#2518](https://github.com/mozarkai/optics-framework/pull/2518) (fixes my own issue [#2517](https://github.com/mozarkai/optics-framework/issues/2517)) · **A script runs once**: `Execute Script` on Playwright no longer sends a POST twice and passes with `None` when the reply mentions a `return`; it now reports the script's own error [#2490](https://github.com/mozarkai/optics-framework/pull/2490) (fixes my own issue [#2480](https://github.com/mozarkai/optics-framework/issues/2480)) · **Launch around a stuck iframe**: on Playwright with an existing browser, `Launch App` no longer waits on a chat, ad or payment widget that has stopped answering; it goes on with a warning and the run ends normally [#2470](https://github.com/mozarkai/optics-framework/pull/2470) (fixes my own issue [#2468](https://github.com/mozarkai/optics-framework/issues/2468)) · **Keep the window Switch Window chose**: a slow new tab no longer takes the run over after `Switch Window` [#2471](https://github.com/mozarkai/optics-framework/pull/2471) (fixes my own issue [#2469](https://github.com/mozarkai/optics-framework/issues/2469)) · **Repeated response headers on Selenium**: Wait For Response on Chrome and Edge now joins a header the server sends twice, as the browser does, instead of returning "a\nb" [#2466](https://github.com/mozarkai/optics-framework/pull/2466) (fixes my own issue [#2464](https://github.com/mozarkai/optics-framework/issues/2464)) · **A popup that closes itself no longer ends the run**: on the chrome driver with response capture, the run carries on in the page that opened the popup [#2467](https://github.com/mozarkai/optics-framework/pull/2467) (fixes my own issue [#2465](https://github.com/mozarkai/optics-framework/issues/2465)) · **Dry run refuses a Wait For Response that every run refuses**: bad status, method, condition, JSONPath or timeout now fail at `optics dry_run`, not mid-run [#2423](https://github.com/mozarkai/optics-framework/pull/2423) (closes my own issue [#2416](https://github.com/mozarkai/optics-framework/issues/2416)) · **MCP sessions read a project's API files on start**: a local MCP session now loads the project's APIs [#2424](https://github.com/mozarkai/optics-framework/pull/2424) (part of [#2317](https://github.com/mozarkai/optics-framework/issues/2317)) · **Delete and HEAD checks on the default driver**: Wait For Response now sees a fetch answered 204, 205, 304 or HEAD on Playwright with Chromium, which it used to drop [#2415](https://github.com/mozarkai/optics-framework/pull/2415) (fixes my own issue [#2410](https://github.com/mozarkai/optics-framework/issues/2410)) · **Wait For Response with no setup on every entry point**: `optics execute`, generated pytest and Robot suites, `optics live`, MCP and `optics doctor`, on Android (Appium) and web (Selenium) [#2241](https://github.com/mozarkai/optics-framework/pull/2241) (parts 1–4 of [#2190](https://github.com/mozarkai/optics-framework/issues/2190)) · **Lease browsers from a team's own Selenium Grid 4**: a device starts only when a Grid node has a free slot that fits it, matched by the Grid's own rules [#2242](https://github.com/mozarkai/optics-framework/pull/2242) (part 1 of [#2211](https://github.com/mozarkai/optics-framework/issues/2211)) · **Server-sent events in pages already open when Optics attaches**: an Electron app's first window and joined tabs, no reload needed [#2274](https://github.com/mozarkai/optics-framework/pull/2274) (part 2 of [#2194](https://github.com/mozarkai/optics-framework/issues/2194)) · server-sent events on Android through Appium [#2228](https://github.com/mozarkai/optics-framework/pull/2228) (part of [#2194](https://github.com/mozarkai/optics-framework/issues/2194)) · Windows `optics serve` sessions stop in about 2 s instead of 45 s [#2227](https://github.com/mozarkai/optics-framework/pull/2227) (closes [#2178](https://github.com/mozarkai/optics-framework/issues/2178)) · follow-up fixing four review findings on my merged #2132 [#2229](https://github.com/mozarkai/optics-framework/pull/2229) · `optics dry_run --on` fails a leased device entry that `execute` would refuse [#2234](https://github.com/mozarkai/optics-framework/pull/2234) (part of [#2211](https://github.com/mozarkai/optics-framework/issues/2211)) · a TV's page source hides what a clipping box or transparency hides, matching Assert Visibility [#2235](https://github.com/mozarkai/optics-framework/pull/2235) (approved by a MOZARK reviewer, Dec 24) (part of [#2215](https://github.com/mozarkai/optics-framework/issues/2215)) · Selenium network capture hardening: no leftovers after a failed attach, frame requests reach the right window [#2240](https://github.com/mozarkai/optics-framework/pull/2240) (part of [#2218](https://github.com/mozarkai/optics-framework/issues/2218))

</details>

**Next:** [#2190](https://github.com/mozarkai/optics-framework/issues/2190), another follow-up the maintainer opened on my merged work

#### Other companies

<details>
<summary><b>Akon Labs · GitNexus (YC S26)</b> &nbsp;·&nbsp; 5 merged, 3 in review</summary>

**Merged** (times in IST)

| Pull request | What it does | Merged |
|---|---|---|
| [#4896](https://github.com/abhigyanpatwari/GitNexus/pull/4896) | Django routes with an empty path (`path('', ...)`) are indexed instead of skipped | Dec 30, 2026 · 7:25 PM |
| [#4180](https://github.com/abhigyanpatwari/GitNexus/pull/4180) | Semantic search now warns when it skips the exact scan, instead of returning partial results silently | Dec 9, 2026 · 3:30 AM |
| [#4179](https://github.com/abhigyanpatwari/GitNexus/pull/4179) | Large graph downloads no longer fail at a fixed 120 s; they time out only when the stream goes idle. Closed [#4497](https://github.com/abhigyanpatwari/GitNexus/issues/4497); part of [#705](https://github.com/abhigyanpatwari/GitNexus/issues/705) | Dec 8, 2026 · 11:23 PM |
| [#4473](https://github.com/abhigyanpatwari/GitNexus/pull/4473) | `analyze` no longer hangs on large Java repos. The reporter confirmed it on 5 production codebases: **34+ hours down to about 5 minutes** | Dec 5, 2026 · 9:20 PM |
| [#4440](https://github.com/abhigyanpatwari/GitNexus/pull/4440) | Made a flaky CI test deterministic | Dec 4, 2026 · 8:21 PM |

**In review:** [#4948](https://github.com/abhigyanpatwari/GitNexus/pull/4948) the `proxy.ts` file of Next.js 16 is linked to its routes, like `middleware.ts` · [#4898](https://github.com/abhigyanpatwari/GitNexus/pull/4898) Go calls made through an embedded struct field resolve · [#4470](https://github.com/abhigyanpatwari/GitNexus/pull/4470) progress reports and a named timeout for long Move builds

**Folded into the maintainer's combined PR [#5053](https://github.com/abhigyanpatwari/GitNexus/pull/5053)** (Jan 2, 2027), which carries these commits and credits them: [#4897](https://github.com/abhigyanpatwari/GitNexus/pull/4897) · [#4839](https://github.com/abhigyanpatwari/GitNexus/pull/4839) · [#4840](https://github.com/abhigyanpatwari/GitNexus/pull/4840) · [#4841](https://github.com/abhigyanpatwari/GitNexus/pull/4841)

</details>

<details>
<summary><b>SigNoz (YC W21)</b> &nbsp;·&nbsp; 2 in review</summary>

**In review:** [#13873](https://github.com/SigNoz/signoz/pull/13873) alert links that filter on the keys behind aliased labels · [#13889](https://github.com/SigNoz/signoz/pull/13889) shows the number of matching logs next to the chart toggle

**Closed:** [#503](https://github.com/SigNoz/signoz-mcp-server/pull/503) the MCP server runs without an API key against a SigNoz that impersonates; closed on Dec 26, 2026 when the maintainers closed every open PR in signoz-mcp-server, their own included

</details>

<details>
<summary><b>OpenWork (YC S26)</b> &nbsp;·&nbsp; 7 in review</summary>

**In review:** [#8790](https://github.com/different-ai/openwork/pull/8790) Word and PowerPoint text is read with words kept whole · [#8795](https://github.com/different-ai/openwork/pull/8795) spreadsheets with empty shared strings are read correctly · [#8798](https://github.com/different-ai/openwork/pull/8798) a quote inside a CSV cell no longer drops the rows after it · [#8222](https://github.com/different-ai/openwork/pull/8222) new sessions start on the calling session's model · [#8682](https://github.com/different-ai/openwork/pull/8682) a `SKILL.md` saved with a byte order mark is listed · [#8683](https://github.com/different-ai/openwork/pull/8683) importing connections keeps disabled ones off · [#8684](https://github.com/different-ai/openwork/pull/8684) a Claude Code import keeps the results of parallel tool calls

**Closed:** [#8132](https://github.com/different-ai/openwork/pull/8132) sign in to remote MCP apps through the v2 chat engine; I closed it after the maintainers' [#8517](https://github.com/different-ai/openwork/pull/8517) shipped the same fix, and checked my sign-in scenarios pass on it

</details>

<details>
<summary><b>Pangolin (YC S25)</b> &nbsp;·&nbsp; 2 merged, 7 in review</summary>

**In review:** [pangolin #4437](https://github.com/fosrl/pangolin/pull/4437) error pages show the current theme mode (for [#4434](https://github.com/fosrl/pangolin/issues/4434)) · [olm #242](https://github.com/fosrl/olm/pull/242) the UDP socket is no longer pinned when the exit node is routed elsewhere, the cause of the tunnel breaking behind Cloudflare WARP (for [#239](https://github.com/fosrl/olm/issues/239)) · [olm #238](https://github.com/fosrl/olm/pull/238) `--tunnel-dns` works in the olm binary · [newt #530](https://github.com/fosrl/newt/pull/530) `--tls-client-ca` works without a client certificate· [cli #228](https://github.com/fosrl/cli/pull/228) an error status with an empty body is reported as an error · [olm #236](https://github.com/fosrl/olm/pull/236) `--disable-relay` stops sending relay requests (for [#235](https://github.com/fosrl/olm/issues/235)) · [newt #525](https://github.com/fosrl/newt/pull/525) a config sync keeps IPv6 targets

**Merged:** [cli #217](https://github.com/fosrl/cli/pull/217) a non-JSON reply (an HTML 404 or 502 from a proxy) now names the HTTP status instead of "failed to unmarshal response"; the maintainer assigned me the issue ([#194](https://github.com/fosrl/cli/issues/194)), then approved and merged it (Dec 16, 2026 · 8:05 PM IST) · [gerbil #151](https://github.com/fosrl/gerbil/pull/151) relaying recovers after a destination restarts (Dec 31, 2026 · 9:11 PM IST)

**Closed:** [gerbil #154](https://github.com/fosrl/gerbil/pull/154) closed by the maintainer without merging (Dec 31, 2026) · [newt #511](https://github.com/fosrl/newt/pull/511) checked a malformed server key once, before teardown, reworked twice with the issue's reporter in review; the maintainer had already fixed [#507](https://github.com/fosrl/newt/issues/507) locally and pushed his own commit, thanking me for the PR

</details>

<details>
<summary><b>PostHog (YC W20)</b> &nbsp;·&nbsp; 1 in review</summary>

**In review:** [#150398](https://github.com/PostHog/posthog/pull/150398) broadcast test emails honor the "track opens/clicks" settings (opened Dec 11, 2026 · 12:39 PM)

</details>

<details>
<summary><b>Oh My OpenAgent by Sisyphus Labs (YC W27)</b> &nbsp;·&nbsp; 5 merged, 4 in review</summary>

**In review:** [#18069](https://github.com/code-yeongyu/oh-my-openagent/pull/18069) rule globs with braces like `*.{ts,tsx}` apply · [#18070](https://github.com/code-yeongyu/oh-my-openagent/pull/18070) the comment-checker hook no longer crashes when the checker exits early · [#18071](https://github.com/code-yeongyu/oh-my-openagent/pull/18071) glob lists with unindented dashes are read · [#18304](https://github.com/code-yeongyu/oh-my-openagent/pull/18304) hook output keeps Korean, Hindi and emoji characters split across two chunks (for my issue [#18303](https://github.com/code-yeongyu/oh-my-openagent/issues/18303))

**Merged:** [#18190](https://github.com/code-yeongyu/oh-my-openagent/pull/18190) a fallback model's `:max` level is read (Dec 30, 2026 · 8:00 AM) · [#18193](https://github.com/code-yeongyu/oh-my-openagent/pull/18193) a one-line hashline replacement is written as it was sent (Dec 30, 2026 · 5:23 AM) · [#18188](https://github.com/code-yeongyu/oh-my-openagent/pull/18188) a one-line edit inside a replaced range is refused instead of corrupting the file (Dec 30, 2026 · 3:51 AM) · [#16535](https://github.com/code-yeongyu/oh-my-openagent/pull/16535) add and remove repository collaborators from the GitHub skill, merged by the maintainer (Dec 13, 2026 · 2:38 PM) · [#16545](https://github.com/code-yeongyu/oh-my-openagent/pull/16545) stop the gh CLI reminder firing on commands the skill leaves to gh: both of my commits landed on dev, under my name, through the maintainers' [#17531](https://github.com/code-yeongyu/oh-my-openagent/pull/17531) (Dec 21, 2026 · 12:48 PM)

</details>

<details>
<summary><b>Better Auth</b> &nbsp;·&nbsp; 4 in review</summary>

**In review:** [#13580](https://github.com/better-auth/better-auth/pull/13580) SSO now reports a redirect from an OIDC endpoint as `oidc_endpoint_redirect` on runtimes that return an opaque redirect (status 0, no `Location`), for discovery, token, UserInfo and JWKS; part of [#12914](https://github.com/better-auth/better-auth/issues/12914) · [#13663](https://github.com/better-auth/better-auth/pull/13663) the session shows a verified email right after the verify link · [#13664](https://github.com/better-auth/better-auth/pull/13664) the session shows the new phone number after a change · [#13665](https://github.com/better-auth/better-auth/pull/13665) Railway login passes the documented `prompt` option

</details>

<details>
<summary><b>microsandbox</b> &nbsp;·&nbsp; 7 in review</summary>

Local-first microVM runtime in Rust.

**In review:** [#2543](https://github.com/superradcompany/microsandbox/pull/2543) the Python SDK's `TlsConfig` can turn QUIC blocking off · [#2545](https://github.com/superradcompany/microsandbox/pull/2545) the Python SDK's `Network` accepts `trust_host_cas` · [#2547](https://github.com/superradcompany/microsandbox/pull/2547) the Node SDK passes termination signals from the CLI to `msb` · [#2479](https://github.com/superradcompany/microsandbox/pull/2479) `--net-rule` domain targets now accept `*` and `?` inside a label, such as `api-*.example.com`, closing [#2444](https://github.com/superradcompany/microsandbox/issues/2444) · [#2521](https://github.com/superradcompany/microsandbox/pull/2521) `msb load` keeps the image name of a BuildKit archive · [#2522](https://github.com/superradcompany/microsandbox/pull/2522) DNS over TCP recovers after the resolver closes an idle connection · [#2523](https://github.com/superradcompany/microsandbox/pull/2523) images with a hard link to a symlink load

</details>

<details>
<summary><b>Infisical (YC W23)</b> &nbsp;·&nbsp; 1 in review</summary>

**In review:** [#47](https://github.com/Infisical/infisical-mcp-server/pull/47) the MCP server now sends `INFISICAL_CUSTOM_HEADERS` with every request, in the CLI's format, so a self-hosted Infisical behind Cloudflare Access works; checked against the CLI's parser on 200,000 random inputs. Closes [#46](https://github.com/Infisical/infisical-mcp-server/issues/46)

</details>

<details>
<summary><b>Payload (YC S22)</b> &nbsp;·&nbsp; 6 in progress</summary>

**In progress:** [#20844](https://github.com/payloadcms/payload/pull/20844) and [#20846](https://github.com/payloadcms/payload/pull/20846) conditions next to a top-level or/and are kept in query presets and list filters · [#20849](https://github.com/payloadcms/payload/pull/20849) CSV import keeps text that starts with +, -, = or @ unchanged · [#20431](https://github.com/payloadcms/payload/pull/20431) the mobile nav close button gets an accessible name and a visible focus ring (opened Dec 11, 2026 · 11:23 AM) · [#20785](https://github.com/payloadcms/payload/pull/20785) (main) and [#20786](https://github.com/payloadcms/payload/pull/20786) (3.x) empty optional email fields are accepted with username login

</details>

<details>
<summary><b>Reflex (YC W23)</b> &nbsp;·&nbsp; 6 in review</summary>

**In review:** [#8584](https://github.com/reflex-dev/reflex/pull/8584) every hosting `apps` command uses `--app-name` over the app ID in `cloud.yml` · [#8586](https://github.com/reflex-dev/reflex/pull/8586) deploy goes to the app named with `--app-name` · [#8588](https://github.com/reflex-dev/reflex/pull/8588) deploy uses the machine counts `cloud.yml` sets for each region · [#8557](https://github.com/reflex-dev/reflex/pull/8557) `rx.data_editor` handles empty number, text and date cells (for my issue [#8555](https://github.com/reflex-dev/reflex/issues/8555)) · [#8558](https://github.com/reflex-dev/reflex/pull/8558) upload links work for file names with `#`, `?` or `%` (for my issue [#8556](https://github.com/reflex-dev/reflex/issues/8556)) · [#8601](https://github.com/reflex-dev/reflex/pull/8601) `reflex cloud apps scale --scale-type` scales to the size and regions in `cloud.yml` (for my issue [#8600](https://github.com/reflex-dev/reflex/issues/8600))

</details>

<details>
<summary><b>DeepEval by Confident AI (YC W25)</b> &nbsp;·&nbsp; 5 in review</summary>

**In review:** [#4473](https://github.com/confident-ai/deepeval/pull/4473) the red team report prints attacks and replies literally · [#4475](https://github.com/confident-ai/deepeval/pull/4475) a classifier keeps its label when a review fails, on any provider · [#4477](https://github.com/confident-ai/deepeval/pull/4477) `reuse_simulated_test_cases` replays each risk category's own attacks · [#4401](https://github.com/confident-ai/deepeval/pull/4401) `link-ci` on Windows writes forward-slash test paths into the workflow · [#4402](https://github.com/confident-ai/deepeval/pull/4402) `link-ci` on Windows reads a workflow with emoji

</details>

<details>
<summary><b>LanceDB (YC W22)</b> &nbsp;·&nbsp; 4 in review</summary>

**In review:** [#7709](https://github.com/lancedb/lancedb/pull/7709) the Node client's `createTable` infers lists of objects · [#7711](https://github.com/lancedb/lancedb/pull/7711) Python's `Table.update` accepts expressions as values · [#7713](https://github.com/lancedb/lancedb/pull/7713) compiled regular expressions are captured as Function globals · [#7645](https://github.com/lancedb/lancedb/pull/7645) the Node client refreshes its login token when `expiresIn` comes back as a numeric string (for my issue [#7644](https://github.com/lancedb/lancedb/issues/7644))

</details>

<details>
<summary><b>Ollama (YC W21)</b> &nbsp;·&nbsp; 3 in review</summary>

**In review:** [#21067](https://github.com/ollama/ollama/pull/21067) `ollama run -x` copies non-English text correctly on Windows · [#21068](https://github.com/ollama/ollama/pull/21068) code that contains code blocks is shown correctly · [#21069](https://github.com/ollama/ollama/pull/21069) the prompt moves over whole characters, emoji and flags included

</details>

<details>
<summary><b>Supabase (YC S20)</b> &nbsp;·&nbsp; 3 in review</summary>

**In review:** [#56084](https://github.com/supabase/supabase/pull/56084) a replaced column default is dropped before the column type changes · [#56087](https://github.com/supabase/supabase/pull/56087) Studio keeps the cast of an edited default out of the value · [#56089](https://github.com/supabase/supabase/pull/56089) view names are quoted in entity definitions

</details>

<details>
<summary><b>Apache Hamilton by DAGWorks (YC W23)</b> &nbsp;·&nbsp; 2 in review, both approved</summary>

**In review:** [#1950](https://github.com/apache/hamilton/pull/1950) `pipe_input` and `pipe_output` give each step the right values when names or sources repeat (for my issue [#1949](https://github.com/apache/hamilton/issues/1949)) · [#1952](https://github.com/apache/hamilton/pull/1952) `FunctionInputOutputTypeChecker` keeps the real error of a failing node (for my issue [#1951](https://github.com/apache/hamilton/issues/1951))

</details>

<details>
<summary><b>assistant-ui (YC W25)</b> &nbsp;·&nbsp; 2 in review</summary>

**In review:** [#12076](https://github.com/assistant-ui/assistant-ui/pull/12076) the CLI installs components under Yarn Classic · [#12077](https://github.com/assistant-ui/assistant-ui/pull/12077) the CLI's codemods handle large Windows projects

</details>

<details>
<summary><b>HarnessRouter (YC S23)</b> &nbsp;·&nbsp; 2 merged</summary>

**Merged** (both Dec 31, 2026 · 8:39 PM IST, released in v0.47.24)**:** [#1107](https://github.com/HarnessRouter/harnessrouter/pull/1107) the gateway returns a Postgres array in a query's answer as a list · [#1108](https://github.com/HarnessRouter/harnessrouter/pull/1108) the gateway refuses a workspace file whose `content_b64` is not base64

</details>

<details>
<summary><b>ktx by Kaelio (YC X25)</b> &nbsp;·&nbsp; 2 merged</summary>

**Merged:** [#554](https://github.com/Kaelio/ktx/pull/554) `ktx ingest` finds changed source files in folders on Windows (for my issue [#552](https://github.com/Kaelio/ktx/issues/552); Jan 1, 2027 · 12:24 AM IST) · [#556](https://github.com/Kaelio/ktx/pull/556) dbt refs with a project or a version, like `ref('platform', 'dim_customers')`, resolve to the right table (for my issue [#553](https://github.com/Kaelio/ktx/issues/553); Jan 1, 2027 · 12:36 AM IST)

</details>

<details>
<summary><b>c15t by Inth (YC X26)</b> &nbsp;·&nbsp; 2 in review</summary>

**In review:** [#1771](https://github.com/c15t/c15t/pull/1771) `/init` still answers when the vendor list cache is down (for my issue [#1769](https://github.com/c15t/c15t/issues/1769)) · [#1772](https://github.com/c15t/c15t/pull/1772) the packages build on Windows (for my issue [#1770](https://github.com/c15t/c15t/issues/1770))

</details>

<details>
<summary><b>Rowboat by Rowboat Labs (YC S24)</b> &nbsp;·&nbsp; 2 in review</summary>

**In review:** [#1947](https://github.com/rowboatlabs/rowboat/pull/1947) editing a CSV file keeps untouched cells as written, instead of turning them into dates · [#1948](https://github.com/rowboatlabs/rowboat/pull/1948) a meeting moved after its reminder gets a new reminder

</details>

<details>
<summary><b>0security by 0.security (YC F26)</b> &nbsp;·&nbsp; 1 merged, 1 in review</summary>

**Merged:** [#1757](https://github.com/0sec-labs/0security/pull/1757) curl imports read grouped short options like `-sX PUT` the way curl does (Jan 2, 2027 · 2:37 PM IST)

**In review:** [#1777](https://github.com/0sec-labs/0security/pull/1777) folders named `Icon` are no longer skipped because of the macOS `Icon\r` rule in `.gitignore`

</details>

<details>
<summary><b>Issues waiting on maintainers</b> &nbsp;·&nbsp; React Email by Resend, OpenLLMetry by Traceloop</summary>

Fixes ready, waiting for the maintainers per their contributing rules: React Email [#4053](https://github.com/resend/react-email/issues/4053) one broken email stops `email dev` from starting · [#4054](https://github.com/resend/react-email/issues/4054) `border-x`/`border-y` produce CSS Gmail and Outlook ignore · [#4055](https://github.com/resend/react-email/issues/4055) hot reload stops after a component is recreated · OpenLLMetry [#5012](https://github.com/traceloop/openllmetry/issues/5012) Cohere v2 streaming crashes the caller's loop in event mode

</details>

### Cortexcn

A UI library I design and build, listed in the official [shadcn/ui directory](https://ui.shadcn.com/docs/directory). Every template and kit is a Next.js 16 project the buyer owns. The newest ones, from December, are each designed around one real kind of product:

| Template | Built for | The design idea | |
|---|---|---|---|
| [Switchgrass](https://switchgrass.cortexcn.dev) | Software that finds land where the power grid has room | An engraved landscape that lights up the parcels you could build on | [details](https://ui.cortexcn.dev/templates/switchgrass) |
| [Counterfoil](https://counterfoil.cortexcn.dev) | Software that answers quote requests and follows them up | A quote ticket whose stub tears off as it is sent | [details](https://ui.cortexcn.dev/templates/counterfoil) |
| [Shiplap](https://shiplap.cortexcn.dev) | Software that checks building plans before they go to the city | A floor plan whose review comments get answered until it is stamped | [details](https://ui.cortexcn.dev/templates/shiplap) |
| [Windowseat](https://windowseat.cortexcn.dev) | Software that takes the paperwork off senior living homes | Museum paintings and window light that follows the visitor's time of day | [details](https://ui.cortexcn.dev/templates/windowseat) |
| [Shimstock](https://shimstock.cortexcn.dev) | Teams that build hardware | A drone that assembles itself as you scroll | [details](https://ui.cortexcn.dev/templates/shimstock) |
| [Pennyweight](https://pennyweight.cortexcn.dev) | Company spending where people and AI agents both have cards | A balance scale that weighs each purchase | [details](https://ui.cortexcn.dev/templates/pennyweight) |
| [Makegood](https://makegood.cortexcn.dev) | An AI agent that wins back denied health insurance claims | A claim slip that turns from Denied to Paid | [details](https://ui.cortexcn.dev/templates/makegood) |
| [Plumbline](https://plumbline.cortexcn.dev) | Tracking what AI agent runs cost and whether they finished | Its dashboard drawn live in the hero | [details](https://ui.cortexcn.dev/templates/plumbline) |
| [Holdfast](https://holdfast.cortexcn.dev) | An AI security product | A lamp board and a walk through the console | [details](https://ui.cortexcn.dev/templates/holdfast) |
| [Quayside](https://quayside.cortexcn.dev) | AI agents that run a freight back office | Brush artwork painted live in the browser | [details](https://ui.cortexcn.dev/templates/quayside) |
| [Crumbtrail](https://crumbtrail.cortexcn.dev) | A company memory product | One home page in three styles: warm, neubrutalist, minimal | [details](https://ui.cortexcn.dev/templates/crumbtrail) |

<details>
<summary><b>9 dashboard kits</b></summary>

| Kit | What it is | |
|---|---|---|
| [Pennyweight Dashboard](https://pennyweight-dashboard.cortexcn.dev) | Company spending for people and AI agents: every agent has its own card, owner, budget and freeze switch | [details](https://ui.cortexcn.dev/templates/pennyweight-dashboard) |
| [Ringwise](https://ui.cortexcn.dev/previews/ringwise) | Voice AI agents: live calls, transcripts, campaigns and the outcome of every call | [details](https://ui.cortexcn.dev/templates/ringwise) |
| [Bourse](https://ui.cortexcn.dev/previews/trading-dashboard-kit) | Trading: live candlesticks, order book, depth chart, heatmap and screener | [details](https://ui.cortexcn.dev/templates/trading-dashboard-kit) |
| [Heardline](https://ui.cortexcn.dev/previews/heardline) | Care quality for therapy practices: did every client feel heard, and who follows up | [details](https://ui.cortexcn.dev/templates/heardline) |
| [Tansy](https://ui.cortexcn.dev/previews/tansy) | Personal finance with an assistant that answers from the numbers | [details](https://ui.cortexcn.dev/templates/tansy) |
| [Florin](https://ui.cortexcn.dev/previews/florin) | Invoicing and payments: invoices, estimates, payment links and payouts | [details](https://ui.cortexcn.dev/templates/florin) |
| [Quire](https://ui.cortexcn.dev/templates/quire) | A docs workspace: collections, review dates, releases | [details](https://ui.cortexcn.dev/templates/quire) |
| [Muster](https://ui.cortexcn.dev/templates/people-dashboard-kit) | People ops for startup teams: check-ins, time off, onboarding | [details](https://ui.cortexcn.dev/templates/people-dashboard-kit) |
| [Project](https://ui.cortexcn.dev/templates/project-dashboard-kit) | Deadline forecasts, kanban, timeline and team workload | [details](https://ui.cortexcn.dev/templates/project-dashboard-kit) |

</details>

<details>
<summary><b>Earlier templates</b></summary>

[Shipkin](https://ui.cortexcn.dev/templates/shipkin) · [AI Infra](https://ui.cortexcn.dev/templates/ai-infra) · [Data Checks](https://ui.cortexcn.dev/templates/data-checks) · [Team Workspace](https://ui.cortexcn.dev/templates/team-workspace) · [Simplistic SaaS](https://ui.cortexcn.dev/templates/simplistic-saas) · [Portfolio](https://ui.cortexcn.dev/templates/portfolio) (free)

</details>

### Products

| Product | In simple terms | Status |
|---|---|---|
| **Utsushi (写し)** | An AI twin of a manager that the manager tests and approves before employees use it. Built around a real workplace problem from a company in Japan. Python, TypeScript (Turborepo), Claude, AWS | In progress |
| **Cortexcn** | Ready-made UI components and dashboard kits for developers, listed in the official shadcn/ui directory | [ui.cortexcn.dev](https://ui.cortexcn.dev) |
| **Invar** | Upgrades your code to a new AI SDK version and opens a pull request only when it can prove nothing broke | Pre-launch |
| **SuperKalam 180** | Reads a handwritten 3-hour UPSC paper and shows where the student starts losing marks | [Live demo](https://superkalam180.syedmoinuddin.com) |
| **Data Hall Planner** | Describe a data-center room in plain words and AI lays out the servers, checking power and cooling | [Live demo](https://archilabs.syedmoinuddin.com) |

### Stack

| Area | Tools |
|---|---|
| **Languages** | TypeScript · JavaScript · Python · Go · SQL · Rust |
| **UI/UX** | Product and UI design · design systems · shadcn/ui registries · Motion animations · light and dark themes |
| **Frontend** | React · Next.js · React Native (Expo) · Tailwind CSS · shadcn/ui · Recharts |
| **Backend** | Node.js · Express · Hono · FastAPI · REST and streaming APIs |
| **Data** | PostgreSQL · pgvector · MongoDB · Redis · Kafka · Supabase · Strapi |
| **AI** | AI agents · multi-step agent workflows · MCP servers · RAG · LLM-as-judge evals · LangChain · LangGraph · Langfuse · Vercel AI SDK · Google GenAI SDK |
| **Voice & media AI** | Voice agents (OpenAI realtime voice) · AI video pipeline (Claude, Gemini, ElevenLabs) |
| **Models** | Claude · OpenAI · Gemini · Groq · OpenRouter · Ollama (local) |
| **Testing** | Playwright · Selenium (WebDriver BiDi) · Pytest · Jest · Vitest · mutation testing · CI/CD |
| **Infra** | AWS (EC2, ECS, S3, Lambda) · Docker · Cloudflare (Workers, Containers) · Vercel · GitHub Actions · Turborepo |
| **Workflow** | Claude Code · Cursor · Codex · custom AI rules and skills |

<details>
<summary>Live counts</summary>

<p>
<img src="https://img.shields.io/github/issues-search?query=is%3Apr%20author%3ASyedMoin-lab%20-user%3ASyedMoin-lab%20-user%3ACortexcn&label=open%20source%20PRs&style=flat-square&color=30363D&labelColor=0D1117" alt="Open source PRs" />
<img src="https://img.shields.io/github/issues-search?query=is%3Apr%20is%3Amerged%20author%3ASyedMoin-lab%20-user%3ASyedMoin-lab%20-user%3ACortexcn&label=merged&style=flat-square&color=30363D&labelColor=0D1117" alt="Merged PRs" />
<img src="https://img.shields.io/github/issues-search?query=is%3Apr%20is%3Aopen%20draft%3Afalse%20author%3ASyedMoin-lab%20-user%3ASyedMoin-lab%20-user%3ACortexcn&label=in%20review&style=flat-square&color=30363D&labelColor=0D1117" alt="PRs in review" />
<img src="https://img.shields.io/github/issues-search?query=is%3Apr%20is%3Aopen%20draft%3Atrue%20author%3ASyedMoin-lab%20-user%3ASyedMoin-lab%20-user%3ACortexcn&label=in%20progress&style=flat-square&color=30363D&labelColor=0D1117" alt="PRs in progress" />
</p>

**Pull requests by project** (live counts)

| Project | Opened | Merged | In review |
|---|---|---|---|
| [Optics Framework](https://github.com/mozarkai/optics-framework/pulls?q=is%3Apr+author%3ASyedMoin-lab) · MOZARK | <img src="https://img.shields.io/github/issues-search?query=repo%3Amozarkai/optics-framework%20is%3Apr%20author%3ASyedMoin-lab&label=opened&style=flat-square&color=7C3AED&labelColor=1F2937" alt="opened" /> | <img src="https://img.shields.io/github/issues-search?query=repo%3Amozarkai/optics-framework%20is%3Apr%20author%3ASyedMoin-lab%20is%3Amerged&label=merged&style=flat-square&color=16A34A&labelColor=1F2937" alt="merged" /> | <img src="https://img.shields.io/github/issues-search?query=repo%3Amozarkai/optics-framework%20is%3Apr%20author%3ASyedMoin-lab%20is%3Aopen%20draft%3Afalse&label=in%20review&style=flat-square&color=CA8A04&labelColor=1F2937" alt="in review" /> |
| [GitNexus](https://github.com/abhigyanpatwari/GitNexus/pulls?q=is%3Apr+author%3ASyedMoin-lab) · Akon Labs (YC S26) | <img src="https://img.shields.io/github/issues-search?query=repo%3Aabhigyanpatwari/GitNexus%20is%3Apr%20author%3ASyedMoin-lab&label=opened&style=flat-square&color=7C3AED&labelColor=1F2937" alt="opened" /> | <img src="https://img.shields.io/github/issues-search?query=repo%3Aabhigyanpatwari/GitNexus%20is%3Apr%20author%3ASyedMoin-lab%20is%3Amerged&label=merged&style=flat-square&color=16A34A&labelColor=1F2937" alt="merged" /> | <img src="https://img.shields.io/github/issues-search?query=repo%3Aabhigyanpatwari/GitNexus%20is%3Apr%20author%3ASyedMoin-lab%20is%3Aopen%20draft%3Afalse&label=in%20review&style=flat-square&color=CA8A04&labelColor=1F2937" alt="in review" /> |

<p align="center">
<img src="https://streak-stats.demolab.com?user=SyedMoin-lab&theme=dark&hide_border=true&background=0d1117&ring=7C3AED&fire=FACC15&currStreakLabel=FACC15" alt="GitHub streak" />
</p>

</details>
