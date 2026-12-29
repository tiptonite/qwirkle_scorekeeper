# Qwirkle Scorekeeper

A lightweight, mobile-friendly Qwirkle scorekeeper for GitHub Pages.

## Features
- 2–4 players, with rename and remove controls
- One-tap **QWIRKLE +12** button (6 points for the six-tile line + 6-point Qwirkle bonus)
- +1, +5, and custom point buttons
- Undo last scoring action
- Finish-game winner / tie display
- Scores and player list saved in the browser with localStorage

## Publish on GitHub Pages
1. Create a new GitHub repository (for example, `qwirkle-scorekeeper`).
2. Upload `index.html` and this `README.md` to the repository's root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. Wait for GitHub Pages to publish. Your site will be at `https://YOUR-USERNAME.github.io/qwirkle-scorekeeper/`.

No build step, dependencies, or server are required. Each device/browser stores its own game data; scores do not sync between devices.
