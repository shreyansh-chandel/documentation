---
id: smartui-agent-plugin
title: SmartUI Agent Plugin for Claude Code and Codex
hide_title: false
sidebar_label: SmartUI Agent Plugin
description: Install the SmartUI Agent Plugin in Claude Code or Codex so your coding agent can capture pages, set a baseline, compare after a change and review the visual differences.
keywords:
  - smartui
  - smartui agent plugin
  - claude code plugin
  - codex plugin
  - visual testing
  - visual regression testing
  - agent skills
  - MCP server
url: https://www.testmuai.com/support/docs/smartui-agent-plugin/
site_name: TestMu AI
slug: smartui-agent-plugin/
canonical: https://www.testmuai.com/support/docs/smartui-agent-plugin/
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import BrandName, { BRAND_URL } from '@site/src/component/BrandName';

<script type="application/ld+json"
  dangerouslySetInnerHTML={{ __html: JSON.stringify({
    "@context": "https://schema.org",
    "@type": [
      "Article",
      "TechArticle"
    ],
    "mainEntityOfPage": {
      "@type": "WebPage",
      "@id": "https://www.testmuai.com/support/docs/smartui-agent-plugin/"
    },
    "headline": "SmartUI Agent Plugin for Claude Code and Codex",
    "description": "Install the SmartUI Agent Plugin in Claude Code or Codex so your coding agent can capture pages, set a baseline, compare after a change and review the visual differences.",
    "url": "https://www.testmuai.com/support/docs/smartui-agent-plugin/",
    "image": {
      "@type": "ImageObject",
      "url": "https://www.testmuai.com/support/assets/images/og-images/testmuai-documentation-og.webp",
      "width": 1200,
      "height": 630
    },
    "inLanguage": "en",
    "articleSection": "SmartUI",
    "keywords": [
      "smartui",
      "smartui agent plugin",
      "claude code plugin",
      "codex plugin",
      "visual regression testing"
    ],
    "author": {
      "@type": "Organization",
      "@id": "https://www.testmuai.com/#organization",
      "name": "TestMu AI",
      "url": "https://www.testmuai.com/"
    },
    "publisher": {
      "@type": "Organization",
      "@id": "https://www.testmuai.com/#organization",
      "name": "TestMu AI",
      "alternateName": [
        "TestMuAI",
        "TestMu",
        "LambdaTest"
      ],
      "url": "https://www.testmuai.com/",
      "logo": {
        "@type": "ImageObject",
        "url": "https://www.testmuai.com/logo.png"
      },
      "sameAs": [
        "https://www.linkedin.com/company/testmu-ai/",
        "https://x.com/testmuai",
        "https://www.youtube.com/@TestMuAI"
      ]
    },
    "dateModified": "2026-12-28T19:00:00+05:30"
  }) }}
/>

