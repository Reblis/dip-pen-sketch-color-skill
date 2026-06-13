# dip-pen-sketch-color — a Claude Code skill by [Reblis.com](https://reblis.com)

Turn any photo into a rough old-school **dip-pen ink sketch with loose marker color**:

```
dip-pen-sketch-color /path/to/photo.jpg
```

![source → outline → color](example.jpg)

*(The right panel is what this skill produces. The middle panel is the [ink-only sibling](https://github.com/Reblis/dip-pen-sketch-outline-skill).)*

The "Philly sketch" TikTok/CapCut look: scratchy dip-pen, nib-and-India-ink linework with loose alcohol-marker (Copic-style) color streaked on top — flat, patchy fills that bleed outside the lines — and the subject lifted onto blank sketchbook paper. Deliberately rough, not a clean illustration.

## Install

```bash
git clone https://github.com/Reblis/dip-pen-sketch-color-skill ~/.claude/skills/dip-pen-sketch-color
```

Restart Claude Code (or start a new session) so the skill registers, then run it on any photo path or image URL.

## Requirements

This skill calls an AI image-editing model — it is **not** local/free:

- **[Claude Code](https://claude.com/claude-code)**
- **A connected [fal.ai](https://fal.ai) MCP server with credits.** The skill runs **`fal-ai/nano-banana-2/edit`** — Google's **Nano Banana 2** image-editing model, served through fal.ai. It's the part that preserves the subject's likeness while restyling. **Cost ≈ $0.03–0.04 per image.**
- `curl` and **ImageMagick** (`convert`) for fetching and resizing.
- *Optional, free:* a connected **nanobanana / Gemini MCP** runs the same Nano Banana model family at no cost — but its free tier is frequently rate-limited, which is why fal.ai is the default path.

## What you get

- **One image** — ink sketch with loose marker color on blank white paper.
- **Background removed** — just the subject on empty paper.
- **Likeness preserved** — faces, expressions, hair, and clothing stay recognizable.
- **Authentic marker feel** — limited palette, streaky fills bleeding past the ink.

## Related skills

- **[dip-pen-sketch-outline](https://github.com/Reblis/dip-pen-sketch-outline-skill)** — the same look in pure black ink, no color.
- **[dip-pen-sketch-combo](https://github.com/Reblis/dip-pen-sketch-combo-skill)** — outputs both outline and color with stroke-for-stroke matching lines.

## Inputs

A local image path, a direct image URL, or — for Instagram/Facebook/Pinterest links (web pages, not images) — the skill downloads the photo first.

## Credit

Built by [Reblis.com](https://reblis.com). Uses Google's Nano Banana 2 via [fal.ai](https://fal.ai). MIT licensed.
