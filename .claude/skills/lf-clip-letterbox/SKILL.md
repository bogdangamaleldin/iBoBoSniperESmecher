---
name: lf-clip-letterbox
description: Cut a ~20-25s Instagram clip out of one of the user's long-form (LF) YouTube videos in the LETTERBOX format - the untouched 16:9 frame centred in 9:16 with black bands, a persistent two-line title above it, captions in the band below, riser + L.E.S. song, no CTA. Use when an "LF #N CLIP (x of 7)" brief (or the user) asks for "letterbox" / "the new format" / the clip 2 letterbox look. For board card + webcam card, use lf-clip-card.
---

# LF clip: letterbox format (references: `lf/02b-clip2-letterbox`, `lf/05-clip5-exact-title`)

Toolkit: `reel-kit/` (README, sections "Long-form clips" and "Letterbox format"). One clip = `lf/<NN-name>/reel.json`.

## 1. Set up
- LF #1 source: `lf/01-miro-board-11885/raw/source.bin` (Drive link in its reel.json; re-download if the container is fresh).
- Stream-copy the brief's CUT window with ~5s margin each side:
  `ffmpeg -ss <start-5> -i source.bin -t <len+10> -map 0:v:0 -map 0:a:0 -c copy lf/<dir>/raw/clip.mov`
  (re-doing an existing card clip in letterbox: symlink `raw` to that clip's raw; `.gitignore` already has `lf/*/raw`).
- Copy `lf/05-clip5-exact-title/reel.json`, update `name`, `source_window`, `screen_duration`, `title.text`, clear `lines`,
  run `reel-kit/make.sh lf/<dir> prep`. Check a contact sheet of the window before cutting (clip rules below).

## 2. Frame
- Every line `"layout": "wide"`: the 16:9 frame full width, centred at `layout.wide_y` 656. No cards, crops or masks, so the
  whole frame is visible: check nothing in it breaks the clip rules (board title, $57,386, client name).
- The brief's HOOK becomes the persistent `"title": {"text": "line one / *accent* line two"}` (lowercase, accent = the payoff
  words, e.g. "one word in your title / changes *who clicks*").
- Captions sit in the black band under the video. `captions.cta_top` 1420.
- No CTA: the user dropped it on the letterbox exports even when the brief lists one. Don't add a `cta` block.

## 3. Length (the user's standing rule)
The brief's CUT is the outer window, not the edit. Target **~20-25s final** (speed 1.12):
- Keep: the claim, the method, 1-2 concrete examples, the payoff. Start and end where the brief says.
- Drop: restatements, loops, mid-sentence "right?" tags (keep a final "right?").
- Don't over-trim: if the point is a structure/list (title formula, steps), keep every part, even if it runs ~26s. Clip 5 v1
  was "too briefed" because it dropped "a specific result" and half the title structure.
- Never start a line mid-thought. Audible swear words inside an example: cut the whole example.

## 4. Cut points (where every past complaint came from)
- All lines `hard_out: true`. Put `in`/`out` in loudness dips (20ms RMS envelope of `work/face_16k.wav`), never at ASR word
  times: word endings run 50-150ms past the ASR end and the next word's onset sneaks in (clip 2 "every single new video" +
  start of the next word was sent back).
- After `preview`, transcribe EACH segment of `work/base_preview.mov` alone with **medium.en** (0.5s silence pad): the last word
  must be complete and nothing may follow it.
- A word ASR hears but the envelope says isn't there is a false start: end before it, consume the token with `_`.
- Caption markup: `|` groups, `*accent*`, `**money**`, `~` (one ASR token shown as several words), `+` (one caption token eats 2
  ASR tokens, works inside `**`), `_` (eat a token, show nothing). Unsure what was said? Ask 2-3 models and go with the majority.

## 5. Clip rules (LF #1, all 7 clips)
Never show the original board, its title or thumbnail; never $57,386. Skip 15:11-16:04 (names a client and his numbers).
Audio "12k" -> on-screen "$11,885". Never name or show the $11,885 client. Captions lowercase, no em dashes, real numbers only.

## 6. Audio
`sfx.riser {}` at the start, `transition: null`, song `brand/music/les-instrumental-slowed.mp3` at -2 dB.

## 7. Deliver
`preview` (1080p) -> SendUserFile -> user notes -> fix -> `final` (2160x3840 @60) -> SendUserFile.
Exports are true 9:16 square-pixel; IG "stretching" is the 4:5 feed / 3:4 grid crop, not the file. Commit + push reel.json each round.
