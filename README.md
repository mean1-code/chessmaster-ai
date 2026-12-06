# Chessmaster AI

A free chess game that runs in your browser. Includes Play vs AI (Starter to Master), Two Player on one device, a timer, undo, move history, sound, and Coach Mode with three levels: Basic (shows where pieces can move, hints, mistake alerts), Learner (adds strategy tips) and Beginner (also suggests the best move), plus lessons, puzzles, chat and voice.

## Put it on GitHub (step by step)
1. Sign in at github.com (create a free account if needed).
2. Click the **+** at the top right, then **New repository**.
3. Name it `chessmaster-ai`, leave it **Public**, tick **Add a README file**, then click **Create repository**.
4. Click **Add file**, then **Upload files**. Drag in `index.html` and `logo.svg` from this folder, then click **Commit changes**.
5. Open **Settings**, then **Pages** in the left menu.
6. Under **Build and deployment**, set Source to **Deploy from a branch**, choose branch `main` and folder `/ (root)`, then click **Save**.
7. Wait a minute or two and refresh. Your game link appears at the top of that page: `https://YOUR-USERNAME.github.io/chessmaster-ai/`.

## Testing on your laptop first
Double-click `index.html` to open it in your browser. You need an internet connection, because the chess rules library and Stockfish load from a CDN.

## Notes
- The AI uses Stockfish when it loads. If it cannot load, a simpler built-in engine plays instead, so the game always works.
- Unlockable chess sets and logo polish come in stage 3. Coach points are already being saved for it.

## Online games (two devices, free)
1. Player 1 opens the game, taps **Online Game**, then **Create game**, and shares the code or link.
2. Player 2 opens the link (or taps **Online Game**, types the code and taps **Join**).
3. Keep both pages open during the game. Phones are kept awake while playing.
4. If two devices cannot connect (strict Wi-Fi or mobile networks), try mobile data or a phone hotspot. For an extra free fallback, sign up for a free Open Relay account and paste its TURN details into the `TURN` list near the top of the online section in `index.html`.

## Special events
On special dates (New Year, Spectacular Spring on 1 May, Easter, Awesome Autumn on 1 September, Halloween and Christmas) a visitor knocks on the door on the main menu and gives bonus points, once per event. Easter moves every year, so the game works out the date itself. To preview an event, add `?event=easter` (or `xmas`, `halloween`, `spring`, `autumn`, `newyear`) to the end of the game link. Preview mode gives no points.

## Board views
The **View** button under the board switches between **Flat**, **Tilt** (the board leans back and the pieces stand up) and **3D** (a real 3D board you can spin with a finger or the mouse, and zoom with a pinch or the scroll wheel). Tap or click a square in any view to play. If a device cannot run real 3D, the game stays on Tilt instead. Your choice is remembered.

## Fun Mode
A separate mode on the main menu. Play the computer or a friend on the same device, with original character sets (Super Heroes, Dragons and Wizards, Dino Rumble). Every capture is a comic book battle with a burst, a word like POW! and a shake. Each player starts with one Knockout Card (removes any enemy piece except the king and queen) and one Shield Card (protects one of your pieces for 3 turns). You also earn Shield Cards by making the first capture of a game, and when your shield blocks a Knockout. Capture 5 pieces to earn a Super Queen card, which attacks any one enemy piece except the king. Using a card uses your turn.
