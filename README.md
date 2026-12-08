# swiftui-microinteractions &nbsp; [Try on Device](https://testflight.apple.com/join/jZXzPNEf)

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![skills.sh installs](https://skills.sh/b/iAmVishal16/swiftui-microinteractions)](https://www.skills.sh/iamvishal16/swiftui-microinteractions)
[![Skill Stars](https://img.shields.io/github/stars/iAmVishal16/swiftui-microinteractions?style=flat&label=skill+stars)](https://github.com/iAmVishal16/swiftui-microinteractions/stargazers)
[![legendary-Animo](https://img.shields.io/github/stars/iAmVishal16/legendary-Animo?style=flat&label=legendary-Animo+⭐)](https://github.com/iAmVishal16/legendary-Animo/stargazers)

Premium SwiftUI animation and interaction skills for AI coding agents — generate production-ready micro-interactions from plain English prompts.

Built from [legendary-Animo](https://github.com/iAmVishal16/legendary-Animo): 84 hand-crafted SwiftUI animation demos.

---

## swiftui-microinteractions

Generate premium SwiftUI animations in the legendary-Animo style — spring physics, CoreHaptics, glass morphism, and complete compilable files — from a plain English description.

```
/swiftui-microinteractions iOS toggle but the track floods with liquid when switched
/swiftui-microinteractions a notification card you can rip apart by pulling both edges
/swiftui-microinteractions edit ViscousButtonView.swift — increase tear threshold to 160pt
```

Each prompt writes a complete `.swift` file directly to your project. Supports both create and edit modes.

<table align="center" width="100%">
  <tr>
    <td width="33%"><img src="docs/demo/demo-1.gif" width="100%" alt="Demo 1" /></td>
    <td width="33%"><img src="docs/demo/demo-2.gif" width="100%" alt="Demo 2" /></td>
    <td width="33%"><img src="docs/demo/demo-3.gif" width="100%" alt="Demo 3" /></td>
  </tr>
  <tr>
    <td width="33%"><img src="docs/demo/demo-4.gif" width="100%" alt="Demo 4" /></td>
    <td width="33%"><img src="docs/demo/demo-5.gif" width="100%" alt="Demo 5" /></td>
    <td width="33%"><img src="docs/demo/demo-6.gif" width="100%" alt="Demo 6" /></td>
  </tr>
</table>

---

## Want More? Try Pro

**swiftui-microinteractions-pro** is a licensed, private superset of this skill — everything above, plus premium-exclusive patterns:

- Morphing pill ↔ circle player FABs (single-view-tree morph, never `if/else` cross-fade)
- Scratch-to-reveal Canvas masks (coupon/reward flows)
- Photos-style hero-zoom context menus
- Telegram-style chat reaction menus with animated-GIF reaction trays
- Grab-and-fling hand-integrated physics badges

```
/swiftui-microinteractions-pro a morphing music player with a pill↔circle mini-player
```

[See Pro →](https://vishalpaliwal.vercel.app/skills/swiftui-microinteractions-pro)

---

## Who This Is For

- iOS developers who want premium micro-interactions without spending days on physics tuning
- Designers prototyping gesture-driven interactions in SwiftUI
- Teams who want consistent animation quality across their app
- Anyone who wants to ship the kind of interactions that make users say "how did they do that?"

---

## Installation

### Option A: skills.sh CLI

```bash
npx skills add iAmVishal16/swiftui-microinteractions
```

Then use in your agent:
```
/swiftui-microinteractions iOS toggle but the track floods with liquid when switched
```

[View on skills.sh →](https://www.skills.sh/iamvishal16/swiftui-microinteractions)

### Option B: Claude Code Plugin

**Add to your `.claude/settings.json`:**

```json
{
  "enabledPlugins": {
    "swiftui-microinteractions@iamvishal16-skills": true
  },
  "extraKnownMarketplaces": {
    "iamvishal16-skills": {
      "source": {
        "source": "github",
        "repo": "iAmVishal16/swiftui-microinteractions"
      }
    }
  }
}
```

**Or via Claude Code CLI:**
```
/plugin marketplace add iAmVishal16/swiftui-microinteractions
/plugin install swiftui-microinteractions@iamvishal16-skills
```

### Option C: Manual Install

```bash
curl -o ~/.claude/commands/swiftui-microinteractions.md \
  https://raw.githubusercontent.com/iAmVishal16/swiftui-microinteractions/v1.25.2/SKILL.md
```

Skill is then available as `/swiftui-microinteractions` in any Claude Code session.

### Option D: Install With Any AI Agent

No CLI to learn: paste this into any agentic coding tool (Claude Code, Cursor, Windsurf, Copilot agent, Codex CLI) and it installs the skill for itself.

```
Install the swiftui-microinteractions skill for yourself.

1. Fetch https://raw.githubusercontent.com/iAmVishal16/swiftui-microinteractions/v1.25.2/SKILL.md
   with curl (or your shell) so the file lands byte-exact — do not retype,
   summarize, or reformat it.
2. Save it where you read your own instructions from:
     Claude Code     → ~/.claude/skills/swiftui-microinteractions/SKILL.md
     Cursor          → .cursor/rules/swiftui-microinteractions.mdc
     Windsurf        → .windsurf/rules/swiftui-microinteractions.md
     GitHub Copilot  → append to .github/copilot-instructions.md
     anything else   → append to AGENTS.md in the repo root
3. Confirm the install by printing the "swiftui-microinteractions vX.Y.Z"
   line from the file you saved.

From now on, when I describe a SwiftUI animation, follow that file's rules
precisely and write a complete, compilable .swift file.
```

Once it's installed, just describe what you want:

```
iOS toggle but the track floods with liquid when switched
```

```
a notification card you can rip apart by pulling both edges
```

```
a capsule that morphs into a red circle toggle with rubber-band physics
```

**Pinned to a reviewed release.** The install URLs above point at the `v1.25.2` release tag, so you get exactly the file that was reviewed and tagged — never whatever is on `main` at the moment you install. To upgrade, swap the tag for a newer one from [Releases](https://github.com/iAmVishal16/swiftui-microinteractions/releases) after reading its CHANGELOG entry. Installing from `main` gives you unreleased changes; avoid it unless you've reviewed them.

> **Why it works:** `SKILL.md` is the whole skill in one file — spring presets, haptic grammar, visual DNA, metaball recipes, code rules — and it already carries the `name` / `description` frontmatter Claude Code expects, so dropping it in place is the entire install.

---

## What's Inside

The skill encodes the full legendary-Animo aesthetic without requiring knowledge of the codebase:

- **Spring physics library** — 7 tuned presets (snap, pop, settle, morph, stiff, dial) with exact `response` + `dampingFraction` values
- **Haptic grammar** — 4-event ladder tied to interaction phases (drag start, threshold cross, commit, destroy)
- **Visual DNA** — dark background, glass morphism surfaces, 7-level opacity hierarchy, two-tone gradient system
- **Liquid metaball pattern** — `Canvas` + `.blur()` + `.contrast()` + `.blendMode(.screen)` recipe
- **Multi-phase animation chains** — stacked `DispatchQueue.main.asyncAfter` for choreographed sequences
- **State architecture tiers** — Simple (2–4 `@State`) / Medium (5–8) / Complex (10+) with property type rules
- **Code structure law** — mandatory `MARK` layout, camelCase tokens, no magic numbers
- **Create + Edit modes** — generates new files or modifies existing ones, writes directly to disk

---

## Skill Structure

```
swiftui-microinteractions/   ← repo root
  SKILL.md
  README.md
  CHANGELOG.md
  LICENSE
```

Single-skill repo: `SKILL.md` lives at the repo root, indexed by skills.sh as `iamvishal16/swiftui-microinteractions`.

---

## Contributing

Contributions welcome. Open a PR to improve the skill content, add new animation patterns, or fix incorrect physics values.

---

## About

Built by [Vishal Paliwal](https://twitter.com/iamvishal16_ios) — iOS developer and creator of [legendary-Animo](https://github.com/iAmVishal16/legendary-Animo).

Support the work: [Patreon](https://www.patreon.com/c/iamvishal16)

---

## License

MIT License. See [LICENSE](LICENSE) for details.
