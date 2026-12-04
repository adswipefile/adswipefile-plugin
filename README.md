# Ad Swipe File plugin

Creative strategy in Claude, ChatGPT and Codex: your AI agent writes briefs,
ad concepts, hooks and angles, and maps your competitors, from the real
winning ads in [Ad Swipe File](https://adswipefile.com), citing each one.

Ad Swipe File files real ads by brand, niche (industry) and format (UGC,
before and after, testimonial, comparison…), each with its audiences and
copy. This plugin connects your AI assistant to the library over MCP and adds
skills that tell it how to research competitor ads, read hooks and angles,
and cite every ad it uses.

## What you can ask

- "What ads is Liquid Death running? Sum up its hooks and angles."
- "Show me winning UGC ads from skincare brands, with their hooks."
- "Find ads about protein powder."
- "Find testimonial ads for supplements and write 3 hooks for my product."
- "Compare the ads of my competitors and tell me which angles nobody runs."
- "Show me the ads I've saved and what they have in common."
- "What have the brands I follow launched this week?"
- "Which hooks and formats are rising in skincare ads?"
- "Write my weekly competitor review."
- "Map my competitors, then give me 5 ad concepts for my product with reference ads."
- "Audit this ad and tell me what to fix."

## What is in here

| Path | |
| --- | --- |
| `plugin.json`, `mcp.json` | The plugin in the [Agent Plugins](https://agent-plugins.org) format, for ChatGPT, Codex and other clients |
| `.codex-plugin/plugin.json` | Codex manifest |
| `.claude-plugin/plugin.json` | Claude plugin manifest |
| `.claude-plugin/marketplace.json` | Root marketplace entry (at the repo root here, re-rooted at `./` in the public repo) |
| `.cursor-plugin/`, `.grok-plugin/` | Cursor and Grok manifests (generated for the public repo) |
| `.mcp.json` | The remote MCP server, `https://adswipefile.com/api/mcp` |
| `skills/` | Twenty skills. Using the library: `get-started`, `find-winning-ads`, `competitor-ads`, `competitor-landscape`, `write-hooks-from-ads`, `review-saved-ads`. Creative strategy, with the library as evidence: `creative-strategy` (start here), `map-competitors`, `track-competitor-ads`, `weekly-competitor-review`, `map-personas`, `generate-ad-concepts`, `concepts-by-tomorrow`, `clone-winning-ad`, `we-need-new-ads`, `creative-sprint`, `pick-creative-mechanic`, `audit-ad-creative`, `teach-ad-breakdown`, `record-creative-learning` |
| assets/ | Icon and logo |

The skills are plain Markdown instructions. The plugin ships no scripts, hooks
or executables and installs no packages.

## Install

**ChatGPT**: use the root `plugin.json` and `mcp.json`.

**Claude Code**

```bash
claude plugin marketplace add adswipefile/adswipefile-plugin
claude plugin install adswipefile@adswipefile
```

**Codex**: install from this repository; it reads `.codex-plugin/plugin.json`.

**Any MCP client, without the skills**

```bash
claude mcp add --transport http adswipefile https://adswipefile.com/api/mcp
```

On claude.ai or ChatGPT, add `https://adswipefile.com/api/mcp` as a custom
connector. Setup for other clients: https://adswipefile.com/docs/mcp.

## Sign-in and the data it sends

Connecting opens a browser sign-in to your Ad Swipe File account (OAuth 2.1).
An Ad Swipe File account is required; there is no API key to copy. The plugin asks for read
access to the ad library, your saved ads, followed brands, boards, briefs, own brand and workspaces (`mcp:read`), and for permission to change your saves, notes, follows, boards, briefs and own brand (`mcp:write`). Most tools read. The write tools save or unsave an ad and note
it, follow or unfollow a library brand, create, rename or delete a board, turn
a board's share link on or off, put an ad on a board or take it off, write or update creative briefs (with version history), update your workspace's own brand profile, and send
the team a feedback report, only when you ask; they change nothing outside
your account and the report you send. A connection approved before the write
tools reads only: reconnect and approve again to use them.

The plugin talks to one server, `adswipefile.com`. When the assistant calls a
tool, the tool's arguments, such as a search query or a brand, niche or format,
are sent to that server. Ad Swipe File logs basic operational telemetry in its
product analytics (PostHog) — the tool name, non-sensitive parameters (free-form
text such as briefs, notes and long queries is omitted), timing, outcome, error
status, the AI client's name and version, and your account identifier — to run
and improve the service. It does not record the rest of your conversation or the
results it sends back, and nothing from your machine is sent. Call logs are kept
24 months, then deleted, or sooner if you delete your account. See the [privacy
policy](https://adswipefile.com/privacy).

## Scope

Ad Swipe File is a reference library of ad creative. It holds no spend, reach or
performance figures, cannot create, run or buy ads, and does not generate
images or video. It is a curated collection, not every ad that exists.

## Support

[adswipefile.com/contact](https://adswipefile.com/contact) or
hello@adswipefile.com. Report security issues to the same address.
