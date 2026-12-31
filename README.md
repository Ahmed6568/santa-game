# Gift Dash

A festive endless runner that lives in a single HTML file. Tap, click or press Space to jump, and tap again in the air for a second jump, clearing the gifts that fall in your path.

Everything is drawn with the Canvas 2D API at runtime: the runner, the weather, the gifts and the scenery. No images, no fonts, no network calls, no build step. One file runs the whole game.

## Play

Open `index.html` in any browser, or use the Pages link for this repository: https://ahmed6568.github.io/santa-game/

## How it plays

- **Jump** - tap the screen, click, or press Space. Tap twice for a double jump.
- **Six levels** - 1 Snow (Santa), 2 Sea (shark), 3 Road (motorbike), 4 Desert (cat), 5 Uphill (car), 6 Downhill (tractor). Pick any level from the menu.
- **No timer** - there is no level clock. You play until you crash.
- **Gifts are the obstacles** - gifts fall continuously and you jump over them. Every gift you clear scores points.
- **Keys** - every 20 gifts you collect in a row earns a key. A key is spent to continue after a crash.
- **Stop sign** - a stop sign pauses each level partway through. Press Continue (or Enter) to carry on.
- **Celebration** - confetti and a fanfare every 30 gifts.
- **Score** - distance plus 10 points per gift. Your best score and your current run are kept in the browser.
- **Sound** - each level has its own ambient sound. There is no music track.

## Android app

`santa-gift-dash-v20.apk` is the same game packaged as a single-screen Android app that loads the HTML from the APK's assets in a WebView.

- Label: **Santa Claus**
- Package: `com.mido.game`
- Version: 20
- Size: about 65 KB

Copy it to an Android phone and open it. You may have to allow installs from your browser or file manager the first time. Later builds upgrade in place because they are signed with the same key.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The complete game source |
| `santa-gift-dash-v20.apk` | Signed Android build of the same game |

## Editing

The game is plain JavaScript in one file. Open `index.html`, change the drawing or the physics constants near the top of the script, and reload the page. To ship a new APK, drop the edited file into an Android project's `assets/` folder and rebuild.
