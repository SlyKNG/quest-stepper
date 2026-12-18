# Quest Stepper

A quest helper for RuneScape 3 that runs in [Alt1 Toolkit](https://runeapps.org/alt1) or in any web browser.

Search for a quest and Quest Stepper pulls the steps from the RuneScape Wiki, using the quick guide if there is one or the full walkthrough if not. It shows one step at a time, so you don't have to keep switching to the wiki.

## Features

- **One step at a time** with a big Next button. You can also use the arrow keys or Space.
- **Remembers your place** in every quest, so you can close it and come back later.
- **Requirements and items** for the quest, from the wiki's quest details box.
- **Where to go:** for each step, it finds the NPC or place the step links to and shows its location from the wiki, with a map when the wiki has one.
- **Dialogue reading (Alt1 only):**
  - Reads the NPC dialogue box while you play. It recognises the current tan/parchment dialogue box itself and reads its text with OCR (Tesseract). The older dark-style box is read with Alt1's own dialogue library.
  - **Auto-advance:** when you start talking to an NPC who belongs to one of the next few steps, the guide jumps to that step.
  - **Chat option hints:** when dialogue options appear, it marks which one to pick. It follows the wiki's chat sequences (like "Chat 2•1•✓") where the guide has them, and otherwise picks the option that best matches the step.
  - **In-game outline (beta):** draws a gold box around the suggested option. You can turn this off in Settings.

- **Alt+1 hotkey:** press Alt+1 (Alt1's hotkey) while you're in the game to move to the next step.
- **Step on the game screen:** the current step is drawn over the game (top centre by default; change it or turn it off in Settings).
- **Chatbox reading:** when a game message in your chatbox matches the current step (for example, "You put the flour in the empty pot."), the guide moves on. A "quest complete" message jumps to the end. Player chat, news and music-track messages are ignored.

- **Quest list** (the "Quest list" tab on the home screen):
  - Every quest from the wiki, filterable by name, members/free-to-play and difficulty.
  - **Next in optimal order** shows the quests you haven't done yet, in the wiki's Optimal Quest Guide order.
  - **Sync:** type your display name and press Sync. It reads your quest progress the same way the wiki's quest list does (WikiSync, then Jagex's quest log). If that isn't available, tick off finished quests by hand.
  - Quests you finish in Quest Stepper are ticked off automatically.

Quest Stepper only **reads** the screen. It never clicks, types or moves your character.

## Hosting

1. Create a public GitHub repository named `quest-stepper`.
2. Upload `index.html`, `appconfig.json`, `icon.png` and `README.md`.
3. Go to **Settings → Pages**, set Source to **Deploy from a branch**, choose **main** and **/ (root)**, and save.
4. After a minute or two the app is live at `https://YOUR-GITHUB-USERNAME.github.io/quest-stepper/`.

## Installing in Alt1

1. Open Alt1's **Browser** from the Alt1 menu.
2. Go to `https://YOUR-GITHUB-USERNAME.github.io/quest-stepper/`
3. Click the **Add app** button that appears in Alt1's browser, and accept the permissions:
   - **View screen**: needed to read the dialogue box.
   - **Show overlay**: needed for the gold outline around the suggested option.

The line at the top of the app tells you whether screen reading is working:

- **● Screen reading: on** (green): everything is working.
- **Screen reading: off (…)**: the message in brackets says why.

## Updating

To update, upload the new files to the repository. Uploading a file with the same name replaces the old one. GitHub Pages refreshes within a minute or two.

If `appconfig.json` changes (for example, new permissions), remove the app from Alt1 and add it again, so that Alt1 asks for the new permissions.

## Troubleshooting

- **"couldn't load the reader"**: the reading code (Alt1's libraries and Tesseract OCR) is loaded from public CDNs (jsDelivr, with unpkg as a backup for Alt1's libraries). The first load can take about 10 seconds. Tap the status line to see which libraries loaded. If both are blocked or down, the app still works without screen reading.
- **The dialogue isn't detected**: try the default interface layout and a UI scale of 100%, and make sure the dialogue box is fully visible.
- **It jumps to the wrong step**: press Back. If it keeps happening, turn off the matching auto-advance option in Settings (on the home screen). The status line shows what triggered each move.
- **"chat: not found"** in the status line: the chatbox reader couldn't find your chatbox. Make sure the chatbox is visible and not hidden behind other interfaces.
- **The gold outline is in the wrong place**: turn off the in-game outline in Settings. The hint still shows in the app.

## Limits

- It can't track where your character is. The game doesn't show coordinates on screen, so "Where to go" shows the destination's location, not directions from where you're standing.
- How good the steps are depends on how the wiki page is laid out. Unusual quests (puzzles, big tables) may come through as plain paragraphs.
- Auto-advance only reacts to the NPC you're talking to. Steps that don't involve talking to anyone still need the Next button.

## Credits

Quest text and location data come from the [RuneScape Wiki](https://runescape.wiki) (CC BY-NC-SA 3.0). Dialogue reading uses the open-source Alt1 libraries (`@alt1/base`, `@alt1/dialog`) by Skillbert, and [Tesseract.js](https://github.com/naptha/tesseract.js) for OCR.

Quest Stepper isn't affiliated with Jagex. Like any third-party tool, use it at your own risk.
