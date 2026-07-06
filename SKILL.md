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

2. **Get a URL fal can fetch (`$IMG_URL`).** *(Skip for direct-URL passthrough.)*
   - **Upload to fal's CDN via REST (reliable default):** don't pass the image as base64 `data` through `mcp__fal-ai__upload_file` — a ~1024px JPEG encodes to ~190K base64 chars, which overflows a tool call and gets truncated. Use fal's REST upload with the same key the fal MCP server is configured with:
     ```bash
     resp=$(curl -s -X POST "https://rest.alpha.fal.ai/storage/upload/initiate" \
       -H "Authorization: Key $FAL_KEY" -H "Content-Type: application/json" \
       -d '{"file_name":"_dippen_src.jpg","content_type":"image/jpeg"}')
     upload_url=$(echo "$resp" | python3 -c "import sys,json;print(json.load(sys.stdin)['upload_url'])")
     IMG_URL=$(echo "$resp" | python3 -c "import sys,json;print(json.load(sys.stdin)['file_url'])")
     curl -s -o /dev/null -w '%{http_code}' -X PUT "$upload_url" -H "Content-Type: image/jpeg" --data-binary @/tmp/_dippen_src.jpg   # expect 200
     ```
   - **Your own web server:** if you run one, copy the file into its docroot and use that public URL, e.g. `cp /tmp/_dippen_src.jpg /var/www/<your-site>/_dippen_src.jpg` → `https://<your-site>/_dippen_src.jpg` (delete it after the run).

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
   Then normalize the paper to pure white — generations come back on slightly different paper tones, and this makes every run deliver the same blank-white background (the corner-sampled flood only touches near-paper pixels, so ink, marker, and skin are safe):
   ```bash
   cd /tmp && f=<name>_dippen_color.jpg
   bg=$(convert "$f" -format '%[pixel:p{3,3}]' info:)
   convert "$f" -fuzz 12% -fill white -opaque "$bg" "$f"
   ```
   ⚠️ If the sampled corner pixel isn't near-white (artwork reaches that corner), sample a pixel that IS blank paper instead (e.g. top-center) — flooding from a dark sample eats ink and marker.
   Then shave the paper-edge slivers: the model renders a *photo of a paper sheet*, and dark sheet-edge curls / desk slivers often hug the frame borders (they survive the whiten because they're dark, not paper-toned):
   ```bash
   convert "$f" -shave 45x45 "$f"
   ```
   Crop-inspect the corners to confirm they're clean; shave more if a curl survives.

5. **Deliver to the sketches folder** — finals never stay in `/tmp`; `/tmp` is for intermediates only. Default folder `/root/projects/dip-pen-sketches/sketches/` (create it if missing, adapt per install): `cp /tmp/$f /root/projects/dip-pen-sketches/sketches/`. **`Read` the file** to show the user, report the sketches-folder path, and offer tweaks (tighter crop, more/less marker saturation, rougher linework, 4K).

## Locked prompt (color)

> Transform this photo into a ROUGH, loose dip-pen and India-ink sketch with marker coloring. CRITICAL: keep the subject(s) clearly recognizable with their exact same face(s), expression(s), hair, facial hair, pose, sunglasses/accessories, and clothing. Linework: thin black India-INK lines from an old-school DIP PEN / steel nib, drawn fast, ROUGH and SCRATCHY and messy — loose energetic scribbled strokes, overlapping built-up scratchy hatching, uneven wobbly lines, some lines doubled or left incomplete and overshooting, occasional ink splatter dots, a quick raw gesture-sketch feel. Thin nib lines but NOT clean, NOT refined, NOT a polished illustration — deliberately rough and sketchy like a fast unfinished pen doodle. Pure black ink only for the linework. Color: loose alcohol-MARKER coloring (Copic style) on top, flat streaky marker fills that bleed messily outside the lines, visible marker strokes, patchy coverage, limited palette with natural skin tones. Plain blank white sketchbook paper background — remove the original background entirely, just the figure(s) on empty paper.

## Matched-pair mode (outline + color with IDENTICAL linework)

When the user wants **both** a black-and-white version and a colored version that share the *exact same* ink lines, hand off to **dip-pen-sketch-combo** — do not build the pair here. `nano-banana-2` redraws its linework on every pass, so neither two independent generations nor "color on top of a finished outline" produces matching lines (the strokes drift and double — field-tested and rejected). The combo skill uses the one method that works: generate the colored sketch, then *derive* the outline from it, so the pair matches stroke-for-stroke by construction and both backgrounds are normalized to the same paper color. If they also want a **video of the drawing process**, use **dip-pen-sketch-animation** (same pair + MP4).

## Notes

- Keep the marker palette limited and let it spill past the ink — that messiness is the whole look. If output comes back too clean/refined, re-run emphasizing "rougher, scratchier, more wobbly/incomplete lines."
- Always adapt the "keep recognizable" clause to the photo (e.g. "the bald man with stubble in a black shirt", "both people, her off-shoulder top"). Generic clauses drift more.
