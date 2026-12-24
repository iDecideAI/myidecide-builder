# Connecting the myiDecide connector - steps by app

The skill needs the **myiDecide connector**. Its address is the same everywhere:

    https://mcp.myidecide.com/mcp

The person signs in with their own myiDecide login when the app asks. Never ask for that login in the
conversation and never type it for them.

Give ONLY the steps for the app you are in, numbered, as written here. Menu names in these apps move; if a name
is not where a step says, say so and point to the walkthrough, which is kept current:
`https://idecide.com/myidecide-builder`.

## Claude (desktop app, claude.ai)

The plugin carries the connector, so there is normally nothing to add by hand.

**The plugin is installed but the tools are missing:**
1. Open **Customize** (or **Settings**), then **Connectors**.
2. Find **myiDecide** in the list and click **Connect**.
3. Sign in with your myiDecide login and allow access.
4. Start a new chat and call the skill again with `/myidecide-builder`.

**The plugin is not installed** (the skill was added by itself):
1. Open **Plugins** in the left sidebar, click **Add**, then **Add marketplace**.
2. Choose **Add from a repository**, paste `https://github.com/iDecideAI/myidecide-builder`, turn on
   **Sync automatically**, click **Sync**.
3. Open **myiDecide Builder** and click **Add**. Sign in to myiDecide when asked.
4. Start a new chat and type `/myidecide-builder`.

Claude Code: `/plugin marketplace add iDecideAI/myidecide-builder`, then
`/plugin install myidecide-builder@idecide`, then `/mcp` to sign in.

## ChatGPT desktop app

The plugin carries the connector here too, and it updates by itself.

1. Open **Plugins** in the left sidebar.
2. Click **Add** (top right), then **Add a marketplace**.
3. In **Source** type `iDecideAI/myidecide-builder` and click **Add marketplace**. Leave the other boxes empty.
4. Under **iDecide**, open **myiDecide Builder** and click **Connect**. That adds the plugin; it does NOT sign
   you in to the connector (seen 2026-12-24: after Connect the server read "Tools unavailable").
5. On the plugin's page, click the gear beside **Myidecide** under MCP servers. In the list that opens, find
   **myidecide** under "From plugins", click **Authenticate**, sign in with your myiDecide login and allow access.
6. Start a new chat, type `@` and choose **myiDecide Builder**.

If the plugin is installed and the tools are still missing, step 5 is almost always what was skipped.

## ChatGPT on the web (chatgpt.com)

On the web the connector is added by hand, once. The skill is a separate download.

1. Open **Plugins** in the left sidebar.
2. Click **Add** (top right), then **Add custom MCP server**.
3. **Name:** `myiDecide`. **Connection:** leave it on **Server URL** and paste `https://mcp.myidecide.com/mcp`.
   **Authentication:** leave it on **OAuth**.
4. Tick **I understand and want to continue**, then click **Create as a plugin**.
5. Sign in with your myiDecide login when the window opens, and allow access.
6. Start a new chat, type `@` and choose **myiDecide Builder**.

If the skill itself is missing on the web (the person is reading these steps somewhere else): download the
ChatGPT web file from `https://idecide.com/myidecide-builder`, then **Plugins**, **Add**, **Upload plugin
archive**, and choose the file.

## Another app

Any app that takes a remote MCP server (a "custom connector"): add one named `myiDecide` with the address above,
sign-in by OAuth, then start a new chat.

## When the tools are old

The connector changes often and an app can keep an old copy of its tool list.

- **Claude:** Customize (or Settings), Connectors, myiDecide: disconnect and connect again. Then a NEW chat.
- **ChatGPT desktop app:** on the Plugins page click the refresh arrows beside the search box; if the tools are
  still old, open myiDecide Builder and reconnect myiDecide. Then a NEW chat.
- **ChatGPT on the web:** Plugins, open the **myiDecide** connector, refresh or reconnect it. Then a NEW chat.

A chat keeps the tool list it started with, so the new chat is not optional.

## Two myiDecide connectors

It happens when the plugin brought the connector and one was also added by hand. Keep ONE: the plugin's in
Claude and in the ChatGPT desktop app; the hand-added one on the ChatGPT web. Remove or switch off the other on
the Plugins or Connectors page, then start a new chat.
