<!-- Banner: drop the new banner image in here when it's ready -->
<div align="center">

<picture><source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg"><img src="./assets/header-light.svg" alt="Syed Moinuddin, Senior AI Engineer in Bengaluru. AI, full-stack, UI/UX and infra." width="100%"></picture>

<sub><a href="https://syedmoinuddin.com">syedmoinuddin.com</a> &nbsp;/&nbsp; <a href="https://www.linkedin.com/in/syed-moinuddin106/">LinkedIn</a> &nbsp;/&nbsp; <a href="mailto:syedmoinuddin106@gmail.com">Email</a> &nbsp;/&nbsp; <a href="https://ui.cortexcn.dev">Cortexcn</a></sub>

<br><br>

<picture><source media="(prefers-color-scheme: dark)" srcset="./assets/stats-dark.svg"><img src="./assets/stats-light.svg" alt="59 open-source PRs, 32 merged, 8 companies, #3 of 62 on the Optics leaderboard, 25 issues filed, 26 templates and kits" width="100%"></picture>

</div>
<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="./assets/section-do-dark.svg"><img src="./assets/section-do-light.svg" alt="01 What I do" width="100%"></picture>

| Area | Focus |
|---|---|
| **Role** | Senior AI Engineer |
| **AI** | AI agents, RAG, MCP servers, evals and voice agents, from prototype to production |
| **Full-stack** | Next.js and React apps, Node.js and FastAPI services, PostgreSQL and Redis |
| **UI/UX** | Product design, design systems and motion; 17 website templates and 9 dashboard kits on [Cortexcn](https://ui.cortexcn.dev) |
| **Infra** | AWS, Docker, Cloudflare, CI/CD, monitoring and graceful shutdowns |
| **Experience** | 3+ years shipping full-stack AI products, agents and MCP servers |

<details>
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pill-layers-dark.svg"><img src="./assets/pill-layers-light.svg" alt="What I build, layer by layer" align="middle"></picture></summary>

| Layer | What I do | Where to see it |
|---|---|---|
| **Frontend** | React and Next.js apps, dashboards, UI kits | [Cortexcn](https://ui.cortexcn.dev) (listed in the shadcn/ui directory), [Data Hall Planner](https://archilabs.syedmoinuddin.com) |
| **Backend & APIs** | Node.js and FastAPI services, REST and streaming APIs, graceful shutdown | Optics: server-sent events [#1587](https://github.com/mozarkai/optics-framework/pull/1587), HTTP MCP health checks and drain [#1608](https://github.com/mozarkai/optics-framework/pull/1608) |
| **AI** | Agents, RAG, MCP servers, evals | Utsushi, Invar, [SuperKalam 180](https://superkalam180.syedmoinuddin.com) |
| **Testing & QA** | Playwright, Selenium (WebDriver BiDi), pytest, mutation testing | Optics: network checks [#883](https://github.com/mozarkai/optics-framework/pull/883), Selenium capture [#1709](https://github.com/mozarkai/optics-framework/pull/1709) |
| **Performance** | Finding and fixing what makes systems hang or slow down | GitNexus [#4473](https://github.com/abhigyanpatwari/GitNexus/pull/4473): a 34+ hour hang now finishes in about 5 minutes |
| **Infra** | AWS, Docker, CI/CD | Optics Docker health checks [#1944](https://github.com/mozarkai/optics-framework/pull/1944), multi-worker serve [#1947](https://github.com/mozarkai/optics-framework/pull/1947) |

</details>

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="./assets/section-oss-dark.svg"><img src="./assets/section-oss-light.svg" alt="02 Open source" width="100%"></picture>

**I join codebases I've never seen, find what's broken, and ship fixes that maintainers merge.** 59 pull requests across 8 companies so far: **32 merged**.

| Company | Merged | In review | In progress |
|---|:-:|:-:|:-:|
| [MOZARK · Optics Framework](https://github.com/mozarkai/optics-framework) | 25 | 14 | – |
| [Akon Labs · GitNexus](https://github.com/abhigyanpatwari/GitNexus) (YC S26) | 4 | 1 | – |
| [PostHog](https://github.com/PostHog/posthog) (YC W20) | – | 1 | – |
| [Oh My OpenAgent](https://github.com/code-yeongyu/oh-my-openagent) by Sisyphus Labs (YC W27) | 2 | – | – |
| [SigNoz](https://github.com/SigNoz/signoz) (YC W21) | – | 3 | – |
| [OpenWork](https://github.com/different-ai/openwork) (YC S26) | – | 1 | – |
| [Payload](https://github.com/payloadcms/payload) (YC S22) | – | – | 1 |
| [Pangolin](https://github.com/fosrl) (YC S25) | 1 | – | – |
| **Total** | **32** | **20** | **1** |

**How I work:** read the code before changing it, write a test that fails on `main`, fix it, then break the fix on purpose to prove the test catches it.

<details open>
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pill-apart-dark.svg"><img src="./assets/pill-apart-light.svg" alt="What sets my work apart" align="middle"></picture></summary>

- **Proof, not promises.** Every fix ships with a test that fails without it, and I break the fix on purpose to prove the test catches the bug.
- **My work holds up in review.** MOZARK's maintainer merged 21 of my Optics PRs in one night (Dec 15, 2026), keeping my tests as he rebased them; 24 of my first 26 Optics PRs are merged and a 25th was folded into a merged one.
- **I find bugs nobody reported.** 25 issues filed at Optics, 14 of them with my own fix.
- **Review makes my work stronger.** On Optics [#2132](https://github.com/mozarkai/optics-framework/pull/2132) a reviewer bot found a crash; I fixed it with a new test the same day (Dec 11, 2026).
- **Others build around my work.** MOZARK's maintainer assigned me server-sent events ([#1460](https://github.com/mozarkai/optics-framework/issues/1460)) and merged my fix ([#1587](https://github.com/mozarkai/optics-framework/pull/1587)), and another contributor offered to rebase two of his PRs onto mine ([#1812](https://github.com/mozarkai/optics-framework/pull/1812#issuecomment-7621030461)).
- **I review code too.** Approved a contributor's Optics PR ([#1627](https://github.com/mozarkai/optics-framework/pull/1627#pullrequestreview-6293798996)) after proving his test catches the bug.

</details>

#### MOZARK · Optics Framework

**#3 of 62** on the [Optics contributor leaderboard](https://optics-framework.org/leaderboard) (score 107.75, up from 101.75 after #2244 merged; board updated Dec 16, 2026) · **Assigned to me by the maintainer and merged:** server-sent events for Wait For Response ([#1460](https://github.com/mozarkai/optics-framework/issues/1460) → [#1587](https://github.com/mozarkai/optics-framework/pull/1587)) · **Filed 25 issues**, 14 of them with my own fix

<details>
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pill-merged-dark.svg"><img src="./assets/pill-merged-light.svg" alt="All 25 merged pull requests" align="middle"></picture></summary>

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
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pill-review-dark.svg"><img src="./assets/pill-review-light.svg" alt="All 14 pull requests in review" align="middle"></picture></summary>

**Repeated response headers on Selenium**: Wait For Response on Chrome and Edge now joins a header the server sends twice, as the browser does, instead of returning "a\nb" [#2466](https://github.com/mozarkai/optics-framework/pull/2466) (fixes my own issue [#2464](https://github.com/mozarkai/optics-framework/issues/2464)) · **A popup that closes itself no longer ends the run**: on the chrome driver with response capture, the run carries on in the page that opened the popup [#2467](https://github.com/mozarkai/optics-framework/pull/2467) (fixes my own issue [#2465](https://github.com/mozarkai/optics-framework/issues/2465)) · **Dry run refuses a Wait For Response that every run refuses**: bad status, method, condition, JSONPath or timeout now fail at `optics dry_run`, not mid-run [#2423](https://github.com/mozarkai/optics-framework/pull/2423) (closes my own issue [#2416](https://github.com/mozarkai/optics-framework/issues/2416)) · **MCP sessions read a project's API files on start**: a local MCP session now loads the project's APIs [#2424](https://github.com/mozarkai/optics-framework/pull/2424) (part of [#2317](https://github.com/mozarkai/optics-framework/issues/2317)) · **Delete and HEAD checks on the default driver**: Wait For Response now sees a fetch answered 204, 205, 304 or HEAD on Playwright with Chromium, which it used to drop [#2415](https://github.com/mozarkai/optics-framework/pull/2415) (fixes my own issue [#2410](https://github.com/mozarkai/optics-framework/issues/2410)) · **Wait For Response with no setup on every entry point**: `optics execute`, generated pytest and Robot suites, `optics live`, MCP and `optics doctor`, on Android (Appium) and web (Selenium) [#2241](https://github.com/mozarkai/optics-framework/pull/2241) (parts 1–4 of [#2190](https://github.com/mozarkai/optics-framework/issues/2190)) · **Lease browsers from a team's own Selenium Grid 4**: a device starts only when a Grid node has a free slot that fits it, matched by the Grid's own rules [#2242](https://github.com/mozarkai/optics-framework/pull/2242) (part 1 of [#2211](https://github.com/mozarkai/optics-framework/issues/2211)) · **Server-sent events in pages already open when Optics attaches**: an Electron app's first window and joined tabs, no reload needed [#2274](https://github.com/mozarkai/optics-framework/pull/2274) (part 2 of [#2194](https://github.com/mozarkai/optics-framework/issues/2194)) · server-sent events on Android through Appium [#2228](https://github.com/mozarkai/optics-framework/pull/2228) (part of [#2194](https://github.com/mozarkai/optics-framework/issues/2194)) · Windows `optics serve` sessions stop in about 2 s instead of 45 s [#2227](https://github.com/mozarkai/optics-framework/pull/2227) (closes [#2178](https://github.com/mozarkai/optics-framework/issues/2178)) · follow-up fixing four review findings on my merged #2132 [#2229](https://github.com/mozarkai/optics-framework/pull/2229) · `optics dry_run --on` fails a leased device entry that `execute` would refuse [#2234](https://github.com/mozarkai/optics-framework/pull/2234) (part of [#2211](https://github.com/mozarkai/optics-framework/issues/2211)) · a TV's page source hides what a clipping box or transparency hides, matching Assert Visibility [#2235](https://github.com/mozarkai/optics-framework/pull/2235) (part of [#2215](https://github.com/mozarkai/optics-framework/issues/2215)) · Selenium network capture hardening: no leftovers after a failed attach, frame requests reach the right window [#2240](https://github.com/mozarkai/optics-framework/pull/2240) (part of [#2218](https://github.com/mozarkai/optics-framework/issues/2218))

</details>

**Next:** [#2190](https://github.com/mozarkai/optics-framework/issues/2190), another follow-up the maintainer opened on my merged work

#### More companies

<details>
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pill-co-gitnexus-dark.svg"><img src="./assets/pill-co-gitnexus-light.svg" alt="Akon Labs · GitNexus (YC S26)" align="middle"></picture></summary>

**Merged** (times in IST)

| Pull request | What it does | Merged |
|---|---|---|
| [#4180](https://github.com/abhigyanpatwari/GitNexus/pull/4180) | Semantic search now warns when it skips the exact scan, instead of returning partial results silently | Dec 9, 2026 · 3:30 AM |
| [#4179](https://github.com/abhigyanpatwari/GitNexus/pull/4179) | Large graph downloads no longer fail at a fixed 120 s; they time out only when the stream goes idle. Closed [#4497](https://github.com/abhigyanpatwari/GitNexus/issues/4497); part of [#705](https://github.com/abhigyanpatwari/GitNexus/issues/705) | Dec 8, 2026 · 11:23 PM |
| [#4473](https://github.com/abhigyanpatwari/GitNexus/pull/4473) | `analyze` no longer hangs on large Java repos. The reporter confirmed it on 5 production codebases: **34+ hours down to about 5 minutes** | Dec 5, 2026 · 9:20 PM |
| [#4440](https://github.com/abhigyanpatwari/GitNexus/pull/4440) | Made a flaky CI test deterministic | Dec 4, 2026 · 8:21 PM |

**In review:** [#4470](https://github.com/abhigyanpatwari/GitNexus/pull/4470) progress reports and a named timeout for long Move builds

</details>

<details>
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pill-co-signoz-dark.svg"><img src="./assets/pill-co-signoz-light.svg" alt="SigNoz (YC W21)" align="middle"></picture></summary>

**In review:** [#13873](https://github.com/SigNoz/signoz/pull/13873) alert links that filter on the keys behind aliased labels · [#13889](https://github.com/SigNoz/signoz/pull/13889) shows the number of matching logs next to the chart toggle · [#503](https://github.com/SigNoz/signoz-mcp-server/pull/503) the MCP server runs without an API key against a SigNoz that impersonates

</details>

<details>
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pill-co-openwork-dark.svg"><img src="./assets/pill-co-openwork-light.svg" alt="OpenWork (YC S26)" align="middle"></picture></summary>

**In review:** [#8222](https://github.com/different-ai/openwork/pull/8222) new sessions start on the calling session's model

**Closed:** [#8132](https://github.com/different-ai/openwork/pull/8132) sign in to remote MCP apps through the v2 chat engine; I closed it after the maintainers' [#8517](https://github.com/different-ai/openwork/pull/8517) shipped the same fix, and checked my sign-in scenarios pass on it

</details>

<details>
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pill-co-pangolin-dark.svg"><img src="./assets/pill-co-pangolin-light.svg" alt="Pangolin (YC S25)" align="middle"></picture></summary>

**Merged:** [cli #217](https://github.com/fosrl/cli/pull/217) a non-JSON reply (an HTML 404 or 502 from a proxy) now names the HTTP status instead of "failed to unmarshal response"; the maintainer assigned me the issue ([#194](https://github.com/fosrl/cli/issues/194)), then approved and merged it (Dec 16, 2026 · 8:05 PM IST)

**Closed:** [newt #511](https://github.com/fosrl/newt/pull/511) checked a malformed server key once, before teardown, reworked twice with the issue's reporter in review; the maintainer had already fixed [#507](https://github.com/fosrl/newt/issues/507) locally and pushed his own commit, thanking me for the PR

</details>

<details>
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pill-co-posthog-dark.svg"><img src="./assets/pill-co-posthog-light.svg" alt="PostHog (YC W20)" align="middle"></picture></summary>

**In review:** [#150398](https://github.com/PostHog/posthog/pull/150398) broadcast test emails honor the "track opens/clicks" settings (opened Dec 11, 2026 · 12:39 PM)

</details>

<details>
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pill-co-omo-dark.svg"><img src="./assets/pill-co-omo-light.svg" alt="Oh My OpenAgent by Sisyphus Labs (YC W27)" align="middle"></picture></summary>

**Merged:** [#16535](https://github.com/code-yeongyu/oh-my-openagent/pull/16535) add and remove repository collaborators from the GitHub skill, merged by the maintainer (Dec 13, 2026 · 2:38 PM) · [#16545](https://github.com/code-yeongyu/oh-my-openagent/pull/16545) stop the gh CLI reminder firing on commands the skill leaves to gh: both of my commits landed on dev, under my name, through the maintainers' [#17531](https://github.com/code-yeongyu/oh-my-openagent/pull/17531) (Dec 21, 2026 · 12:48 PM)

</details>

<details>
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pill-co-payload-dark.svg"><img src="./assets/pill-co-payload-light.svg" alt="Payload (YC S22)" align="middle"></picture></summary>

**In progress:** [#20431](https://github.com/payloadcms/payload/pull/20431) the mobile nav close button gets an accessible name and a visible focus ring (opened Dec 11, 2026 · 11:23 AM)

</details>
<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="./assets/section-cortexcn-dark.svg"><img src="./assets/section-cortexcn-light.svg" alt="03 Cortexcn" width="100%"></picture>

My own UI library, listed in the official [shadcn/ui directory](https://ui.shadcn.com/docs/directory): components, **17 website templates and 9 dashboard kits**, each a Next.js 16 project the buyer owns. I design and build every one, from the hero animation to the last legal page.

**New website templates, Dec 2026.** Each one is designed around a real kind of product, with a hero that shows what the product does instead of a stock illustration.

| Template | Built for | The idea behind the design | Pages | |
|---|---|---|:-:|---|
| **[Switchgrass](https://switchgrass.cortexcn.dev)** | Software that finds land where the power grid has room | An engraved landscape that lights up the parcels you could build on | 20 | [Template](https://ui.cortexcn.dev/templates/switchgrass) |
| **[Counterfoil](https://counterfoil.cortexcn.dev)** | Software that answers quote requests and follows them up | A quote ticket whose stub tears off as it is sent | 23 | [Template](https://ui.cortexcn.dev/templates/counterfoil) |
| **[Shiplap](https://shiplap.cortexcn.dev)** | Software that checks building plans before they go to the city | A floor plan whose review comments get answered until it is stamped | 19 | [Template](https://ui.cortexcn.dev/templates/shiplap) |
| **[Windowseat](https://windowseat.cortexcn.dev)** | Software that takes the paperwork off senior living homes | Museum paintings and window light that follows the visitor's time of day | 22 | [Template](https://ui.cortexcn.dev/templates/windowseat) |
| **[Shimstock](https://shimstock.cortexcn.dev)** | Teams that build hardware | A drone that assembles itself as you scroll, part drawings made in code | 24 | [Template](https://ui.cortexcn.dev/templates/shimstock) |
| **[Pennyweight](https://pennyweight.cortexcn.dev)** | Company spending where people and AI agents both have cards | A balance scale that weighs each purchase | 33 | [Template](https://ui.cortexcn.dev/templates/pennyweight) |
| **[Makegood](https://makegood.cortexcn.dev)** | An AI agent that wins back denied health insurance claims | A claim slip that turns from Denied to Paid | 20 | [Template](https://ui.cortexcn.dev/templates/makegood) |
| **[Plumbline](https://plumbline.cortexcn.dev)** | Tracking what AI agent runs cost and whether they finished the job | Its dashboard drawn live in the hero | 20 | [Template](https://ui.cortexcn.dev/templates/plumbline) |
| **[Holdfast](https://holdfast.cortexcn.dev)** | An AI security product | A lamp board and a page that walks through the console | 23 | [Template](https://ui.cortexcn.dev/templates/holdfast) |
| **[Quayside](https://quayside.cortexcn.dev)** | AI agents that run a freight back office | Brush artwork painted live in the browser | 29 | [Template](https://ui.cortexcn.dev/templates/quayside) |
| **[Crumbtrail](https://crumbtrail.cortexcn.dev)** | A company memory product | The home page in three styles: warm, neubrutalist, minimal | 18 | [Template](https://ui.cortexcn.dev/templates/crumbtrail) |

<details>
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pill-kits-dark.svg"><img src="./assets/pill-kits-light.svg" alt="9 dashboard kits" align="middle"></picture></summary>

| Kit | What it is | |
|---|---|---|
| **[Pennyweight Dashboard](https://pennyweight-dashboard.cortexcn.dev)** | Company spending for people and AI agents: every agent gets its own card with an owner, a budget and a freeze switch | [Kit](https://ui.cortexcn.dev/templates/pennyweight-dashboard) |
| **[Ringwise](https://ui.cortexcn.dev/previews/ringwise)** | Voice AI agents: live calls, transcripts, campaigns, leads and the outcome of every call | [Kit](https://ui.cortexcn.dev/templates/ringwise) |
| **[Bourse](https://ui.cortexcn.dev/previews/trading-dashboard-kit)** | Trading: live candlesticks, order book and depth chart, P&L, heatmap and screener | [Kit](https://ui.cortexcn.dev/templates/trading-dashboard-kit) |
| **[Heardline](https://ui.cortexcn.dev/previews/heardline)** | Care quality for therapy practices: did every client feel heard, and who follows up | [Kit](https://ui.cortexcn.dev/templates/heardline) |
| **[Tansy](https://ui.cortexcn.dev/previews/tansy)** | Personal finance: budgets, goals, recurring bills and an assistant that answers from the numbers | [Kit](https://ui.cortexcn.dev/templates/tansy) |
| **[Florin](https://ui.cortexcn.dev/previews/florin)** | Invoicing and payments: invoices, estimates, payment links and payouts | [Kit](https://ui.cortexcn.dev/templates/florin) |
| **[Quire](https://ui.cortexcn.dev/templates/quire)** | A docs workspace: collections, review dates, releases and what people read | [Kit](https://ui.cortexcn.dev/templates/quire) |
| **[Muster](https://ui.cortexcn.dev/templates/people-dashboard-kit)** | People ops for startup teams: check-ins, time off, onboarding and timesheets | [Kit](https://ui.cortexcn.dev/templates/people-dashboard-kit) |
| **[Project Dashboard Kit](https://ui.cortexcn.dev/templates/project-dashboard-kit)** | Projects: deadline forecasts, kanban, timeline and team workload | [Kit](https://ui.cortexcn.dev/templates/project-dashboard-kit) |

</details>

<details>
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pill-earlier-dark.svg"><img src="./assets/pill-earlier-light.svg" alt="Earlier templates" align="middle"></picture></summary>

[Shipkin](https://ui.cortexcn.dev/templates/shipkin) (41-page AI agents site) · [AI Infra](https://ui.cortexcn.dev/templates/ai-infra) · [Data Checks](https://ui.cortexcn.dev/templates/data-checks) · [Team Workspace](https://ui.cortexcn.dev/templates/team-workspace) · [Simplistic SaaS](https://ui.cortexcn.dev/templates/simplistic-saas) · [Portfolio](https://ui.cortexcn.dev/templates/portfolio) (free)

</details>

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="./assets/section-products-dark.svg"><img src="./assets/section-products-light.svg" alt="04 Products I am building" width="100%"></picture>

| Product | In simple terms | Status |
|---|---|---|
| **Utsushi (写し)** | An AI twin of a manager that the manager tests and approves before employees use it. Built around a real workplace problem from a company in Japan. Python, TypeScript (Turborepo), Claude, AWS | In progress |
| **Cortexcn** | Ready-made UI components and dashboard kits for developers, listed in the official shadcn/ui directory | [ui.cortexcn.dev](https://ui.cortexcn.dev) |
| **Invar** | Upgrades your code to a new AI SDK version and opens a pull request only when it can prove nothing broke | Pre-launch |
| **SuperKalam 180** | Reads a handwritten 3-hour UPSC paper and shows where the student starts losing marks | [Live demo](https://superkalam180.syedmoinuddin.com) |
| **Data Hall Planner** | Describe a data-center room in plain words and AI lays out the servers, checking power and cooling | [Live demo](https://archilabs.syedmoinuddin.com) |
<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="./assets/section-stack-dark.svg"><img src="./assets/section-stack-light.svg" alt="05 Stack" width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="./assets/stack-dark.svg"><img src="./assets/stack-light.svg" alt="AI, models, frontend, backend, data, infra and testing tools" width="100%"></picture>

<details>
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pill-stacktable-dark.svg"><img src="./assets/pill-stacktable-light.svg" alt="Full stack, by area" align="middle"></picture></summary>

| Area | Tools |
|---|---|
| **Languages** | TypeScript · JavaScript · Python · Go · SQL · Rust |
| **UI/UX** | Product and UI design · design systems · shadcn/ui registries · Motion animations · responsive, light and dark themes |
| **Frontend** | React · Next.js · React Native (Expo) · Tailwind CSS · shadcn/ui · Recharts |
| **Backend** | Node.js · Express · Hono · FastAPI · REST and streaming APIs |
| **Data** | PostgreSQL · pgvector · MongoDB · Redis · Kafka · Supabase · Strapi |
| **AI** | AI agents · multi-step agent workflows · MCP servers · RAG · LLM-as-judge evals · LangChain · LangGraph · Langfuse · Vercel AI SDK · Google GenAI SDK |
| **Voice & media AI** | Voice agents (OpenAI realtime voice) · AI video pipeline (Claude, Gemini, ElevenLabs) |
| **Models** | Claude · OpenAI · Gemini · Groq · OpenRouter · Ollama (local) |
| **Testing** | Playwright · Selenium (WebDriver BiDi) · Pytest · Jest · Vitest · mutation testing · CI/CD |
| **Infra** | AWS (EC2, ECS, S3, Lambda) · Docker · Cloudflare (Workers, Containers) · Vercel · GitHub Actions · Turborepo |
| **Workflow** | Claude Code · Cursor · Codex · custom AI rules and skills |

</details>


<!-- skill icons (kept for reference): <p align="center"> <img src="https://skillicons.dev/icons?i=ts,js,py,go,rust,react,nextjs,nodejs,express,fastapi,tailwind&perline=11" alt="Languages and frameworks" /> <br/> <img src="https://skillicons.dev/icons?i=postgres,mongodb,redis,kafka,supabase,aws,docker,cloudflare,vercel,githubactions,git&perline=11" alt="Data and infrastructure" /> </p> -->
<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="./assets/section-activity-dark.svg"><img src="./assets/section-activity-light.svg" alt="06 Activity" width="100%"></picture>

<p>
<img src="https://img.shields.io/github/issues-search?query=is%3Apr%20author%3ASyedMoin-lab%20-user%3ASyedMoin-lab%20-user%3ACortexcn&label=open%20source%20PRs&style=flat-square&color=30363D&labelColor=0D1117" alt="Open source PRs" />
<img src="https://img.shields.io/github/issues-search?query=is%3Apr%20is%3Amerged%20author%3ASyedMoin-lab%20-user%3ASyedMoin-lab%20-user%3ACortexcn&label=merged&style=flat-square&color=6D28D9&labelColor=0D1117" alt="Merged PRs" />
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
