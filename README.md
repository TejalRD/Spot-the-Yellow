# Spot the Yellow 🌙
 
A tiny daily game for noticing the good in your own life.
 
## Why it exists
 
Your brain gets good at whatever you practise noticing. It's easy to fall into the habit of noticing what's missing: what others have, what went wrong, what could have been.
 
The idea comes from a simple observation. If someone asks you to look for blue, suddenly you see blue everywhere. If they ask you to look for yellow, the blue fades into the background. Spot the Yellow is a small daily practice in looking for yellow: spotting the good in your own day and taking a moment to appreciate it.
 
Every point you earn becomes a glowing firefly in a moonlit meadow.
 
## How to play
 
There are three moves:
 
| Move | Points | What it means |
| --- | --- | --- |
| **Spotted yellow** | +1 | You noticed something good in your own life. Small things count, like a good coffee or a bug you finally fixed. |
| **Caught one** | +2 | You caught yourself comparing or looping on "what if". You don't have to stop the thought. Noticing it is the win. |
| **What if → what now** | +3 | You turned a "what if" into one small step you can actually take. |
 
Six points a day fills the goal ring. The only score worth beating is your own from last week.
 
## Features
 
- A moonlit meadow that fills with fireflies as you play
- A daily goal ring
- Today's log, with undo for any entry
- Points per day for this week, compared with last week
- A forgiving streak: one missed day pauses it, and only two in a row end it
- A Sunday check-in for a one-line weekly reflection
 
## Privacy
 
Everything is stored in your browser with `localStorage`. There's no account, no server and no tracking, so your entries never leave your device.
 
That also means:
- Each device and browser keeps its own separate record.
- Clearing your browser data, or using a private window, erases your progress.
 
## Run it locally
 
It's a single HTML file with no build step and no dependencies to install. Just open `index.html` in any modern browser.
 
## Deploy to GitHub Pages
 
1. Push `index.html` (and this README) to a repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then pick `main` and the `/ (root)` folder.
4. After a minute or two, the game is live at `https://<your-username>.github.io/<repo-name>/`.
 
To use your own domain, add it under **Custom domain** on the same settings page.
 
## Built with
 
- Plain HTML, CSS and JavaScript in one file
- Inline SVG for the meadow scene
- [Fredoka](https://fonts.google.com/specimen/Fredoka) and [Inter](https://fonts.google.com/specimen/Inter) from Google Fonts
- `localStorage` for saving progress
 
## Make it your own
 
A few values near the top of the script are easy to change:
 
- `GOAL`: the daily points goal (default `6`)
- `PTS`: points for each move
- `MODES`: the prompts and hint text for each move
 
Colours live in the CSS variables at the top of the file, under `:root`.
 