The [SmartUI Agent Plugin](https://github.com/LambdaTest/smartui-plugin) adds SmartUI visual testing to Claude Code and Codex. Your coding agent can capture any page, including pages on localhost, set a baseline, compare after a change and explain what changed.

The plugin installs the SmartUI MCP server and four skills together, so you do not set them up one by one. See [What the Plugin Installs](#what-the-plugin-installs).

## Which Setup Should You Use?

| You want to | Use |
|---|---|
| Capture, compare and review from Claude Code or Codex | The SmartUI Agent Plugin (this page) |
| Review SmartUI builds from another agent, such as Cursor or Gemini CLI | [SmartUI MCP Guide](/support/docs/smartui-mcp-guide/) |
| Add only the SmartUI test setup skill to your agent | [SmartUI Agent Skills](/support/docs/smartui-agent-skills/) |
| Move from Percy, Applitools Eyes or Lost Pixel to SmartUI | [Migration Skills](/support/docs/smartui-agent-skills/#migration-skills) |

## Prerequisites

- Claude Code or Codex.
- Node.js 22.23.4 or later, 24.22.1 or later, or 26.12.1 or later, with npm.
- A <BrandName /> account with SmartUI, and your **Username** and **Access Key** from your [profile](https://accounts.lambdatest.com/detail/profile).
- Network access to `api.lambdatest.com`, `smartui.lambdatest.com` and, on first use, the npm registry.

## Set Up the Plugin

### Step 1: Install the plugin

<Tabs className="docs__val">
<TabItem value="claude" label="Claude Code" default>

In Claude Code, run:

```bash
/plugin marketplace add LambdaTest/smartui-plugin
/plugin install smartui@testmu-smartui
```

Restart Claude Code to load the plugin.

</TabItem>
<TabItem value="codex" label="Codex">

For Codex, run these commands in your terminal:

```bash
codex plugin marketplace add LambdaTest/smartui-plugin
codex plugin add smartui@testmu-smartui
```

Start a new Codex session to load the plugin.

</TabItem>
</Tabs>

### Step 2: Log in to SmartUI

Run this in your own terminal, not in the agent's chat:

```bash
npx @lambdatest/smartui-cli login
```

Enter your username and access key. The key is not shown as you type. The login is saved in `~/.testmuai/smartui/credentials.json`, and both the SmartUI CLI and the MCP server use it. Restart your agent after you log in.

| Command | What it does |
|---|---|
| `npx @lambdatest/smartui-cli whoami` | Shows who is logged in |
| `npx @lambdatest/smartui-cli logout` | Removes the saved login |

If `LT_USERNAME` and `LT_ACCESS_KEY` are both set in your environment, they are used instead of the saved login. Use them in CI.

## Use the Plugin

Claude Code has a command for each task. Codex has no slash commands for the plugin, so ask in words, for example "use the SmartUI capture skill to baseline http://localhost:3000".

| Task | Claude Code | Ask in words |
|---|---|---|
| Add SmartUI to your existing tests | `/smartui:setup` | "Set up SmartUI visual testing" |
| Capture pages without test code | `/smartui:capture <urls>` | "Capture these pages in SmartUI" |
| Review a build | `/smartui:check` | "Review the latest SmartUI build" |

In Claude Code you can also ask in words.

### Add SmartUI to your tests

`/smartui:setup` finds your test framework, adds the configuration and snapshot calls, and gives you the command for the first build. It shows you every file it plans to change first. It supports Playwright, Selenium, Cypress, Puppeteer and WebdriverIO. To name the framework yourself, add it to the command: `/smartui:setup playwright`.

### Compare pages before and after a change

You need only the page URLs. Pages on localhost do not need a tunnel.

#### 1. Set the baseline

Start your app, then run:

```bash
/smartui:capture baseline http://localhost:3000 http://localhost:3000/pricing
```

The agent tells you the project, browsers, widths and number of screenshots, and waits for your yes. The build is named `baseline <branch>`, after your current git branch.

#### 2. Make your change

Edit the page yourself, or ask the agent to do it.

#### 3. Compare

```bash
/smartui:capture compare
```

The agent captures the same pages, compares them with the baseline of your branch, and reviews the result. It lists unexpected changes first.

In a new session, the agent finds the baseline by its name and asks you for the pages again.

#### Choose browsers and widths

Pages are captured in Chrome at widths of 1920 and 375 by default. To change this, say so in your request: "in Chrome and Firefox at 1440 and 390". You can use Chrome, Firefox, Safari and Edge, with up to five widths.

### Review a build

`/smartui:check` reviews the latest build of your project. To review another project or build, add the project name or the build ID: `/smartui:check <build id>`. The agent groups the same change across browsers, widths and pages, and says whether each one looks intended or unexpected.

This command does not approve or reject anything.

## Good to Know

- **Screenshots count toward your plan.** Every capture creates a build in your SmartUI account.
- **You confirm account changes.** Approving or rejecting screenshots, adding ignore regions and creating projects through the MCP server need your yes by default. See [Changes to Your Account](/support/docs/smartui-mcp-guide/#changes-to-your-account).
- **[Smart Ignore](/support/docs/smartui-smartignore/) is on for captures.** Content that only moved because something above it grew or shrank is not reported as a change. Ask the agent to turn it off if you want every shift reported.
- **The first run takes longer.** The plugin installs the MCP server, and on the first capture the SmartUI CLI and a browser, in `~/.cache/testmu-smartui`. Capturing pages adds no dependencies to your project.
- **The CLI writes a log file.** A run leaves `.smartui.log` in your project folder. The agent deletes it after a run that worked. Add it to your `.gitignore` so it is never committed.

## What the Plugin Installs

| Part | What it does |
|---|---|
| `setup` skill | Adds SmartUI to your existing tests |
| `capture` skill | Captures a list of URLs, and sets or compares a baseline for your branch |
| `check` skill | Reviews a build and reports what changed |
| `smartui-skill` skill | Holds the install, configuration and run steps for each test framework. The `setup` skill uses it |
| SmartUI MCP server | Lets the agent read projects, builds and changes, and make the account changes you confirm. See the [SmartUI MCP Guide](/support/docs/smartui-mcp-guide/#available-tools) |

## Update the Plugin

<Tabs className="docs__val">
<TabItem value="claude" label="Claude Code" default>

For Claude Code, run these commands in your terminal:

```bash
claude plugin marketplace update testmu-smartui
claude plugin update smartui@testmu-smartui
```

Restart Claude Code to use the new version.

</TabItem>
<TabItem value="codex" label="Codex">

For Codex, run this command in your terminal:

```bash
codex plugin marketplace upgrade testmu-smartui
```

Start a new Codex session to use the new version.

</TabItem>
</Tabs>

## Troubleshooting

| Problem | What to do |
|---|---|
| The agent does not see the SmartUI skills or tools | Restart Claude Code, or start a new Codex session. |
| The agent says credentials are missing | Run `npx @lambdatest/smartui-cli login` in your terminal, then restart the agent. |
| The wrong account is used | Run `npx @lambdatest/smartui-cli whoami`. If `LT_USERNAME` and `LT_ACCESS_KEY` are set, they replace the saved login. |
| The MCP server does not start | Check `node -v` against the versions in [Prerequisites](#prerequisites), and that npm can reach its registry. Then restart the agent. |
| Compare finds no baseline | Baselines are kept per git branch. Run `/smartui:capture baseline <urls>` on your current branch. |

To report a problem, open an issue in the [plugin repository](https://github.com/LambdaTest/smartui-plugin/issues).
