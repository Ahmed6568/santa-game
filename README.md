# Santa's Gift Dash

A festive endless runner that lives in a single HTML file. Tap, click or press Space to make Santa jump, and tap again in the air for a second jump, clearing gift boxes on a snowy night.

Everything is drawn with the Canvas 2D API at runtime: Santa, the snow, the gifts, the moon and the trees. No images, no fonts, no network calls, no build step. One file runs the whole game.

## Play

Open `index.html` in any browser, or use the Pages link for this repository.

## How it plays

- **Jump** - tap the screen, click, or press Space. Tap twice for a double jump.
- **Levels** - 10 levels of 60 seconds each, with gifts dropping continuously.
- **Suits** - pick a red, blue or green Santa on the menu before you start.
- **Keys** - every 10 gifts you take in a row earns a key. A key buys you a retry after a crash.
- **Score** - distance plus 10 points per gift. Your best score and unlocked levels are kept in the browser.

## Android app

`santa-gift-dash-v15.apk` is the same game packaged as a single-screen Android app that loads the HTML from the APK's assets in a WebView.

- Label: **Santa Claus**
- Package: `com.mido.game`
- Version: 15
- Size: about 61 KB

Copy it to an Android phone and open it. You may have to allow installs from your browser or file manager the first time. Later builds upgrade in place because they are signed with the same key.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The complete game source |
| `santa-gift-dash-v15.apk` | Signed Android build of the same game |

## Editing

The game is plain JavaScript in one file. Open `index.html`, change the drawing or the physics constants near the top of the script, and reload the page. To ship a new APK, drop the edited file into an Android project's `assets/` folder and rebuild.
