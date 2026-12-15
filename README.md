# Puzzle Gift

A Christmas escape-box puzzle game for the phone. A frozen chest is covered in eight padlocks. Each lock has a QR code hidden somewhere in the house, and each code opens a puzzle. Solve them all, open the box, and press the button inside.

The whole game is one self-contained `index.html` with plain HTML, CSS and JavaScript. It needs no build step and no framework. It is served by GitHub Pages.

**Play:** https://miketava.github.io/Lockbox/

> This README is spoiler-free. The answer key lives in the printable QR sheet, not in this repo.

---

## How it plays

1. **Code 0** is scanned with the phone's normal camera and opens the page.
2. **The title screen** is frosted over. Wipe the frost away with a finger, then tap **Tap to start**.
3. **Codes 1–8** are scanned inside the game with the **Scan a code** button, which opens a full-screen scanner. They can be found in any order. Each one unlocks a puzzle, including **The Note** (lock 1, the ribbon's knot in the middle of the gift):

   | # | Puzzle | Style |
   |---|--------|-------|
   | 1 | The Note | Escape-room combination lock |
   | 2 | Queens | One Santa hat per row, column and colour region |
   | 3 | Tango | Balance snowflakes and Christmas trees |
   | 4 | Zip | One path through every square, numbers in order |
   | 5 | Crossclimb | Word ladder |
   | 6 | Mini Sudoku | 6×6 sudoku |
   | 7 | Pinpoint | Guess the category |
   | 8 | Wend | Find the words that fill the grid |

4. **The Note** opens once code 1 is scanned, but can't be solved first. It has been torn into five scraps hidden inside other puzzles. Each scrap is earned by reaching a milestone in one of those puzzles. Scraps fly into a tray (bottom of the box screen, or beside the timer inside a puzzle). Back in The Note, new scraps arrive crumpled; a few taps smooth each one out, and they can be dragged into place.
   After a successful scan, a full-screen card shows which lock was found before its puzzle opens.
5. **Each solved lock** drops off the box and its ice melts. The snow gets heavier as more locks come off.
6. **With every lock off,** the lid opens and the view swoops down into the box to reveal an **ENGINE START** button. Pressing it plays the engine, a heat-wave shimmer clears the last of the frost, and the reveal card appears.

### Hard mode (the encore)

The end card offers **Up for a challenge?** Hard mode has eight harder puzzles (a 9×9 Queens, a Tango with almost no starting pieces, a Sudoku with only 9 clues, sparser Zip, a bigger Wend, a new ladder, a new Pinpoint and a 4-digit Note). Every lock is open from the start with no codes needed, and the torn note returns with new hiding spots. She gets 20 minutes on the clock (set by `hardTimeLimitMinutes` in CONFIG), and if time runs out she starts the challenge over. Opening the gift reveals a Christmas stocking, confetti and a cheer, then: *Congratulations! Enjoy the Christmas stocking surprises next!* Hard mode has its own save slot, so it never touches the gift's progress.

### The clock

There's a 10-minute limit across all puzzles. The clock only runs while a puzzle is open; time spent on the box screen or reading instructions doesn't count. Each puzzle's own time counts up in the centre of its header, and the time remaining sits underneath. In the last minute the music speeds up. Snow also piles up at the bottom of the screen as the clock runs down, and the snowfall turns into a blizzard for the last few locks. Finishing under the limit earns a bonus prize. Going over means a toll is due.

### Puzzle tools

Every puzzle has a bottom bar:

- **Undo** steps back one move. Undo and Reset cost no time.
- **Hint** has a 10-second cooldown between uses, and each hint adds 15 seconds to that puzzle's time (and the box clock).
- **Reset** clears the puzzle and asks for a second tap to confirm.

The **i** button in the header shows how to play.

Every move has its own little sound, and on Android a short vibration: ticks along a Zip path, sleigh bells for a Santa hat, a twinkle or a knock in Tango, tones and chimes in Sudoku. Reset clears the board one piece at a time.

---

## Files

```
index.html          the whole game
manifest.webmanifest  home-screen install settings (name, icons, portrait, standalone app window)
sw.js                 keeps the installed app working on patchy signal
assets/icon-*.png   home-screen icons
assets/car.jpg      the car on the reveal card
music/puzzles.mp3   main loop: muffled on the title/box screens, full volume inside puzzles
music/finale.mp3    plays once when the box opens
music/README.md     notes on the music files
```

## Editing

Most things worth changing live in the `CONFIG` block near the top of the script in `index.html`:

| Setting | What it does |
|---------|--------------|
| `revealTitle`, `revealLine` | Heading and subheading on the reveal card |
| `revealSteps` | The numbered steps on the reveal card |
| `revealFoot` | Closing note at the bottom of the card |
| `timeLimitMinutes` | The clock limit (default 10) |
| `beatClock` | Message for finishing under the limit |
| `tollDue` | Message for going over |
| `inOrder` | `false` (default) lets codes be scanned in any order; `true` requires them in number order |

The lock list (`LOCKS`) sets each lock's number, code, art and position on the chest. The puzzle data is in the `P` object and the `W_*` constants for Wend. Each was generated and checked by a solver to have exactly one solution, so hand edits can break that.

## Testing

Tap the **faint snowflake in the top-left corner three times quickly** to open the hidden debug menu:

- **test mode:** every lock can be tapped to play it, and each puzzle gets a **Skip** button.
- **fast clock (20×):** only shown in test mode; each second inside a puzzle counts as 20, to preview the snowdrift and the last-minute speed-up.
- **skip to hard mode / back to the gift:** jump between the two modes.
- **start over:** after a confirmation, puts every lock back on, resets the clock and scraps, and closes the box.

Progress is saved in the browser's local storage. Before handing the phone over: turn test mode off, tap **start over**, and check the phone isn't on silent. iPhones mute web audio when the silent switch is on.

## QR codes

- **Code 0** contains the page URL.
- **Codes 2–8** contain plain text tokens (`LOCKBOX-XXXX`) that only mean something inside the game. Scanning one with the normal camera does nothing useful, so the game can't be started early.

Each code has its number printed in the middle. Code 1 belongs to The Note, which no longer needs one, so it can be left out of the hunt. If a scan fails, the code can be typed in by hand with **Type it** in the scanner.

## Hosting

GitHub Pages serves `index.html` from the root of `main`: **Settings → Pages → Deploy from a branch → `main` / root**. On a free GitHub plan the repo has to be public for Pages to work.

The game is built for portrait. It asks the browser to lock to portrait (Android applies it when the page is installed to the home screen), and shows a "turn your phone upright" screen if it's held sideways anywhere else.

Live camera scanning needs HTTPS, which Pages provides. Where the camera is blocked, the **Use a photo** button reads a code from a photo instead.

## Credits

Made by Mike for Christmas 2026. The puzzle styles are an homage to a daily puzzle habit more than 300 days long. Music made with Suno.

## Best times

After the first real finish, the end cards keep her best normal and hard times (test-mode runs aren't recorded) and offer a replay of either mode without needing the QR codes. The hidden debug menu's "start over" also wipes the best times, so use it for a clean hand-over.
