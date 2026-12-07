---
name: frameai
description: Make a short video (a film, reel or explainer) in one of frameAI's code-rendered styles, for people who subscribe to frameAI at fps.video. Use when the user asks for a frameAI video, a film in a frameAI style, or to set up, check or fix frameAI.
---

# frameAI

frameAI is a library of video styles from fps.video. Each video is built in code (HTML, canvas, three.js, with Python audio tools)
and rendered in your own sandbox: in a Claude chat (web, desktop app or phone) that's the sandbox in the cloud where you run code,
never the user's computer, so don't use tools that reach their computer or ask them to add a folder. It needs the user's fps.video
subscription; the frameAI connector checks it every time.

## Making a video

1. Call `frameai_setup` (a tool of the frameAI connector) and follow what it returns. On an active plan it gives you a command that
   downloads the library into your sandbox; the library's own `plugin/skills/frameai/SKILL.md` then has the steps for making the
   film, including notes for a cloud workspace. (If the user pasted their fps.video prompt instead, its
   `https://fps.video/frameai/chat/…` address gives the same steps: open it with your web fetch tool.)
2. Before you make anything, ask the user what the library's SKILL.md says to ask (the story, length and format, language, style,
   voice, music, their own material, the ending), the way it says: as options they can click or tap. Wait for their answers, then show
   them the plan and the script, render only once they say go, and give them the finished video as a file. Don't fill a gap with a
   choice they haven't seen.

The download command holds a read-only link that works for an hour. If git refuses it later (to update, or in a new chat), call
`frameai_setup` again for a fresh one. Never show that link to the user or save it anywhere else.

## When frameAI isn't working

Go through these checks in order and stop at the first one that fails. Fix it yourself when you can. Otherwise give the user that one
fix, in words close to the ones below, and wait for them before going on. Don't list every possible problem at once.

1. **frameAI is in this chat.** You don't have the `frameai_setup` tool: the connector isn't connected, or is off for this chat.
   Tell the user: "frameAI isn't connected in this chat. In Claude, open Customize, then Plugins, find frameAI and press Connect, then
   sign in with your fps.video account. If it already shows as connected, turn frameAI on for this chat in the tools menu of the
   message box. Then ask me again." (In Claude Code: "Run /mcp, choose frameai and sign in.")
2. **Signed in to fps.video.** Calling the tool fails with an authorization error, or Claude asks to reconnect it. Tell the user:
   "Please reconnect frameAI: in Claude, open Settings, then Connectors, then frameAI, disconnect it and connect again, signing in with
   the fps.video account that has your plan."
3. **The plan is active.** `frameai_setup` says when it isn't, and gives the words to use. Pass them on as they are.
4. **fps.video can hand out downloads.** `frameai_setup` or `frameai_check` says the problem is on fps.video's side. Tell the user:
   "frameAI's download service has a problem on fps.video's side. They've been notified; please try again in a little while."
5. **Code can run in this chat.** You can't run code. Tell the user: "To make videos I need to run code. In Claude, open Settings,
   then Capabilities, and turn on Code execution and file creation. Then start a new chat and ask again."
6. **Your workspace reaches GitHub.** Run `git ls-remote https://github.com/aspirence/frameai-plugin.git HEAD`. If it can't resolve or
   connect, or a proxy refuses it, tell the user: "My workspace can't reach GitHub, where frameAI downloads from. In Claude, open
   Settings, then Capabilities, and under code execution let it reach the internet: allow the standard download sites (they include
   GitHub) or add github.com. If your organization manages Claude, ask its admin to allow github.com. Then start a new chat."
7. **frameAI downloads.** The `git clone` from `frameai_setup` fails with "Authentication failed", "not found" or a 403: call
   `frameai_setup` again and retry once. If it fails again, call `frameai_check` with the error and tell the user it's on fps.video's
   side (the words in check 4).
8. **The tools are ready.** In the frameai folder, run `sh plugin/skills/frameai/scripts/setup.sh doctor` and follow its `FIX:` lines
   one at a time. Most are fixed by `sh plugin/skills/frameai/scripts/setup.sh deps`: where the browser or ffmpeg can't be downloaded
   the usual way, it installs frameAI's own from npm and PyPI.

`frameai_check` runs checks 2 to 4 on fps.video's side and lists 5 to 8 for you. Call it whenever you're unsure where the problem is,
and once more at the end with what you saw in its `workspace` field, so fps.video's support can see it if the user contacts them.
