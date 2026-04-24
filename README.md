# Awesome DESIGN.md

A curated collection of `DESIGN.md` files inspired by public, developer-focused, product, design and consumer websites.

`DESIGN.md` is a plain Markdown design-system document that AI coding and design agents can read before generating UI. Each entry in this repository captures the visual language of a site in a format that is easy to copy into another project.

## Overview

The repository contains 50+ design-system references under `design-md/`. Each site folder includes the agent-readable design document plus browser previews that show the palette, typography, components and surface treatment described by the file.

These files are not official brand design systems. They are practical references extracted from publicly visible websites to help AI agents produce more consistent UI.

## What Is Inside

Each design folder typically contains:

| File | Purpose |
| --- | --- |
| `DESIGN.md` | Design-system reference for AI agents |
| `README.md` | Short entry-specific overview |
| `preview.html` | Light-mode token and component preview |
| `preview-dark.html` | Dark-mode token and component preview |

The `DESIGN.md` files usually cover:

- Visual theme and atmosphere
- Color palette and semantic roles
- Typography rules
- Component styling
- Layout principles
- Depth, elevation and surface behavior
- Do's and don'ts
- Responsive behavior
- Agent prompt guidance

## How to Use

1. Choose a folder in `design-md/`.
2. Copy that folder's `DESIGN.md` into your project.
3. Ask your AI agent to use it as the visual reference for the UI you are building.

Example:

```text
Use DESIGN.md as the visual reference for this dashboard. Build the page with the same typography, color roles, component density and spacing rules.
```

## Collection

The collection is organized by source site. Examples include:

- AI and machine learning: `claude`, `cohere`, `elevenlabs`, `mistral.ai`, `ollama`, `replicate`, `together.ai`, `x.ai`
- Developer tools and platforms: `cursor`, `expo`, `linear.app`, `mintlify`, `posthog`, `raycast`, `sentry`, `supabase`, `vercel`, `warp`
- Infrastructure and cloud: `clickhouse`, `hashicorp`, `mongodb`, `sanity`, `stripe`
- Design and productivity: `airtable`, `cal`, `figma`, `framer`, `miro`, `notion`, `pinterest`, `webflow`
- Fintech, crypto and consumer brands: `coinbase`, `kraken`, `revolut`, `wise`, `airbnb`, `apple`, `bmw`, `ibm`, `nvidia`, `spotify`, `uber`

Browse the full set in [`design-md/`](design-md/).

## Project Structure

```text
.
├── design-md/
│   └── <site>/
│       ├── DESIGN.md
│       ├── README.md
│       ├── preview.html
│       └── preview-dark.html
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for contribution guidelines.

In short:

- Open an issue before requesting or changing a design reference.
- For improvements, compare the current `DESIGN.md` against the live public site.
- Update previews when changed tokens affect the rendered examples.
- Open a PR with the before/after rationale.

## License

MIT License. See [`LICENSE`](LICENSE).

All design references are provided as-is without warranty. The extracted tokens and descriptions represent publicly visible CSS values and design behavior; this repository does not claim ownership of any site's visual identity.
