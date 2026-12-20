# Frame SVG for Google Antigravity

Render animated SVG (SMIL + CSS) into MP4 or PNG video — up to 4K and
240 FPS — directly from Antigravity chat. This plugin bundles the hosted
Frame SVG MCP server with a skill that teaches agents how to author
clean, renderable animated SVGs.

- Website & playground: https://framesvg.dev
- Documentation: https://framesvg.dev/docs/mcp-server
- Support: https://framesvg.dev/support

## What's included

| Component | Description |
| --- | --- |
| MCP server `framesvg` | `render_svg`, `list_plans`, and `get_usage` tools at `https://mcp.framesvg.dev/mcp` (streamable HTTP, OAuth) |
| Skill `framesvg` | Authoring rules for SMIL + CSS animated SVGs: viewBox sizing, durations, `repeatCount`, transparency, and render-parameter choices — plus copy-paste recipes (`references/recipes.md`) and a `check-svg.mjs` validator script |
| Subagent `svg-animator` | Specialist agent that authors animated SVGs and renders them with Frame SVG |
| Rule `animated-svg-rendering` | Guardrails loaded when working with animated SVG files: self-contained markup, even MP4 dimensions, plan caps |

## Setup

Install the plugin, then connect the MCP server when prompted — sign-in
happens in your browser via OAuth (dynamic client registration, no API
key to paste). Accounts are free to create; rendering via the API
requires a paid plan (Starter $5 / ₹499, Growth $15 / ₹1,499), and the
free playground at https://framesvg.dev renders up to 720p / 10s with no
account.

```bash
# From Antigravity CLI, after publication:
agy plugin install framesvg@antigravity-plugins-partners
```

Open in Antigravity:
[Frame SVG](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/framesvg)

## Tools

- **`render_svg`** — render SVG markup to MP4 or PNG. Options: `width`,
  `height` (infer from the viewBox when omitted; even numbers required
  for MP4), `fps` (1–240, default 60; above 60 charged proportionally),
  `duration` (seconds), `format` (`mp4` | `png`), `transparent`
  (PNG alpha).
- **`list_plans`** — plans, prices, and caps.
- **`get_usage`** — your plan, wallet balance, monthly usage, and the
  resolution/FPS limits that apply to your account.

The prepaid wallet is charged in money per output minute on successful renders only — $0.03/min at 720p, $0.09/min at 1080p, $0.18/min at 4K (₹3/₹9/₹18), minimum $0.01/₹1 per render:
`duration × per-second rate × resolution multiplier × fps multiplier`
(720p ×1, 1080p ×3, 4K ×6; fps above 60 scales as fps ÷ 60).

For long renders (4K, high FPS, long clips) beyond a single MCP call,
use the async REST jobs API: `POST https://api.framesvg.dev/v1/render/jobs`,
poll the job, then download the result. See
https://framesvg.dev/docs/api-reference

## Example prompts

- "Render this animated SVG to MP4 with Frame SVG"
- "Make a 5-second looping banner animation and render it at 1080p"
- "Which Frame SVG plans are available and what do they cost?"
- "How much is in my Frame SVG wallet?"

## Skill

The bundled `framesvg` skill (invocable as `/framesvg`) teaches agents
to write self-contained SMIL + CSS SVGs that render deterministically:
matching `viewBox` to output aspect, `dur`/`repeatCount` timelines that
fill the requested clip length, first-frame-safe static attributes,
opaque backgrounds for MP4 vs. `transparent` PNG output, and plan-aware
resolution/FPS choices.

## Development

```bash
agy plugin validate --strict .
agy plugin install .
```

## Links

- Privacy Policy: https://framesvg.dev/privacy
- Terms of Service: https://framesvg.dev/terms
- Support: https://framesvg.dev/support
