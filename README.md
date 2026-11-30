# RTM — Read To Me / Learning Support (tutor lock, Android)

## Install on GitHub Pages

1. Create an empty repository or remove the previous app files from the existing repository.
2. Upload **index.html** to the root of the repository.
3. In Settings → Pages, choose Deploy from branch, main, / (root).
4. Open the HTTPS Pages URL on a Google (Android) phone in Chrome, or on an iPhone in Safari.
5. If your old app is still showing, clear the old site's browser data or test the new site in a private tab. Remove old service workers and manifest files from the repository.

## Add it to the home screen (Android)

In Chrome, tap the three-dot menu → **Add to Home screen**. The page gets
an app-like icon on the phone — no install, no app store. Open it from
that icon and it still runs as the same web page.

## Tutor lock — how it works

This app is made for in-house use on a device the tutor controls. There are
no demo logins and no codes printed anywhere in the app or in this file.

- **First run:** the tutor sets a tutor PIN (4 or more numbers, entered
  twice). The PIN is stored only on that device, as a salted hash — it is
  never in the code, never in this file, and never sent anywhere.
- **Starting a student session:** the tutor enters the PIN and taps
  "Unlock for student", then hands the device to the student. The student
  never sees a login or a code.
- **Leaving locks the student out:** if the page is hidden, the window
  loses focus, the page is closed, or fullscreen is exited, the session
  ends at once — speech stops, the text is cleared, and the lock screen
  comes back. Getting back in needs the tutor PIN.
- **Taking a photo does not end the session:** while the camera or file
  picker is open, the lock waits — however long the photo takes. The
  session only ends if the student leaves the app without the picker
  open. As a safety net, if the picker is left open for more than
  3 minutes, the lock starts watching again on its own. Choosing the
  part of the photo to read (see "Choose the part to read" below) is
  part of the same session — the lock waits while the crop screen is
  open too.
- **Ending a session:** the "Tutor: end session" button in the reader asks
  for the tutor PIN, so a student cannot end a session and start a new one
  alone.
- **Tutor settings:** the tutor PIN also opens the tutor settings screen,
  where the tutor can change the PIN.
- **Forgotten PIN:** there is no reset by design. Clearing the site's
  website data in the browser settings removes the PIN, and the first-run
  PIN setup appears again.

## What the lock can and cannot do — please read this

A web page **cannot** physically stop someone leaving an app or switching
to another app. What this page does is detect leaving and lock the student
out the moment it happens: the session ends, the speech stops, the words
are cleared, and only the tutor PIN opens it again.

It is a deterrent for supervised in-house use, not secure exam software.
A student who knows their way around a browser could still inspect or
change browser storage, and a browser cannot guarantee it notices every
way a page is left (for example, if the browser is killed outright).
There is no remote audit trail. For formal assessments, use the device's
own lock as well (below) plus the relevant approval and invigilation
arrangements.

## For a real device lock

Use the device itself to keep the student inside the app:

- **Android (Google phone) — Screen pinning:** Settings → Security →
  Screen pinning (on some phones: Settings → Security → Advanced →
  Screen pinning). Open Read To Me, open the recent-apps view, tap the
  app icon and tap "Pin". To unpin, hold Back and Recent together (or
  follow the on-screen prompt) and enter the device PIN.
- **iPhone / iPad — Guided Access:** Settings → Accessibility →
  Guided Access → turn it on and set a passcode. Open Read To Me, then
  triple-click the side button (or Home button) to start Guided Access.
  The student cannot leave the app until you triple-click again and
  enter the passcode.

## Reading a photo — tap a paragraph to hear just that bit

1. Tap **Take photo** (or **Choose image**) and photograph the page.
2. Before reading, the app cleans the photo up for the reader: it makes
   small photos bigger, turns them black and white, and sharpens the
   contrast. Photos with light writing on a dark background are flipped
   to dark-on-light first. That helps a lot with photos of screens, which
   are the hardest thing for it to read.
