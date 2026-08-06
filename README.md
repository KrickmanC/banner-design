# Banner Design for Codex

An offline, instruction-only Codex skill for planning, designing, adapting, exporting, and reviewing clear, brand-consistent banner families across digital and print formats.

## What it covers

- Social headers, covers, and advertising creative
- Website heroes and campaign graphics
- Event signage and print banners
- Multi-size creative families and adaptation rules
- Typography-led composition and art direction
- Safe zones, crop resilience, hierarchy, and CTA treatment
- Offline HTML and CSS composition guidance
- Export specifications and production QA

## Install in Codex Windows App

1. Download or clone this repository.
2. Copy the repository folder to `C:\Users\<username>\.codex\skills\banner-design`.
3. Reopen Codex Windows App so the skill is discovered.
4. Invoke it with `$banner-design`.

No generators, remote assets, packages, scripts, or external services are required.

## Example prompts

### Create a campaign family

> Use $banner-design to plan one campaign concept across a 1440x600 website hero, 1200x628 ad, 1080x1080 social post, 1080x1920 story, and 1920x1080 event screen. Define hierarchy, safe zones, copy limits, and adaptation rules.

### Design a typography-led hero

> Use $banner-design to define a typography-led website hero for a premium B2B launch. Provide headline options, composition logic, CTA hierarchy, responsive crop behavior, and accessible contrast targets.

### Review production readiness

> Use $banner-design to review these banner variants for brand consistency, legibility, crop resilience, platform safe zones, print resolution, color mode, bleed, and export naming.

## Operating model

The skill uses user-provided goals and authorized local materials. It asks for confirmation before file changes and avoids network services, external APIs, dependency installation, environment variables, secrets, remote assets, executable helpers, and supplementary data files.

## Repository contents

- [`SKILL.md`](SKILL.md) - complete Codex instructions
- [`agents/openai.yaml`](agents/openai.yaml) - Codex UI metadata
- [`LICENSE`](LICENSE) - MIT License

## License

MIT
