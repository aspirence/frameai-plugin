# frameAI for Claude

Make short videos in frameAI's code-rendered styles, right in Claude. Describe your video, pick a style, and Claude writes, animates,
voices and renders it in its own workspace, then hands you the file. frameAI is a subscription from
[fps.video](https://fps.video/frameai): this plugin connects Claude to it.

## Add it

**Claude (web and desktop apps):** Customize → Plugins → add the marketplace `aspirence/frameai-plugin`, install **frameAI**, then press
**Connect** and sign in with your fps.video account. Start a new chat and ask for a frameAI video.

**Claude Code:**

```sh
claude plugin marketplace add aspirence/frameai-plugin
claude plugin install frameai@fps-video
```

Then run `/mcp`, choose **frameai** and sign in.

You can also add only the connector: Settings → Connectors → Add custom connector, URL `https://fps.video/mcp`.

## What's inside

- `skills/frameai`: how Claude uses frameAI, and how it checks the setup step by step when something doesn't work.
- `.mcp.json`: the frameAI connector at `https://fps.video/mcp`. You sign in with your fps.video account; every time Claude uses it,
  fps.video checks that your plan is active, then gives Claude a read-only download link for the frameAI library that works for an hour.

## Your data

The connector knows which fps.video account signed in. fps.video records when a download link was given out, and the last setup check
Claude sent (tool versions and error messages from its workspace), to help if you contact support. Disconnect any time in Claude, or in
your account at fps.video (Settings → frameAI in Claude). See [fps.video/privacy](https://fps.video/privacy).

## Help

[fps.video/contact](https://fps.video/contact)

MIT licensed: see [LICENSE](LICENSE).
