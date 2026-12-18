---
name: lf-clip-card
description: Cut a ~20-25s Instagram clip out of one of the user's long-form (LF) YouTube videos in the CARD format - Miro board in a rounded card on top, webcam card below, captions between, hook panel over the board, riser + L.E.S. song, "comment board" CTA. Use when an "LF #N CLIP (x of 7)" brief asks for board on top / face in the bottom third (or "card format"). For the untouched 16:9 frame with a title, use lf-clip-letterbox.
---

# LF clip: card format (reference: `lf/03-clip3-result-led`)

Toolkit: `reel-kit/` (README, section "Long-form clips"). One clip = one dir `lf/<NN-name>/` with `reel.json`.

## 1. Set up
- LF #1 source: `lf/01-miro-board-11885/raw/source.bin` (Drive link in its reel.json; re-download if the container is fresh).
- Stream-copy the brief's CUT window with ~5s margin each side:
  `ffmpeg -ss <start-5> -i source.bin -t <len+10> -map 0:v:0 -map 0:a:0 -c copy lf/<dir>/raw/clip.mov`
- Copy `lf/03-clip3-result-led/reel.json`, update `name`, `source_window`, `screen_duration`, `hook.text`, clear `lines`,
  run `reel-kit/make.sh lf/<dir> prep`. Check a contact sheet of the window before cutting (clip rules below).

## 2. Length (the user's standing rule)
The brief's CUT is the outer window, not the edit. Target **~20-25s final** (speed 1.12):
- Keep: the claim, the one-line method, 1-2 concrete examples, the payoff line. Start and end where the brief says.
- Drop: restatements, "not necessarily X... it's a very specific Y" loops, mid-sentence "right?" tags (keep a final "right?").
- Don't over-trim: if the point is a structure/list (title formula, steps), keep every part of it. Clip 5 was sent back as
  "too briefed" for dropping half the structure.
- Never start a line mid-thought; starting on "so" / "what" is fine. Audible swear words inside an example: cut the whole example.

## 3. Cut points (where every past complaint came from)
- All lines `hard_out: true`. Put `in`/`out` in loudness dips (20ms RMS envelope of `work/face_16k.wav`), never at ASR word
  times: word endings run 50-150ms past the ASR end and the next word's onset sneaks in.
- After `preview`, transcribe EACH segment of `work/base_preview.mov` alone with **medium.en** (0.5s silence pad): the last word
  must be complete and nothing may follow it.
- A word ASR hears but the envelope says isn't there is a false start: end before it, consume the token with `_`.
- Caption markup: `|` groups, `*accent*`, `**money**`, `~` (one ASR token shown as several words), `+` (one caption token eats 2
  ASR tokens, works inside `**`), `_` (eat a token, show nothing). `build_edl` hard_out WARNINGs are expected after a manual check.

## 4. Frame
- `layout.board_card [30,230,1020,850,36]` on top, `cam_card [30,1200,1020,574,36]` below, `captions.board_top` 1103,
  hook panel over the board (`hook.dur` 2.0), every line `"layout": "board"`.
- `screen_fit [x,w]` = board content only (clip 3: `[680,2320]`).
- `screen_canvas.mask` paints out the webcam bubble AND the Miro UI ("You are presenting" pill, top-right toolbar).
- Board still panning/zooming in a line: `"screen_freeze": <screen time>` holds one clean frame of the board while the webcam
  card stays live and lip-synced.

## 5. Clip rules (LF #1, all 7 clips)
Never show the original board, its title or thumbnail; never $57,386. Skip 15:11-16:04 (names a client and his numbers).
Audio "12k" -> on-screen "$11,885". Never name or show the $11,885 client. Captions lowercase, no em dashes, real numbers only.

## 6. Audio / CTA
`sfx.riser {}` at the start, `transition: null`, song `brand/music/les-instrumental-slowed.mp3` at -2 dB.
CTA `{"text": "comment “board”", "last": 2.0}` when the brief asks for one.

## 7. Deliver
`preview` (1080p) -> SendUserFile -> user notes -> fix -> `final` (2160x3840 @60) -> SendUserFile.
Exports are true 9:16 square-pixel; IG "stretching" is the 4:5 feed / 3:4 grid crop, not the file. Commit + push reel.json each round.
