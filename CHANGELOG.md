# Changelog

This file lists user-visible changes to HOWL Chat.

## v1.1.0-beta — 2026-12-18

This beta carries every fix from v1.0.1-beta. It includes the full security sweep and the licence, page-safety and data-at-rest fixes.

- **Licence notices and credits (u237):** The portable package now includes a THIRD_PARTY_NOTICES folder with the full licence texts, engine credits and a written source offer for the two GPL parts. README, engine credits and the About page now say that each third-party engine keeps its own licence.
- **No local paths in the app file (u238):** The app file no longer contains your Windows user name or local source folder paths.
- **Chat text stays plain text (u239):** Chat messages, names and history now show as plain text, so a message cannot run code or add controls to the page.
- **Cards, lists and dialogs stay plain text (u240):** Character, world, scenario, lorebook, image, memory and delete-confirm text now shows as plain text, not as page markup.
- **Image page text stays plain text (u241):** Image details, history file names, board names and LoRA names now show as plain text, not as page markup.
- **Safe links only (u242):** Only normal web links (http and https) can open. Other link types are refused with a quiet notice.
- **Safer app pages (u243):** Every app page now has a page safety rule that blocks remote scripts and frames, and a shared guard stops bad links from changing the app window.
- **Confirm before dangerous actions (u244):** Dangerous actions now need a one-time confirmation from a native Windows box or picker, so a page script cannot trigger them by itself.
- **Sweep 1.1 — Picture send path fixed (u245):** Sending a picture to a character, world, scenario or persona refuses unsafe names and cannot save outside the app's pictures folder.
- **Sweep 1.2 — File actions use the picker (u246):** Backup, restore, archive, document, audio and image actions accept only a path you chose in a native picker, or the app's own backup folder.
- **Sweep 1.3 — Bundled helpers are checked (u247):** Every helper program the app starts comes only from the app's own folders and must match its recorded fingerprint before it runs.
- **Sweep 2.1 — Local AI helpers need a key (u248):** Each local helper starts with a fresh random key that only the app knows, and the helper's own web page is off.
- **Sweep 2.2 — Model lists stay on Hugging Face (u249):** Model lists and file links must point to huggingface.co over HTTPS; other hosts are refused, and the app keeps a built-in copy for offline use.
- **Sweep 2.3 — Plain data note and private user folders (u250):** Settings > Privacy & Data now explains that your data is ordinary plain files, shows the folder and opens it, and the app limits its own data folders to your Windows user.
- **Sweep 2.4 — Debug switches are off in release (u251):** Debug environment variables no longer work in the release build, and messages no longer name them.
- **Sweep 3.1 — No inline scripts (u252):** App pages no longer need inline script in their HTML, so the page safety rule can block inline scripts completely.
- **Sweep 3.2 — Error reports are private (u253):** Error Reporting is off by default, says exactly what it sends and where, removes paths and private text before sending, and only uses HTTPS.
- **Sweep 3.3 — Helper servers refuse other web sites (u254):** Local chat and speech helpers no longer let other web sites read their replies, and keys stay out of web addresses.
- **Sweep 3.4 — Civitai only after you allow it (u255):** No request goes to Civitai until you press Allow Civitai lookup; the card says what is sent and received, and you can turn it off at any time.

## v1.0.0-beta.1 — 2026-12-17

First public beta.

## v1.0.1-beta — 2026-12-17

Fixes go out one at a time. Each build carries all earlier fixes.

- **u231 (2026-12-17):** Model Library opens faster. It remembers each model file it already checked and shows "Scanning" or "Updating the list" while it works.
- **u232 (2026-12-17):** If a chosen image folder is blocked by a saved chat folder, a plain notice names the folder and offers a **Remove chat folder** button. An empty chat folder is not saved.
- **u233 (2026-12-17):** Downloaded image models now appear in the Image page model picker without adding the folder by hand.
- **u234 (2026-12-17):** Downloaded chat models now appear in the Models list and chat model picker without adding the folder by hand.
- **u235 (2026-12-17):** The View menu no longer shows six dead items: Colorblind Mode, High Contrast Mode, Toggle Sidebar, Toggle Character Panel, Toggle World Panel, and Fullscreen.
- **u236 (2026-12-17):** Light Theme now saves. It stays light after a restart.