3. The app reads the words from the photo, tidies them up (words split
   across lines joined back together, stray marks dropped), then shows
   them as paragraphs and reads them aloud.
4. Tap any paragraph to hear just that bit, or tap **Read all of it**
   to hear the whole page again.
5. If the photo cannot be read, the app says so plainly — "I couldn't
   read much from that photo — try again with better light, closer in"
   — instead of reading out nonsense.

### Photographing a screen? Take a screenshot instead

A photo of a phone or computer screen often reads badly, however good
the camera is — glare, the screen's own flicker and the pattern of the
screen all confuse the reader. A **screenshot** is pixel-perfect and
reads much better. On Android, hold Power + Volume Down (or use the
screenshot button in the quick settings), then open Read To Me and
choose **Choose image** to pick the screenshot from your photos. The
same goes for a photo of paper, which reads better than a photo of a
screen. Even with the clean-up, a photo of a screen will never read as
well as a screenshot or a photo of paper.

### Choose the part to read — crop to the question

A wide photo of a screen reads badly, however good the camera is: the
question is a small part of a busy picture, and the reader picks up the
browser tabs, the web address and the keyboard instead of the question.
After a photo is chosen, the app shows the photo with a red box over it,
in the middle, covering about 70% of the width and 50% of the height —
roughly where a question usually sits.

- Drag the box to move it over the question; drag its corners or edges
  to make it bigger or smaller. The handles are big, for fingers.
- Tap **Read this part** to read only what is inside the box.
- Tap **Read the whole photo** to skip the crop and read the whole
  photo as before.
- Tap **Choose a different photo** to start again with another photo.

If the box is very small (under about 200 pixels on its shortest side),
the app says so plainly — "That part is very small — try a bigger area
or move closer" — and reads nothing, instead of reading out garbage.
Cropping cannot fix a badly angled or blurry photo, and a screenshot
still reads best of all.

### Exam questions — question first, then each answer

When the photo is an exam paper, the app spots the questions and their
multiple-choice answers and reads them in order, as whole sentences:

> "Question 1: What is the main cause of hair breakage? Option A:
> Over-processing. Option B: Too much moisture…"

Each question shows as one block — tap it to hear just that question
and its answers. A question with no answers is read as normal text,
and ordinary paragraphs are read normally too, with no labels added.
The app never rewrites the wording and never adds answers or
commentary of its own — it only reads what is on the page.

### Emails — subject, greeting, body and sign-off

