<p align="center">
  <img src="assets/logo.png" width="96" height="96" alt="Launch Videos logo">
</p>

<h1 align="center">Launch Videos for Cursor</h1>

<p align="center">
  Direct a launch video for your software product from its website, then let Cursor's agent build it.
</p>

[Launch Videos](https://launchvideos.app) makes product launch videos from a product's real website. This plugin makes
Cursor's agent the director of yours. Give it your product's URL and it writes a **launch film brief** in about 15
seconds: the one sentence the film serves, a music brief with the tempo and where the drop lands, the visual direction,
a timed shot plan with the exact words on screen, a sound plan, a pilot passage to build first, build rules and checks
for a coding agent, and a prompt per shot for AI video tools. The agent saves it as `launch-brief.md` and can build the
film from it right in your project. No account, no API key.

**Install:** [Grok Build Directory listing](https://grok-build.directory/plugins/launch-videos) (Add to Grok Build), or see "Use the server without the plugin" below.

## What you get

- **MCP server** `launch-videos` at `https://launchvideos.app/mcp/cursor` (streamable HTTP, no authentication).
- **Three skills**:
  - `product-launch-video`: script and storyboard, then the full brief.
  - `product-hunt-launch-video`: the video, gallery and upload checklist for a Product Hunt launch.
  - `feature-announcement-video`: a 20 to 30 second feature video and the post that goes with it.

## What you can ask

- "Write a launch video brief for https://my-product.com"
- "Write a vertical brief for Reels announcing our new calendar view, aimed at busy freelancers."
- "Write a 45-second script and storyboard for my product launch video."
- "Plan my Product Hunt launch video and gallery."
- "Build the film from launch-brief.md."
- "Show me some examples of product launch videos."

## Tools

| Tool | What it does | Read-only |
| --- | --- | --- |
| `create_launch_brief` | Reads a public product website and writes the launch film brief. Options: `format` (`landscape` 16:9 or `vertical` 9:16), `launch_type` (`product` or `feature`, with `feature` describing it) and `notes` (audience, tone, length, what to lead with). The same request again returns the same brief. | no |
| `get_launch_brief` | Fetches a brief made earlier. | yes |
| `show_launch_brief` | Shows a brief as a card in clients that support MCP Apps. | yes |
| `list_example_launch_films` | Finished launch films made for real products, with video links. | yes |

## What it runs and what it sends

- **No local code.** The plugin is three skills (Markdown) and one remote MCP server. Nothing is installed or run on
  your machine, and no hooks, rules or commands are added.
- **What leaves your machine:** only what the agent passes to a tool: the product's public website address, and the
  optional format, feature description and notes. Launch Videos reads that public website to write the brief. No
  account, email or API key is asked for.
- Building the film from the brief happens in your project with your own tools; the agent asks before installing
  anything (for example Playwright or ffmpeg).
- Privacy policy: https://launchvideos.app/privacy · Terms: https://launchvideos.app/terms

## Use the server without the plugin

Add it to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "launch-videos": { "url": "https://launchvideos.app/mcp/cursor" }
  }
}
```

## Support

Questions or problems: https://launchvideos.app/contact or films@launchvideos.app.

The same server is also listed for Claude, ChatGPT and other MCP clients:
[Mahad-007/launch-videos-mcp](https://github.com/Mahad-007/launch-videos-mcp).

## License

MIT
