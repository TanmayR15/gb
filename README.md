# GameBoy Web for Jio Phone

A Game Boy / Game Boy Color player that runs in the browser of a Jio keypad phone (KaiOS). It is a keypad-friendly launcher built on top of the open-source **GameBoy Online** emulator, with manual saves, optional cloud backup to GitHub, speed control and a secret unlock.

Open the launcher page: `jio.html`

> Example address when hosted on GitHub Pages: `https://<your-username>.github.io/<repo-name>/jio.html`

---

## Features

- **Keypad controls** made for a phone with no touch screen.
- **Lock screen:** the page starts black and blank. Press **2, 4, 6, 8** in order to unlock it.
- **Manual saves only:** nothing saves by itself. You choose when (see [Saving](#saving)).
- **Cloud backup (optional):** saves are copied to a `saves/` folder in your GitHub repo, through a small Cloudflare Worker, so you can restore them on another phone.
- **Game speed:** press **5** to cycle 1x, 1.5x, 1.75x and 2x.
- **Sound is always off,** which helps weak phones run faster.
- **Real-time clock** for Pokemon Gold and Crystal that follows the phone's clock, even when the app is closed.
- **Fit to screen** and a fullscreen toggle.

---

## Controls

| Key | Action |
| --- | --- |
| 2 / 4 / 6 / 8 (or the arrow keys) | D-pad: up / left / right / down (also move in the menu) |
| 1 or the centre OK key | A button (also picks a game in the menu) |
| 3 | B button |
| 0 | Start |
| 9 | Select |
| 5 | Cycle game speed: 1x, 1.5x, 1.75x, 2x (resets to 1x for every game) |
| 7 | Fullscreen on / off |
| `*` | **Save** to the phone and send to GitHub |
| `#` | Back to the menu **without saving** |

**Unlock:** on a fresh start the screen is blank. Press `2`, `4`, `6`, `8` one after another. A wrong key starts the count again. Going back to the menu with `#` does not lock it again, but closing and reopening the app does.

---

## Saving

Game Boy games keep their progress in a battery save. This project copies that save only when you ask.

1. Save **inside the game** (for Pokemon: Start, then SAVE).
2. Press `*`. You will see one of these messages:
   - `Saved + sent to GitHub`: the save was uploaded.
   - `Saved. GitHub already has this`: nothing new to send.
   - `CLOUD ERR: ...`: the upload failed. The save is still on the phone.
   - `SAVED on phone. Cloud is OFF`: cloud saving is not set up.

Because nothing is automatic, pressing `#` or closing the app drops anything since your last `*`. This is deliberate: it lets you save before a hard battle and go back to that point if you lose. To go back, press `#`, then open the game again. It loads your last `*` save.

Saves live in the browser storage of the exact website address you use. If you move the site to a different address, the phone treats it as a new app and old saves will not appear there.

### Restoring on a new phone

With cloud saving set up, open a game that has no save on that phone. It checks GitHub first and shows `Save restored from GitHub`. Wait for that message before you play. A save already on the phone is never overwritten by the one in GitHub.

---

## Cloud saves (optional)

The phone never holds a GitHub token. A Cloudflare Worker holds it and writes the files for you.

```
phone  ->  Cloudflare Worker (holds the token)  ->  your GitHub repo, saves/ folder
```

Files created in your repo:

- `saves/<game>.sav`: the raw save. Other emulators can open it.
- `saves/<game>.rtc.json`: the clock, for Gold and Crystal only.

Example names: `pokemon-red.sav`, `pokemon-crystal.sav`, `pokemon-crystal.rtc.json`.

### Setup

1. **Create a GitHub token.** GitHub, Settings, Developer settings, Fine-grained tokens. Limit it to **only this repo** and set Contents to **Read and write**. Choose an expiry date you will remember.
2. **Create the Worker.** In the Cloudflare dashboard go to Workers & Pages, create a Worker, and paste in the Worker code (`worker.js`, kept in a separate `cloudflare-worker` folder). Add these settings:
   - `GITHUB_TOKEN` as a **Secret**
   - `GITHUB_REPO` as text, for example `yourname/yourrepo`
   - `GITHUB_BRANCH` as text, usually `main`
   - `ALLOWED_ORIGIN` as text (recommended): your site address, for example `https://yourname.github.io`, with no trailing slash or path
3. **Test it.** Open `https://your-worker.workers.dev/ping`. It should show `{"ok":true}`.
4. **Tell the site about it.** Open `sync-config.js` and put the Worker address between the quotes:

   ```js
   var CLOUD_WORKER_URL = "https://your-worker.workers.dev";
   ```

5. Upload the site files to your repo and reopen the site on the phone.

If `CLOUD_WORKER_URL` is empty, the app still works. Saves just stay on the phone, and a "Cloud save settings" row appears in the menu for a manual GitHub connection.

**Security notes**

- Never put a GitHub token in any file of the website or the repo. GitHub cancels tokens found in public files.
- The Worker accepts only the game names listed in its code and files up to 128 KB. Every save is a Git commit, so older versions can be recovered from the repo history.
- If the repo is public, anyone can download the saves folder.

---

## Games and adding more

The menu list is `GAMES` near the top of `js/jio.js`:

```js
{ title: "Pokemon Red", file: "rom.gb", saveKey: "pkmn_red_sram" },
{ title: "Pokemon Crystal", file: "crystal.gbc" },
```

To add a game: put the ROM file next to `jio.html`, add a line to `GAMES`, and add its save name to the `GAMES` list inside the Worker. The save name is the title in lowercase with dashes, for example `Pokemon TCG` becomes `pokemon-tcg`.

Bring ROMs you are legally allowed to use, such as backups of cartridges you own. Public repositories can be taken down if they host copyrighted games.

---

## Run it

**On the phone:** open your hosted address, for example `https://<username>.github.io/<repo>/jio.html`, then unlock with 2, 4, 6, 8.

**Hosting on GitHub Pages:** push the files to your repo, then Settings, Pages, choose the `main` branch. Upload all changed files in **one commit**. Several quick commits in a row cancel each other's deploys.

**On a computer, for testing:** serve the folder with any static server, for example `python3 -m http.server 8000`, then open `http://localhost:8000/jio.html`. Opening the file directly from disk will not load the ROMs.

---

## Project layout

```
jio.html            Launcher page (menu, lock screen, styles)
sync-config.js      Your Cloudflare Worker address
manifest.webapp     KaiOS app manifest (for installing as an app)
js/jio.js           Launcher logic: lock, menu, keys, speed, saving
js/other/cloudsave.js   Talks to the Worker (or GitHub directly)
js/GameBoyCore.js   The emulator (GameBoy Online)
js/GameBoyIO.js     Emulator settings and helpers
saves/              Cloud saves land here (created by the Worker)
*.gb, *.gbc         Game ROMs
mobile.html, index.xhtml   Original pages from the emulator project
```

---

## Troubleshooting

| Problem | What to try |
| --- | --- |
| Screen is blank and dark | That is the lock screen. Press 2, 4, 6, 8. |
| Site shows old behaviour after an update | The phone cached old files. Close the app fully and reopen. Script links carry a `?v=` number that you can raise to force a fresh download. |
| GitHub deploy shows many cancelled runs | You uploaded in several commits. Wait for the last run, or re-run it. Upload in one commit next time. |
| `CLOUD ERR: ...` after `*` | Open the Worker's `/ping` page. Check the token has Contents Read and write on this repo and has not expired. |
| `SAVED on phone. Cloud is OFF` | `CLOUD_WORKER_URL` in `sync-config.js` is empty, or the phone is using an old copy. |
| Old save missing | Check you are on the same website address as before. |
| Game feels slow | Weak phones may not reach 1.5x or higher. Speed 1x follows real Game Boy speed. |
| ROM not found | Check the file name in `GAMES` matches the file in the repo exactly, including capitals. |

---

## Credits and licence

The emulator is **GameBoy Online**, Copyright (C) 2010 - 2016 **Grant Galitz**, released under the MIT licence. The Jio phone launcher, save system and Worker were added on top.

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

Game Boy and Pokemon are trademarks of their respective owners. This project is not affiliated with or endorsed by them.
