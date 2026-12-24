# myiDecide Builder

Build and edit **interactive myiDecide presentations** by talking to your AI app - Claude or ChatGPT.

[myiDecide](https://idecide.com) is a platform for presentations that branch. A myiDecide presentation is not a
linear deck: viewers *choose* what they watch - menus open into topics, questions branch on the answer, and every
path ends at a call to action. This plugin teaches the AI to design for that, then build it: it writes the
script, designs every slide for its own content, sources stock footage and animated icons, records the
narration, and wires the menus, buttons and tracked choices.

It works through the **myiDecide connector** (`https://mcp.myidecide.com/mcp`), so nothing is driven in a
browser. You sign in to the connector with your own myiDecide login.

**The step-by-step walkthrough, with a screenshot of every screen:
[idecide.com/myidecide-builder](https://idecide.com/myidecide-builder)**

## Install

### Claude (desktop app or claude.ai)

1. Open **Plugins** in the left sidebar
2. Click **Add** at the top right, then **Add marketplace**
3. Choose **Add from a repository** - not *Browse Anthropic sources*
4. Paste `https://github.com/iDecideAI/myidecide-builder`, turn on **Sync automatically**, click **Sync**
5. Open **myiDecide Builder** when the sync finishes and click **Add**. Syncing on its own installs nothing
6. Sign in to **myiDecide** when Claude asks to connect it
7. Start a new chat and type `/myidecide-builder`

The connector comes with the plugin. Updates arrive by themselves.

<details>
<summary>Claude Code</summary>

```
/plugin marketplace add iDecideAI/myidecide-builder
/plugin install myidecide-builder@idecide
```

Then `/mcp` to sign in to myiDecide.
</details>

### ChatGPT desktop app (recommended for ChatGPT)

1. Open **Plugins** in the left sidebar
2. Click **Add** at the top right, then **Add a marketplace**
3. In **Source** type `iDecideAI/myidecide-builder` and click **Add marketplace**
4. Under **iDecide**, open **myiDecide Builder** and click **Connect**
5. Sign in to **myiDecide** in the window that opens, and allow access
6. Start a new chat, type `@` and choose **myiDecide Builder**

The connector comes with the plugin. Updates arrive by themselves.

### ChatGPT on the web

ChatGPT on the web cannot yet install a plugin that brings its own connector, so there are two short steps.

1. **Add the connector.** Plugins, **Add**, **Add custom MCP server**. Name it `myiDecide`, paste
   `https://mcp.myidecide.com/mcp` as the Server URL, leave Authentication on OAuth, tick
   *I understand and want to continue*, click **Create as a plugin**, and sign in to myiDecide.
2. **Add the skill.** Download `myidecide-builder-chatgpt-web.zip` from
   [idecide.com/myidecide-builder](https://idecide.com/myidecide-builder), then Plugins, **Add**,
   **Upload plugin archive**, and choose the file.
3. Start a new chat, type `@` and choose **myiDecide Builder**.

This copy does not update itself: download the file again when a new version is announced.

## Using it

Ask for what you want - "build a myiDecide presentation for my company", "change the voice on my Acme
presentation". The builder asks whether this is new or an existing presentation, walks a short questionnaire
(or takes your own script, brochure or deck), shows you the script and the look before it builds, then builds
and checks its own work. Nothing is published until you ask.

## Where your data goes, and which AI writes what

- The plugin sends data only to iDecide's own myiDecide connector, `mcp.myidecide.com`, run by iDecide
  Interactive. You sign in with your own myiDecide account (OAuth); the plugin ships
  no key and reads no credential from your computer.
- What is sent is what a presentation needs: slide text, narration lines, layout and settings, the address of a
  logo or picture you want placed, and files you choose to add. It goes into your own myiDecide account.
- Your AI app (Claude or ChatGPT) writes the script and designs the slides itself. Two results come from other AI
  models, both run by iDecide Interactive on its myiDecide platform: **voice-overs** (a text-to-speech AI model
  reads each slide's narration text) and **AI Builder**, myiDecide's own AI, which is used only when you ask for
  it by name.
- Since version 2.3.22 the plugin works through this connector; earlier versions drove the myiDecide Builder at
  `my.idecide.com` in your browser, with the same myiDecide account.

## What is in this repository

```
.claude-plugin/marketplace.json     the listing Claude reads
.agents/plugins/marketplace.json    the listing the ChatGPT desktop app reads
plugins/myidecide-builder/
  .claude-plugin/plugin.json        Claude's manifest
  .codex-plugin/plugin.json         ChatGPT's manifest
  .mcp.json                         the myiDecide connector
  skills/myidecide-builder/         the skill and its references (one copy, both apps)
```

## Help

[idecide.com/myidecide-builder#help](https://idecide.com/myidecide-builder#help)

(c) iDecide Interactive. See LICENSE.