When the text looks like an email — typed, pasted or read from a photo —
the app reads the main message sensibly, as whole natural sentences:
the Subject first ("Subject: …"), then the greeting, the body and the
sign-off. It leaves out the headers (From, To, Cc, Bcc, Date, Sent),
the quoted old thread ("On … wrote:" and everything after it, and lines
starting with ">"), and common footers ("Sent from my iPhone", "Get
Outlook for iOS", confidentiality disclaimers, "Please consider the
environment", unsubscribe lines). Email addresses and web addresses are
not read aloud — they sound like gibberish when spoken — and a line that
is only an address is skipped. The words on screen are left exactly as
they are; only what is spoken changes. Text that does not look like an
email is read normally.

## Female and male voices

Under **Your reading settings** the student chooses **Female voice** or
**Male voice**. The choice is remembered on that device, and it applies
to typed words and to photo words alike.

The voices come from the phone itself — the app can only offer what the
phone has installed. It picks the best match by voice name (for example,
Google Text-to-Speech on Android offers "Google UK English Female" and
"Google UK English Male"). The label shows the real voice name when one
is found, so you can see what each choice actually is — for example,
"Female voice — Google UK English Female". Google-style names where the
gender is in a variant letter are recognised too: Standard-B, Standard-D,
Wavenet-B, Wavenet-D and Neural2-B, Neural2-D count as male, and
Standard-A, Standard-C, Wavenet-A, Wavenet-C and Neural2-A, Neural2-C
count as female — but only when the name has no explicit female or male
word in it.

The app never silently hands a female voice to the male choice. If no
male-named voice is found, the male choice says so honestly — "Male
voice — not found on this phone" — and the note underneath says how to
add one (in the phone's text-to-speech settings, install a male voice
such as "Google UK English Male"). If the student picks the male choice
anyway, the phone's default voice is used instead, and the note says so.
The same goes for the female choice.

**See which voice will actually be used:** under the Test voice button
the app shows "Using voice: <name>" — the real name of the voice that
will actually be used for the next reading. It updates whenever the
choice changes, whenever the dropdown changes, and whenever the phone's
voice list loads. If no voice is assigned it says "Phone default voice".
Check that line before testing a voice — if it still says the wrong
voice, the choice has not taken.

The app also tells the phone the voice's language when it reads, so the
phone cannot silently fall back to its default voice. On some phones
(notably iPhone Safari), a voice is ignored when the reading's language
does not match the voice's language — every choice then sounds like the
same default voice. Matching the language is what makes the chosen
voice actually be used.

If the phone's voices are slow to appear when the page opens, the app
keeps looking for them for a few seconds (after half a second and again
after two seconds) instead of giving up on an empty list. While the
list is still loading, the note says "Loading voices…".

**Or choose a voice yourself:** under the two choices there is a
"Choose a voice" dropdown listing every English voice on the phone by
its real name. Picking one overrides the two choices above for reading,
and the choice is remembered on that device — useful when the male voice
exists under a name the app does not recognise. The list refreshes when
the phone's voices change.

Two honest fallbacks:

- If the phone has no clearly female or male voice at all, and no voice
  has been picked from the dropdown, the two most distinct English
  voices it does have are used instead, labelled **Voice 1** and
  **Voice 2**.
- If the phone has only one English voice, both choices use it, and the
  app says so: "Your phone only has one voice installed — add more in
  your phone's text-to-speech settings."

While the voice list is still loading, the note says "Loading voices…";
if no English voice is found at all, it says "No English voice found on
this phone".

To add voices on Android: Settings → System → Languages → Text-to-speech
output → Preferred engine → Google Text-to-Speech, then install more
voice data. (On some phones the path is Settings → Accessibility →
Text-to-speech output.)

## Staying up to date — which version is on the screen

The bottom of the page shows its version, for example "Version
20261130-voice". Check that line first if a phone seems to be running
an older version than another phone — the iPhone, in particular, can
keep showing a cached copy of the page after a new one is published.

The page also checks itself when it opens. On the lock screen (never
during a student session) it asks the server for the live page, reads
the build version from it, and if the server has a different build it
reloads itself once with a fresh address, so the new version is what
loads. If the phone is offline, the check does nothing and the page
carries on as normal.

If an old version still shows after that, the phone is holding on to the
old copy. Fix it by deleting any home-screen shortcut for the page,
opening the link fresh, and — if it still shows the old version —
clearing the site's website data in the browser settings (on iPhone:
Settings → Safari → Advanced → Website Data → remove the entry for
sstrainingonline-star.github.io), then opening the link again.

## Pace

The **Speed** slider stays exactly as before: 0.6× to 1.3×, starting at
0.90×. It controls how fast every reading is spoken — typed words,
photo words, and the test voice.

## Features

- Responsive, self-contained HTML/CSS/JavaScript with no Appwrite, account or build process.
- Tutor lock with a tutor PIN stored only on the device; session ends the moment the page is left.
- Text input and read selected / read all with the browser's Web Speech API and device-exposed voices.
- Female / male voice choice, remembered on the device, with the real
  voice name shown on each choice; a "Choose a voice" dropdown listing
  every English voice by name, which overrides the two choices and is
  remembered. If no male- or female-named voice is found, the choice
  says so honestly instead of silently substituting another voice.
  Under the Test voice button the app shows "Using voice: <name>" — the
  voice that will actually be used — and it tells the phone the voice's
  language when it reads, so the phone cannot silently fall back to its
  default voice. If the phone's voices are slow to appear, the app
  keeps looking for them for a few seconds after opening.
