---
name: dip-pen-sketch-color
description: Turn a photo into a rough old-school dip-pen / nib-and-India-ink sketch WITH loose alcohol-marker coloring, on a blank paper background (original background removed). The "Philly sketch" TikTok/CapCut look. Use when the user says "dip pen sketch", "dip-pen-sketch-color", "ink and marker sketch", "philly sketch (color)", "pen sketch with color", or asks to turn a photo into a rough inked sketch with marker color. By Reblis.com.
---

# dip-pen-sketch-color

Converts any photo into a **rough dip-pen ink + marker** illustration: thin scratchy black India-ink nib lines (loose and messy, NOT polished) with loose Copic-style marker color bleeding outside the lines, subject(s) on blank white sketchbook paper with the original background removed. Faces stay recognizable.

This is the color variant. For pure black ink with no color, use **dip-pen-sketch-outline**. For BOTH at once with matching lines, use **dip-pen-sketch-combo**.

## Requirements

- **[Claude Code](https://claude.com/claude-code)**
- **The fal.ai MCP server** connected, with credits. This skill runs **`fal-ai/nano-banana-2/edit`** — Google's **Nano Banana 2** image-editing model, served through fal.ai. It's strong at preserving facial likeness. **~$0.03–0.04 per image.**
- `curl` + ImageMagick (`convert`) for fetching/resizing.
- Optional free alternative: the **nanobanana / Gemini MCP** (`gemini_edit_image`) runs the same model family for free — but its free-tier quota is often exhausted (HTTP 429), so fal is the reliable default.

## Inputs

Resolve the input in **Step 0**:
- **Local path** — e.g. `/tmp/foo.jpg`.
- **Direct image URL** — serves an actual image (`Content-Type: image/*`). Fastest case: hand it straight to fal.
- **Social / page link** (Instagram post, Facebook, Pinterest) — these are HTML pages, not images, and Meta CDN links are signed/expiring and block hotlinking. Download locally first.

## Procedure

0. **Resolve the input to a usable image.**
   - Direct image URL fal can fetch? Probe `curl -sIL "$URL" | grep -iE '^(HTTP/|content-type:)'`; if `200` + `image/*`, you can pass it straight to `image_urls` in Step 3 and skip Steps 1–2.
   - Otherwise download it: `curl -sL -A 'Mozilla/5.0' -o /tmp/_dippen_dl.jpg "$URL" && file /tmp/_dippen_dl.jpg`. If that returns HTML / is blocked (common for Instagram & Facebook), open the post in a browser, grab the real `<img>`/CDN src or screenshot it, and save to disk. That file is `$SRC`.
   - Local path → `$SRC` directly.

1. **Downscale the source** (CMYK→sRGB; ~1024px is plenty and keeps upload fast). *(Skip if passing a direct URL through.)*
   ```bash
   convert "$SRC" -colorspace sRGB -resize 1024x -quality 82 /tmp/_dippen_src.jpg && identify /tmp/_dippen_src.jpg
   ```
   Optionally `Read` `/tmp/_dippen_src.jpg` to tailor the "keep recognizable" clause (subject count, clothing, key features).

2. **Get a URL fal can fetch (`$IMG_URL`).** *(Skip for direct-URL passthrough.)* Use whichever fits your setup:
   - **Upload to fal's CDN (portable, works anywhere):** call `mcp__fal-ai__upload_file` with `/tmp/_dippen_src.jpg` as base64 `data` (the ~1024px file is small) → use the returned `url`.
   - **Your own web server:** if you run one, copy the file into its docroot and use that public URL, e.g. `cp /tmp/_dippen_src.jpg /var/www/<your-site>/_dippen_src.jpg` → `https://<your-site>/_dippen_src.jpg`.

3. **Run the edit** with `mcp__fal-ai__run_model`:
   - `endpoint_id`: `fal-ai/nano-banana-2/edit`
   - `input`:
     - `image_urls`: `[$IMG_URL]` (or the direct passthrough URL from Step 0)
     - `resolution`: `"2K"`, `output_format`: `"jpeg"`
     - `aspect_ratio`: `"auto"` (preserves the photo's shape; override to `3:2`/`2:3`/`1:1` only on request)
     - `prompt`: **the locked prompt below**, with the "keep recognizable" clause adapted to the actual subject(s).

4. **Download the result**, and clean up the uploaded/staged source if you put it on your own server:
   ```bash
   curl -s -o /tmp/<name>_dippen_color.jpg "<RESULT_URL>" && identify /tmp/<name>_dippen_color.jpg
   ```

5. **`Read` the downloaded file** to show the user, report the saved path, and offer tweaks (tighter crop, more/less marker saturation, rougher linework, 4K).

## Locked prompt (color)

> Transform this photo into a ROUGH, loose dip-pen and India-ink sketch with marker coloring. CRITICAL: keep the subject(s) clearly recognizable with their exact same face(s), expression(s), hair, facial hair, pose, sunglasses/accessories, and clothing. Linework: thin black India-INK lines from an old-school DIP PEN / steel nib, drawn fast, ROUGH and SCRATCHY and messy — loose energetic scribbled strokes, overlapping built-up scratchy hatching, uneven wobbly lines, some lines doubled or left incomplete and overshooting, occasional ink splatter dots, a quick raw gesture-sketch feel. Thin nib lines but NOT clean, NOT refined, NOT a polished illustration — deliberately rough and sketchy like a fast unfinished pen doodle. Pure black ink only for the linework. Color: loose alcohol-MARKER coloring (Copic style) on top, flat streaky marker fills that bleed messily outside the lines, visible marker strokes, patchy coverage, limited palette with natural skin tones. Plain blank white sketchbook paper background — remove the original background entirely, just the figure(s) on empty paper.

## Matched-pair mode (outline + color with IDENTICAL linework)

When the user wants **both** a black-and-white version and a colored version that share the *exact same* ink lines, do NOT generate two from scratch — separate runs never match. Build the color **on top of** the finished outline:

1. Run **dip-pen-sketch-outline** first → save e.g. `/tmp/<name>_dippen_outline.jpg`. This is final image #1.
2. Get a fal URL for that outline image (Step 2) and run a second `fal-ai/nano-banana-2/edit` that ONLY adds color, using this **color-on-top prompt** (adapt the palette to the subject):
   > This image is a finished rough black dip-pen ink line sketch. Add loose alcohol-MARKER coloring (Copic style) ON TOP of it. ABSOLUTELY CRITICAL: do NOT change, redraw, move, or clean up ANY of the existing black ink lines, hatching, stippling, or splatter — keep every single pen stroke exactly as it is, in the exact same positions. Only ADD color over the existing drawing: flat streaky marker fills that bleed slightly and messily outside the ink lines, visible marker strokes, patchy uneven coverage, a limited palette with natural skin tones [+ describe key garment colors]. Leave the blank white paper background untouched and white. The result must look like the SAME drawing, just with marker color laid over the identical ink linework.
3. Download as `/tmp/<name>_dippen_colored_from_outline.jpg` → final image #2.

Deliver the **two separate images**. (The dedicated **dip-pen-sketch-combo** skill automates this whole flow including background-matching.)

## Notes

- Keep the marker palette limited and let it spill past the ink — that messiness is the whole look. If output comes back too clean/refined, re-run emphasizing "rougher, scratchier, more wobbly/incomplete lines."
- Always adapt the "keep recognizable" clause to the photo (e.g. "the bald man with stubble in a black shirt", "both people, her off-shoulder top"). Generic clauses drift more.
