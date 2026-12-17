[README.md](https://github.com/user-attachments/files/36522180/README.md)
# Quest Stepper

A small quest helper for RuneScape 3. Search a quest and it pulls the steps from the RuneScape Wiki's quick guide (or the full walkthrough if there's no quick guide). It then shows them one at a time with a big **Next step** button. Your place in each quest is saved, so you can close it and come back later.

It works inside Alt1, or in any normal browser: a second monitor, a tablet, or your phone propped next to the keyboard.

## Hosting it (free, about 5 minutes)

The page has to be on a web address for Alt1 to load it. GitHub Pages is the easiest option:

1. Make a free GitHub account and create a new public repository named `quest-stepper`.
2. Upload `index.html`, `appconfig.json` and `icon.png` to the repository.
3. In the repository, go to **Settings → Pages**, set the source to the `main` branch, and save.
4. After a minute the app will be live at `https://YOURNAME.github.io/quest-stepper/`.

## Adding it to Alt1

Open this link in a browser while Alt1 is running (swap in your username):

```
alt1://addapp/https://YOURNAME.github.io/quest-stepper/appconfig.json
```

You can also open the page in Alt1's built-in browser; it will offer to add itself.

## Controls

- **Next step / Back**, or the → and ← keys (Space also moves forward)
- **All steps** expands the full list; tap any step to jump to it
- **Requirements & items** shows the quest details box from the wiki
- **Restart quest** sends you back to step 1

## Known limits (it's a v1)

- You move to the next step yourself. Automatic step detection would need screen-reading (OCR) of dialogue and chat, which is the obvious next feature.
- Steps are only as clean as the wiki page's layout. Quests with unusual page layouts (puzzles, big tables) may show some steps as plain paragraphs.
- Wiki text is licensed CC BY-NC-SA 3.0. Keep the "Open on wiki" link so the source is credited.
