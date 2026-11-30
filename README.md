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
2. The app reads the words from the photo and tidies them up — empty
   lines removed, reading order kept — then shows them as paragraphs
   and reads them aloud.
3. Tap any paragraph to hear just that bit, or tap **Read all of it**
   to hear the whole page again.
4. If the photo cannot be read, the app says so plainly — "I couldn't
   read much from that photo — try again with better light, closer in"
   — instead of reading out nonsense.

## Female and male voices

Under **Your reading settings** the student chooses **Female voice** or
**Male voice**. The choice is remembered on that device, and it applies
to typed words and to photo words alike.

The voices come from the phone itself — the app can only offer what the
phone has installed. It picks the best match by voice name (for example,
Google Text-to-Speech on Android offers "Google UK English Female" and
"Google UK English Male"). Two honest fallbacks:

- If the phone has no clearly female or male voice, the two most
  distinct English voices it does have are used instead, labelled
  **Voice 1** and **Voice 2**.
- If the phone has only one English voice, both choices use it, and the
  app says so: "Your phone only has one voice installed — add more in
  your phone's text-to-speech settings."

To add voices on Android: Settings → System → Languages → Text-to-speech
output → Preferred engine → Google Text-to-Speech, then install more
voice data. (On some phones the path is Settings → Accessibility →
Text-to-speech output.)

## Pace

The **Speed** slider stays exactly as before: 0.6× to 1.3×, starting at
0.90×. It controls how fast every reading is spoken — typed words,
photo words, and the test voice.

## Features

- Responsive, self-contained HTML/CSS/JavaScript with no Appwrite, account or build process.
- Tutor lock with a tutor PIN stored only on the device; session ends the moment the page is left.
- Text input and read selected / read all with the browser's Web Speech API and device-exposed voices.
- Female / male voice choice, remembered on the device.
- Camera photo capture and photo upload using the device's normal file-picker/camera UI.
- OCR using Tesseract.js loaded from a CDN **only when a photo is chosen**. The first use needs internet access and may take time; OCR is performed in the browser. Some browser speech voices may use device/vendor services.

## Important limitations

This is a learning-support tool, **not secure assessment software**.
GitHub Pages cannot securely validate codes or synchronize them across
phones. A student could inspect or change browser code/storage. Browser
`visibilitychange` cannot guarantee sign-out when a user swipes away,
closes or kills the browser, loses connectivity, or opens another app.
There is no remote audit trail and no way for this site to prevent
cheating. A secure shared backend and managed-device/invigilation
controls would be needed for genuine assessment use.

Camera access is requested by the browser when a student chooses Take photo; the app doesn't access the camera in the background. The Web Speech API normally does not ask for permission to speak; it exposes whichever voices the browser makes available. OCR may misread text; check the result before reading. The app does not answer questions.

## Troubleshooting

- **Blank screen:** check that `index.html` is at repository root and GitHub Pages is enabled. This file uses no framework or module imports.
- **Photo not recognised:** check internet access to `cdn.jsdelivr.net`, use a well-lit photo and wait for first-time OCR download.
- **Only one voice, or no voice choices:** the voices depend on the phone. Add more in the phone's text-to-speech settings (see "Female and male voices" above). The default voice should still speak if supported.
- **Old login still appears:** remove old site files and clear the browser's website data / installed shortcut.
- **Tutor PIN forgotten:** clear the site's website data in the browser settings. That removes the PIN, and the first-run PIN setup appears again.
- **Session ends when taking a photo:** the app allows a few seconds for the camera/file picker to open. If a session still ends, update the browser and try again.
