# Read To Me — rapid build (`20261201-rapid`)

A stronger reader for photos of screens. This build adds **PaddleOCR**
(PP-OCRv5, English mobile models) running entirely in the browser, keeps
Tesseract as a fallback, fixes the page-segmentation mode so the Tesseract
passes actually differ, and fixes a scoring bug that let moiré scan lines
fake a 93+ confidence.

**Status: built and harness-tested (45/45), NOT pushed live.** Pushing needs
Shane's approval, as before.

## What it fixes

Shane's new photo (VTCT Skills, UN2AH21 "Create basic patterns in hair",
question 10 of 10, photographed off a laptop screen) still read as gibberish
under the live ocr2 build — even cropped tight around just the question.
The cause is heavy **moiré/scan lines** from photographing a screen, which
(a) breaks Tesseract's segmentation and (b) fooled ocr2's scorer into
reporting 93.8/93.9 confidence on garbage (hundreds of tiny hallucinated
"words" from the scan lines, each counted the same as a real word).

## What changed (vs the live ocr2 build)

1. **PaddleOCR in the browser.** The `ppu-paddle-ocr` SDK (v6.7.1) is loaded
   from jsDelivr at runtime; the English PP-OCRv5 mobile models (~13 MB
   total: detection 4.7 MB, recognition 7.6 MB, dictionary 1.4 KB) are
   fetched from Hugging Face (GitHub mirror as fallback) and cached in
   Cache Storage, so the download happens once. First photo on a fresh
   phone downloads the models (a few seconds on decent wifi, with a
   progress message); after that it is instant. Single-threaded WASM only
   (GitHub Pages cannot set the headers for multi-threading).
2. **Both engines, best one wins.** Paddle runs first when warm; otherwise
   the four Tesseract passes run, then Paddle if the best Tesseract score
   is under 92. One shared scorer compares them fairly.
3. **Scorer fixed.** Only words of 3+ letters count. Score = mean confidence
   of real words × min(1, real-word count / 25). A result with no word data
   but ≥10 letters of text gets at most 40 × (letters/50). The moiré
   phantom that scored 93.8 now scores ~25.
4. **Fourth Tesseract variant: "small".** The photo shrunk to ~1500 px wide
   + greyscale + box blur. Shrinking averages each 2×2 block and kills the
   moiré; this pass alone reads Shane's new crop at 94.0.
5. **The PSM is now real (bug found while testing).** The one-shot
   `Tesseract.recognize()` call silently drops `tessedit_pageseg_mode` —
   it goes to `createWorker` as a worker option, never to the recogniser —
   so **every pass in the live ocr2 build actually ran at the default
   PSM 6**; the PSM 6/3 mix in the ocr2 test report was measured in the
   rig (which set the mode properly) but never happened on the phone.
   This build uses one persistent worker and passes the mode per
   recognition, with the one-shot call kept as a fallback if the worker
   cannot be created. Verified in Node: grey PSM 3 on the old VTCT crop
   is 92.7; the one-shot call on the same image is 56.8.
6. **Radio-button strip.** A leading lone `O` before an option ("O hair is
   styled…") is dropped so it is not read aloud as "oh". Real words
   starting with O ("Once…") are untouched.

Everything else is identical: tutor PIN lock and session behaviour,
female/male voice choice, email reading, crop step, exam Q&A parser,
"Using voice" readout, freshness self-check. The app reads text aloud
ONLY — no web search, no answer lookup, no AI chat.

## Results on the real photos

Shane's new photo (UN2AH21, question 10) — ground truth: "When cutting
patterns, the natural growth pattern of the hair must be considered so
that the:" with options "hair is styled to counteract it" / "hair can be
styled easily" / "hair can be cut easily" / "weight of the hair is well
balanced".

| Photo | Tesseract best (shipped code) | PaddleOCR v5-en | Picked | Right? |
|---|---|---|---|---|
| New photo, full | 37.5 (gibberish) | 93.4 | Paddle | Yes — question + all 4 options |
| New photo, crop | 94.0 (small pass; "well balan ed") | 95.4 | Paddle | Yes — perfect |
| New photo, question only | 38.4 (partial question) | 51.0 | Paddle | Yes — question exact |
| Old VTCT photo, full | 70.1 (partial) | 76.3 | Paddle | Partial — question missing in both |
| Old VTCT photo, crop | 95.4 (grey PSM 3) | 90.2 | Tesseract | Yes — perfect |
| Glare simulation | 94.9 (adapt PSM 6) | 96.5 | Paddle | Yes — perfect |
| Clean exam image | 95.8 (small PSM 3) | 95.5 | Tesseract | Yes — perfect |

Full per-pass table and the exact Paddle lines are in BUILD-NOTES.md.

## Harness

`node harness.js` — **45/45 pass.** Covers: polarity, adaptive threshold,
the new scorer (including the moiré phantom case), the four-pass flow with
the PSM passed per-recognize on one worker, the worker-failure fallback,
no-regression markers (lock, voices, email, crop, build version), box blur,
radio strip, Paddle model caching, cold/warm start, Paddle failure
fallback, and the engine picker on all seven recorded photos.

## To put live (needs Shane's approval)

Push `index.html` and `README.md` only to `sstrainingonline-star/read-to-me`
(main branch), exactly as the last two pushes. Do NOT push `harness.js` or
`BUILD-NOTES.md`. After the push, check the live page serves
`20261201-rapid` (footer version), then Shane tests the new photo on the
work phone — first photo will download the ~13 MB models once, so give it
a moment on wifi.
