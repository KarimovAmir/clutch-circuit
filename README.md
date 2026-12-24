# Clutch Circuit

A 60-second reaction game designed for an esports event booth. Visitors hit moving targets, build a streak, check their accuracy, and save a score to a local top-ten board.

## Play

[Open the live game](https://clutch-circuit-amir-2026.flowyghat16.chatgpt.site/)

Press **Start round**. Click or tap the glowing target, or press **Space**. **Escape** resets the round. After 60 seconds, enter a name to save the score. The leaderboard stays in this browser on this device.

## Run locally

Open `index.html` in a modern browser. No dependencies, account, network access, or build step are needed. Alternatively, run `python3 -m http.server 8000` in the repository and open `http://localhost:8000`.

## How it works

The target appears at randomized positions inside the arena. Hits score points with a capped streak bonus; misses reset the streak. A monotonic deadline controls the timer. The game stops when the tab becomes inactive so an unattended booth device cannot retain an active round. Player names are rendered as text.

## License

MIT. See [LICENSE](LICENSE).