- The bottom of the page shows its version ("Version 20261130-voice"),
  and the page checks for a newer version when it opens, reloading
  itself once if the server has a different build — so a phone cannot
  keep running an old cached copy unnoticed.
- Camera photo capture and photo upload using the device's normal file-picker/camera UI.
- OCR using Tesseract.js loaded from a CDN **only when a photo is chosen**. The first use needs internet access and may take time; OCR is performed in the browser. Some browser speech voices may use device/vendor services.
- Photos are cleaned up before reading (upscaled, greyscale, dark backgrounds flipped to light, contrast stretched, black-and-white) and read with PSM 6. After a photo is chosen, the student can crop to just the part to read (drag the box, tap "Read this part") or read the whole photo. Exam questions are spotted and read as "Question 1… Option A… Option B…" in order, as whole sentences.
- Emails are read sensibly: Subject first, then greeting, body and sign-off, with headers, quoted threads, footers, email addresses and web addresses left out of what is spoken.

## Important limitations

This is a learning-support tool, **not secure assessment software**.
GitHub Pages cannot securely validate codes or synchronize them across
phones. A student could inspect or change browser code/storage. Browser
`visibilitychange` cannot guarantee sign-out when a user swipes away,
closes or kills the browser, loses connectivity, or opens another app.
There is no remote audit trail and no way for this site to prevent
cheating. A secure shared backend and managed-device/invigilation
controls would be needed for genuine assessment use.

Camera access is requested by the browser when a student chooses Take photo; the app doesn't access the camera in the background. The Web Speech API normally does not ask for permission to speak; it exposes whichever voices the browser makes available. OCR may misread text; check the result before reading. The app does not answer questions. It never corrects the wording — it only tidies spacing and line breaks — so a misread word stays misread. A photo of a screen will never read as well as a screenshot or a photo of paper, even after the clean-up.

## Troubleshooting

- **Blank screen:** check that `index.html` is at repository root and GitHub Pages is enabled. This file uses no framework or module imports.
- **Photo not recognised:** check internet access to `cdn.jsdelivr.net`, use a well-lit photo and wait for first-time OCR download.
- **Photo of a screen reads badly:** take a screenshot instead and choose it with **Choose image** — screenshots read much better than photos of screens. A photo of paper also reads better than a photo of a screen. If the photo is of a screen, crop to just the question first (see "Choose the part to read" above) — a wide busy photo reads badly, a cropped question reads much better.
- **The crop box is very small:** make the box bigger, or move the phone closer to the question before taking the photo. The app reads nothing from a tiny area on purpose, rather than reading out garbage.
- **Only one voice, or no voice choices:** the voices depend on the phone. Add more in the phone's text-to-speech settings (see "Female and male voices" above). The default voice should still speak if supported.
- **Both voice choices sound the same:** check the labels — each one shows the real voice name, and if no male-named voice was found the male choice says "not found on this phone". Use the "Choose a voice" dropdown to pick the actual male voice by name, or install a male voice in the phone's text-to-speech settings. Also check the "Using voice: <name>" line under the Test voice button — that is the voice that will actually be used. If it still shows the wrong voice, the choice has not taken.
- **Old version still showing (for example, the old look on iPhone while Android shows the new one):** check the version at the bottom of the page ("Version 20261130-voice"). The page checks for a newer version when it opens and reloads itself if one is there. If it still shows the old version, delete any home-screen shortcut, open the link fresh, and — if it still shows the old version — clear the site's website data in the browser settings (on iPhone: Settings → Safari → Advanced → Website Data → remove the entry for sstrainingonline-star.github.io), then open the link again. See "Staying up to date" above.
- **Old login still appears:** remove old site files and clear the browser's website data / installed shortcut.
- **Tutor PIN forgotten:** clear the site's website data in the browser settings. That removes the PIN, and the first-run PIN setup appears again.
- **Session ends when taking a photo:** it should not — the lock waits while the camera or file picker is open, however long the photo takes. If a session still ends, check the browser is up to date and try again.
