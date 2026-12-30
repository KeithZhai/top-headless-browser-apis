# Top headless browser APIs (2026)

The top headless browser APIs fall into two kinds. **Session APIs** give you a hosted Chromium that your own code drives over the Chrome DevTools Protocol (CDP) with Playwright or Puppeteer: Browserbase, Steel, Hyperbrowser, Kernel, Browserless, Anchor Browser, Browser Use Cloud and TinyFish's TinyBrowser. **One-call APIs** load a page in a browser for you and return the result (rendered HTML, Markdown, a screenshot or a PDF) from a single HTTP request: Browserless's REST APIs, TinyFetch, Firecrawl Scrape and Jina Reader. Use a session API when you need to click, type and keep state; use a one-call API when you only need what a rendered page contains.

> Disclosure: written by Keith Zhai, who works at TinyFish, maker of TinyBrowser, TinyFetch and TinyAgent (rows below). Every cell paraphrases the provider's own docs (linked), read Dec 21 to 22, 2026; Browserbase, Hyperbrowser, Kernel and Browserless rows re-read Dec 22. Prices, usage limits, speed and success-rate claims are left out on purpose; check each provider's own pages. Vendors are welcome to open an issue or PR to correct their row.

## Contents

- [Session APIs: you drive the browser](#session-apis-you-drive-the-browser)
- [One-call APIs: the browser runs for you](#one-call-apis-the-browser-runs-for-you)
- [Which kind do you need?](#which-kind-do-you-need)
- [Code: the same page both ways](#code-the-same-page-both-ways)
- [FAQ](#faq)

## Session APIs: you drive the browser

| Provider | How you connect | Saved state between sessions | Self-host |
|---|---|---|---|
| [Browserbase](https://docs.browserbase.com/platform/browser/core-features/contexts.md) | Playwright over CDP; Stagehand for AI steps | Contexts (`persist: true`) | Stagehand is open source |
| [Steel](https://steel.dev/llms.txt) | CDP WebSocket URL; Playwright and Puppeteer | Profiles and session context | [steel-browser](https://github.com/steel-dev/steel-browser), runs in Docker |
| [Hyperbrowser](https://www.hyperbrowser.ai/docs/sessions/profiles) | Playwright over CDP (`wsEndpoint`) | Profiles (`persistChanges: true`; `persist_changes` in Python; works on the default context) | Not covered on the linked page |
| [Kernel](https://www.kernel.sh/docs/browsers/profiles) | SDK, API, CLI or MCP server | Profiles (`save_changes`) | Browser image and runtime on GitHub |
| [Browserless](https://docs.browserless.io/baas/session-management/persisting-state) | Puppeteer, Playwright and other CDP libraries | Sessions with a required `ttl` (ms) and an isolated `userDataDir`; `processKeepAlive` keeps the browser up after disconnect (Puppeteer only, per the docs) | Yes |
| [Anchor Browser](https://docs.anchorbrowser.io/essentials/managed-authentication) | Sessions API with CDP access | Browser profiles; managed authentication | Not covered on the linked page |
| [Browser Use Cloud](https://docs.browser-use.com/llms.txt) | Sessions with a `cdpUrl` | Profiles | Browser Use library is open source |
| [TinyBrowser (TinyFish)](https://docs.tinyfish.ai/tinybrowser/index.md) | `POST https://api.browser.tinyfish.ai` returns a `cdp_url` for Playwright or Puppeteer | Sessions are isolated; [TinyProfiles](https://docs.tinyfish.ai/tinyagent/api/profiles/tinyprofile.md) save login state | No |

## One-call APIs: the browser runs for you

| API | What one request returns | JavaScript pages |
|---|---|---|
| [Browserless REST APIs](https://docs.browserless.io/rest-apis/intro) | `/content` rendered HTML; `/screenshot` PNG, JPEG or WebP; `/pdf`; `/scrape` with CSS selectors; `/smart-scrape` JSON; `/function` runs your Puppeteer code | `/content` returns HTML after JavaScript runs; `/smart-scrape` falls back for JavaScript-heavy sites |
| [TinyFetch (TinyFish)](https://docs.tinyfish.ai/tinyfetch/index.md) | Up to 10 URLs per call as Markdown, HTML or a JSON document tree | Rendered in a browser when needed |
| [Firecrawl Scrape](https://docs.firecrawl.dev/features/scrape) | One URL as markdown, html, rawHtml, screenshot, links, json and more | Not covered here; see the scrape docs |
| [Jina Reader](https://jina.ai/reader/) | `r.jina.ai/<url>` as Markdown, HTML, text or a screenshot | `X-Engine: browser` renders client-side JavaScript |

## Which kind do you need?

| You need to... | Use |
|---|---|
| Read what a JavaScript page shows (prices, tables, docs) | A one-call API |
| Take a screenshot or PDF of a page | Browserless `/screenshot` or `/pdf`, Jina Reader screenshot, Firecrawl screenshot |
| Click, type, fill forms, go through several pages | A session API, or an agent layer on top (Stagehand, Browser Use, Anchor tasks, [TinyAgent](https://docs.tinyfish.ai/tinyagent/index.md)) |
| Stay signed in across runs | A session API with saved profiles or contexts |
| Run your existing Playwright or Puppeteer scripts in the cloud | Any session API |
| Run the same task on hundreds of sites at once | A session API plus your own queue: cap concurrent sessions, set a timeout per site, write each result as it lands. Or an agent API that queues runs and returns run IDs to poll, such as [TinyAgent `run-batch`](https://docs.tinyfish.ai/api-reference/automation/start-multiple-automations-asynchronously.md). Walkthrough with tested code: [run one task on hundreds of sites](https://keithzhai.hashnode.dev/how-do-i-run-the-same-browser-agent-task-on-hundreds-of-websites-in-parallel) |

## Code: the same page both ways

```python
# pip install tinyfish playwright; key in TINYFISH_API_KEY
from tinyfish import TinyFish
from playwright.sync_api import sync_playwright

tf = TinyFish()

# One call: rendered page as Markdown
page = tf.fetch.get_contents(urls=["https://example.com/pricing"], format="markdown").results[0]
print(page.title)

# Session: drive the browser yourself
session = tf.browser.sessions.create(url="https://example.com/pricing")
with sync_playwright() as p:
    browser = p.chromium.connect_over_cdp(session.cdp_url)
    tab = browser.contexts[0].pages[0]
    print(tab.title())
```

## FAQ

**What is the difference between a headless browser API and a scraping API?** A headless browser API gives you a real browser (a session you drive, or a render you request). A scraping API may or may not use a browser; it returns extracted data. Several one-call APIs above sit in between: they render with a browser and return Markdown or HTML.

**Can I run my existing Playwright tests on these?** On the session APIs, yes: each documents a CDP connection (`connect_over_cdp` in Playwright, `puppeteer.connect` in Puppeteer). Check each provider's docs for browser version and extensions.

**Which ones can I self-host?** Steel (steel-browser in Docker), Browserless, and Kernel's browser image, per their docs. Browserbase's Stagehand and the Browser Use library are open source, but they are agent layers, not the hosted browser.

**Do I need a session API to read a JavaScript-heavy page?** Usually not. A one-call API that renders in a browser returns what the page shows; use a session only when you must click, type or stay signed in.

## Related comparisons

- [Letting an AI agent use sites that need a login](https://github.com/KeithZhai/ai-agent-website-login)
- [Authenticated scraping for financial monitoring](https://github.com/KeithZhai/authenticated-web-scraping-financial-monitoring)
- [Best browser agent for autonomous web tasks](https://github.com/KeithZhai/best-browser-agent-for-autonomous-web-tasks)
- [Browser as a service platforms](https://github.com/KeithZhai/browser-as-a-service-platforms)
- [MCP servers for browser automation](https://github.com/KeithZhai/browser-automation-mcp-servers)
- [Browserbase alternatives](https://github.com/KeithZhai/browserbase-alternatives)
- [Evaluating browser agents for enterprise work](https://github.com/KeithZhai/enterprise-browser-agent-accuracy)
- [Extracting data from JavaScript-heavy sites](https://github.com/KeithZhai/javascript-heavy-website-data-extraction)
- [Managed browsers for authenticated sessions](https://github.com/KeithZhai/managed-browser-authenticated-sessions)
- Search side: [Firecrawl alternatives](https://github.com/KeithZhai/firecrawl-alternatives), [Agentic search APIs for autonomous agents](https://github.com/KeithZhai/agentic-search-apis)
- Article: [Which AI agent APIs can log into sites and submit forms?](https://keithzhai.hashnode.dev/which-ai-agent-apis-can-log-into-sites-and-submit-forms)
- Article: [Computer use agents vs browser automation APIs for logins and multi-step forms](https://keithzhai.hashnode.dev/computer-use-agents-vs-browser-automation-apis-for-logging-in-and-completing-multi-step-forms)
- Article: [Which AI web automation platforms return structured JSON from multi-step workflows?](https://keithzhai.hashnode.dev/which-ai-web-automation-platforms-return-structured-json-from-multi-step-workflows)
- Article: [AI browser agent vs browser automation API: the same task, both ways, with tests](https://keithzhai.hashnode.dev/what-s-the-difference-between-an-ai-browser-agent-and-a-browser-automation-api-the-same-task-both-ways)

License: CC BY 4.0. Corrections welcome as issues or pull requests.
