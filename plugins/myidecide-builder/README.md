# myiDecide Builder — a Claude plugin

Build and edit **interactive myiDecide presentations** by talking to Claude.

[myiDecide](https://idecide.com) is a platform for presentations that branch. A
myiDecide presentation is not a linear deck: viewers *choose* what they watch —
menus open into topics, questions branch on the answer, and every path ends at a
call to action. This plugin teaches Claude to design for that, then build it —
writing the script, composing the slides, sourcing stock footage, generating the
narration and wiring the menus and buttons, working directly in the myiDecide
Builder — the platform's own authoring app at my.idecide.com — while you
watch. Every slide is designed for its own content — this plugin composes
from scratch and uses no layout library, so each presentation looks like
itself rather than like a template.

## Install

**In the Claude desktop app.** There are two things to add: the *marketplace*,
then the *plugin* on it. Missing the second step is the usual reason nothing
appears.

1. Open **Plugins** in the left sidebar
2. Click **Add** at the top right → **Add marketplace**
3. Choose **Add from a repository** — not *Browse Anthropic sources*
4. Paste `https://github.com/iDecideAI/myidecide-builder`, turn on
   **Sync automatically**, then click **Sync**
5. **Open “myiDecide Builder” — it appears when the sync finishes — and click
   Add.** Syncing the marketplace on its own installs nothing
6. Click **Try in chat**. It opens a new chat with the skill already in the
   message box; if the box shows a **Chat | Cowork** switch, choose **Cowork**.
   Later, start a new chat, type `/idecide` and pick
   **idecide-presentation-builder**

**A walkthrough with screenshots of every screen:**
[idecide.com/claude](https://idecide.com/claude)

<details>
<summary>Installing from Claude Code instead</summary>

```
/plugin marketplace add iDecideAI/myidecide-builder
/plugin install myidecide-builder@idecide
```

Same plugin, same marketplace. **Cowork is the supported way to run it** — that
is what we test against and what the walkthrough covers. These commands are here
because you are reading this on GitHub.
</details>

**Installed a while ago and it looks out of date?** A marketplace added without
**Sync automatically** stays on the version it first downloaded. On the Plugins
page click **Add → Manage marketplaces**, open the **…** menu beside
*myidecide-builder*, click **Check for updates** and switch on
**Sync automatically**. If the plugin's page still shows an old version, remove
the plugin and add it again.

Updates arrive through the marketplace when we publish a new version. A plugin
added with *Upload plugin* is a fixed copy and cannot update itself, which is
why the steps above use a marketplace.

## What you need

- A **myiDecide account**, signed in. For a new presentation that is all you
  need — Claude creates it for you. To change one you already have, you give it
  that presentation's address, which looks like
  `https://my.idecide.com/builder/create/<sessionId>`
- **Cowork, in the Claude desktop app** for Mac or Windows, on a paid plan —
  Pro, Max, Team or Enterprise. A free account can add the plugin but cannot
  build with it: Cowork is not on the Free plan. Claude builds by
  driving the myiDecide Builder in a browser, through the Builder's own agent
  API in the page.
- **No Anthropic API key.** It runs on your own Claude subscription.

## Using it

Type `/` and pick the skill, or just say what you want — it starts on its own.
Either way it opens by asking whether you are building something new or editing
a deck you already have. **For something new it creates the presentation
itself** — you do not need to go and make a blank one first. To edit, it asks
for that presentation's address.

For a new build it walks a short questionnaire — what the presentation is for,
who is watching, what they should be able to choose between, where they should
end up — and it will take an existing script, brochure, PowerPoint or logo if
you have one. Hand it a script and it keeps your structure and your wording
rather than inventing its own. Then it writes, builds, and stays open for edits.

To change a deck you already have, give it that deck's address and say what you
want different. It reads the slide before it touches it, and it never redraws
something it did not design.

Claude re-reads the Builder's API reference at the start of every session, so
it builds against the platform as it is today rather than a frozen snapshot.

## Three things to try

Each of these is a complete first message. Sign in to myiDecide first.

1. **Build from a website.** "Build a new myiDecide presentation for my company. Our site is https://example.com — use it for the brand colours, the logo and what we do. Keep it short."
2. **Build from a script you already have.** "Here is my script (attached). Build it as a myiDecide presentation, keep my wording, and give the viewer a main menu with one button per topic."
3. **Change a presentation you already have.** "Open https://my.idecide.com/builder/create/<sessionId>. On the main menu, rename the third button to Pricing and make the voice-over on the Pricing slide shorter."

Claude asks before it creates anything, shows you the plan, and builds in the
Builder tab while you watch. Nothing is published for you: publishing a
presentation stays a button you press in myiDecide.

## If something goes wrong

Every message Claude can show during a build has a plain-English entry, with
what happened and what to do, in
[`references/troubleshooting.md`](skills/idecide-presentation-builder/references/troubleshooting.md).
The walkthrough at [idecide.com/claude](https://idecide.com/claude) covers
installation screen by screen.

## What it reads and writes

Everything this plugin knows is in this repository. `SKILL.md` and the files
under `references/` are the whole of its behaviour — plain Markdown you can
read — and nothing it reads at runtime changes them.

While a build runs, in the browser tab you opened:

- **Reads the Builder's API reference** at `window.aiagent.instructions`: the
  method names and signatures published by the myiDecide Builder. A call
  inventory. It carries no guidance about how Claude should behave.
- **Reads and writes the one presentation you pointed it at**, through that
  same API and your existing myiDecide login. Nothing else in your browser,
  and no other site.
- **Looks the brand up online** when you give it a website: the site itself,
  the brand's public page on brandfetch.com for its colours and logo files
  when you gave no colours of your own, and Wikimedia Commons / worldvectorlogo
  for a vector copy of the logo when you attached none. Plain web reads; no
  account, no key.
- **Sends narration text and footage searches to myiDecide**, which generates
  the audio and fetches the clips server-side and saves them onto your
  presentation — the platform doing what it does when you build by hand.
- **Puts a picture or clip you attach into that presentation's own media
  library**, through the same upload the Builder uses when you add one by
  hand, and places it where you asked. It lives with your presentation on
  myiDecide; the plugin stores nothing of its own.

It needs **no API key** and holds no credentials of its own. Your questionnaire
answers, and any script, brochure or logo you attach, reach Claude in your
conversation exactly the way anything else you type does; the plugin sends them
nowhere else. Data handling on the myiDecide side is covered by the
[iDecide policies page](https://idecide.com/policies/).

## What's inside

| File | What it covers |
|---|---|
| `SKILL.md` | The session flow, and the build and edit procedures |
| `references/aiagent-surface.md` | The Builder's agent API, with worked examples |
| `references/scene-contract.md` | The slide design contract — the vocabulary every slide is designed in |
| `references/composition.md` | Element contract and the design playbook |
| `references/deck-outline.md` | The per-slide plan contract |
| [`platform-facts.txt`](https://idecide.com/claude/references/platform-facts.txt) (online — kept out of the plugin for the directory's size limit) | Verified platform behaviour and footguns |
| `references/script-craft.md` | Writing the narration and on-screen copy |
| `references/test-brands.md` | Prefilled answers for demo builds |
| `references/troubleshooting.md` | Plain-English help for every message you might see, one entry per situation |

Claude loads `SKILL.md` first and pulls a reference in only when it needs it.

## Support

Questions and bug reports: [idecide.com](https://idecide.com) or [hi@idecide.com](mailto:hi@idecide.com)

**Security.** To report a suspected vulnerability in this plugin, email
[hi@idecide.com](mailto:hi@idecide.com). We read those and investigate them.

How the plugin handles your data is set out in section 12 of the
[iDecide policies](https://idecide.com/policies/#sec12).

Licensed for use with the myiDecide platform — see [LICENSE](../../LICENSE).
