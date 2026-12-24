# myiDecide Builder

Builds and edits **interactive myiDecide presentations** from a conversation. A myiDecide presentation
branches: viewers choose what they watch, menus open into topics, questions branch on the answer, and every path
ends at a call to action. The plugin's one skill, `myidecide-builder`, runs the intake, researches the brand,
writes the script, designs every slide, places stock video and animated icons, records the narration, wires the
menus and buttons, tracks viewer choices and checks its own work. It also edits presentations you already have.

## Use it

- Claude: type `/myidecide-builder`, or simply ask for a myiDecide presentation.
- ChatGPT: `@myiDecide Builder`.

## Setup

You need a myiDecide account ([idecide.com](https://idecide.com)). The plugin brings the **myiDecide connector**
with it (`https://mcp.myidecide.com/mcp`). The first time, your app asks you to connect it and you sign in with
your own myiDecide login. Step-by-step instructions for each app:
[idecide.com/myidecide-builder](https://idecide.com/myidecide-builder).

## Where your data goes, and which AI writes what

- **One service.** The plugin sends data only to iDecide's own myiDecide connector, `mcp.myidecide.com`, run by
  iDecide Interactive, the company that runs myiDecide. Sign-in is OAuth with your
  myiDecide account, on iDecide's own sign-in page. The plugin ships no key, reads no credential from your
  computer and stores no password.
- **What is sent.** Only what a presentation needs: the slide text, narration lines, layout and settings, the web
  address of a logo or picture you want placed, and files you choose to add. It goes into your own myiDecide
  account.
- **Your AI app designs the slides.** Claude (or ChatGPT) writes the script and designs each slide itself.
- **Two results come from other AI models, both run by iDecide Interactive on its myiDecide platform:**
  1. **Voice-overs.** The narration text of each slide is turned into audio by a text-to-speech AI model.
  2. **AI Builder**, myiDecide's own AI. Used only when you ask for it by name; it then writes a script or
     builds slides from your answers and counts against your myiDecide AI allowance. Otherwise it is not called.
- **Since version 2.3.22** the plugin works through this connector. Earlier versions drove the myiDecide Builder
  at `my.idecide.com` in your browser, signed in to the same myiDecide account. The company and the account are
  the same; the address the plugin talks to is new.

Privacy policy: [idecide.com/policies/#sec12](https://idecide.com/policies/#sec12) ·
Terms: [idecide.com/policies/#sec1](https://idecide.com/policies/#sec1) ·
Help: [idecide.com/myidecide-builder#help](https://idecide.com/myidecide-builder#help)
