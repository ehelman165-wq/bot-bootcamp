# BOT BOOTCAMP: Train Your AI!

A booth **AI mini-games dashboard** for visitors aged about 7 and up, in English and Bahasa Melayu. Players enter a nickname, then pick any of 5 games on the dashboard, in any order. Each game takes about 1–2 minutes.
The game is `index.html` plus the `ai-or-real/` folder, which Game 5 uses. It needs no server and no internet, and you don't build anything.

## The 5 games
| # | Game | What the player does | AI idea it teaches |
|---|------|---------------------|--------------------|
| 1 | Teach Bobo | **Level 1:** a visual key shows "horns = Grumpy, no horns = Friendly". Label 6 monsters against a 5-second timer. **Level 2:** pick 2 monsters from the Grumpy column and 2 from the Friendly column to teach Bobo. Bobo notices colour first. A live **"What Bobo will learn"** box turns red, amber or green as you pick: red if colour separates the groups, green if both sides share the same colours, so only the horns differ. Then Bobo sits an 8-monster exam with tricky monsters, and a "Why?" card explains the result. | Training data and bias |
| 2 | AI or Not? | 10 everyday gadgets from a pool of 24, including tricky ones like a barcode scanner or a fraud alert. The mix of answers changes every game. The timer shrinks from 6 s to under 3 s, and streaks multiply points (x1.5, then x2). | What counts as AI |
| 3 | Catch the Fib | 8 chatbot answers, including common myths such as "we only use 10% of our brains". The number of fibs varies (3–5), with a 12-second answer timer. A meter always shows Bobo as 94–99% confident, even when wrong. | AI hallucination |
| 4 | Cookie Quest | Design a lava maze on a 7×7 board, with up to 14 lava squares. A live preview shows the route length, the difficulty, and "If Bobo learns it: X points · If not: Y". Points = 20 + 4 × (route − 12) + 2 × lava, or 10 + lava if Bobo fails. Bobo has a limited training budget. In testing, routes up to 24 steps were always learned, while the longest mazes (26–28 steps) were learned only about half the time, so going for maximum points is a real gamble. | Reinforcement learning |
| 5 | Real or AI? | Bobo sprints down a road. At each of 6 forks, the player picks the real photo over the AI fake. Pictures go from easy to hard, and thinking time shrinks from 10 s to 4 s. | AI images and deepfakes |

After each game, a lesson card explains the AI idea behind it, then the player goes back to the dashboard. The dashboard shows each finished game's best score. Replaying a game keeps the best score. The **Your score** card shows the total, a rank and the player's position on today's leaderboard. **Done, next player** returns to the start screen for the next visitor. Scores are saved to the leaderboard automatically after every game.

**Made for people with no AI background:**
- Every game's intro screen has a 3-step **How to play** list.
- Every lesson card has a plain-language explanation and a **Where you'll see this** real-life example (spam filters, ChatGPT, WhatsApp photos, robots).
- While playing, hints keep the key idea on screen. For example, AI or Not? shows "AI learns from data. Fixed rules mean no AI."
- After the exam, Teach Bobo explains **why** Bobo passed or failed, based on the examples the player actually chose.
- Low scores get encouraging messages that repeat the key lesson.

**Score spread (tested by auto-playing each game):** Teach Bobo 20–100 · AI or Not? 0–180 · Catch the Fib 0–135 · Cookie Quest 20–112 · Real or AI? 0–139. Speed, accuracy, streaks and (in Cookie Quest) maze design all change the score.

These are real AI techniques: Game 1 trains a small Naive Bayes classifier on the player's chosen examples, and Game 4 runs Q-learning. The shaded squares in Game 4 show what the robot has learned.

## Game 5: Real or AI? (`ai-or-real/`)
- **Controls:** swipe, tap, or use the ←/→ keys.
- **Pacing:** Bobo sprints between forks, then brakes and creeps toward the pictures. Then a countdown starts. It begins at 10 s and drops each fork, down to 4 s.
- **Ordering and points:** pairs are tagged easy, medium or hard. Each run goes from easy to hard, and harder pairs score more.
- **Run length:** inside the dashboard, it has 6 forks and 3 lives. Opened on its own at `ai-or-real/index.html`, it has 10 forks, its own title screen and its own leaderboard.
- **Timing settings:** `WAIT_BASE`, `WAIT_MIN`, `START_SPEED`, `MAX_SPEED`, `SLOW_A` and `CRAWL` in `ai-or-real/index.html`.
- **Pictures:** 26 pairs (52 images, about 7 MB). Each round uses 10 of them (6 in the main game), and the game remembers which pairs this device has already shown, so a replay shows new pictures until all have been used. They come from Wikimedia Commons. The AI images come from Commons' AI-generated categories. The real photos come from Commons "Quality images", which must be genuine photographs.
- **Photo credits:** licences are listed on the Photo credits screen of the standalone game. Keep that screen: the CC BY / CC BY-SA licences require it.
- **Adding pairs:** put `name-real.jpg` and `name-ai.jpg` in `ai-or-real/img/`, then add an entry to `PAIRS` with a difficulty (`"d": 1`, `2` or `3`) and a clue in both languages.

## Shared live leaderboard (Firebase)
- **What it does:** scores from every device are saved to a Firebase Realtime Database (project `bot-bootcamp`, Singapore). The booth screen and visitors' phones show the same "Top trainers today" board, and it updates live. The badge reads **Live · shared** when connected, or **This device only** when offline. Offline, the game falls back to the device's own scores.
- **Address:** set in `CONFIG.firebaseDb` in `index.html`. Clear it (`""`) to go back to device-only scores.
- **Daily reset:** scores are stored per day (`/lb/YYYY-MM-DD/`), so the board resets automatically each day.
- **Security rules:** in `database.rules.json`, already published. Anyone can read the board. Writes must be a valid score (name 1–14 characters, avatar 0–7, score 0–1000). Deleting entries and writing anywhere else is blocked.
- **Name filter:** nicknames with common rude words (English and BM) become "Trainer ###".
- **Removing a name:** in the Firebase console, open Realtime Database → Data → `lb` → today's date, then delete the entry.
- **Free plan limits:** up to 100 devices connected at once, which is plenty for a booth.
- The standalone Real or AI? page (`/ai-or-real/`) has its own shared live board, "Top photo detectives today", stored under `/dash/YYYY-MM-DD/` with the same protections (score 0–10000).

## Booth tips
- Play it in a browser on a tablet or laptop. Tap ⛶ on the title screen for fullscreen.
- If nobody taps for 75 seconds, the game goes back to the title screen.
- The leaderboard is saved in that browser on that device. Use "reset scores" under the leaderboard to clear it.
- To change how long the game waits before returning to the start screen, edit `idleSeconds` in the `CONFIG` block near the top of the `<script>`.
- **Backup plan:** if the booth Wi-Fi is bad, double-click `index.html` and it runs offline.

## Free deployment

### Option A: Cloudflare Pages (easiest, about 2 minutes, no git)
1. Go to https://dash.cloudflare.com and sign up or log in. The account is free.
2. Open **Workers & Pages**, click **Create**, choose the **Pages** tab, then **Upload assets** (Direct Upload).
3. Name the project, for example `bot-bootcamp`. Drag the **`bot-bootcamp` folder** (the one with `index.html` in it) onto the page, then click **Deploy**.
4. Your link will be `https://bot-bootcamp.pages.dev`.

### Option B: GitHub Pages
1. On https://github.com, create a new **public** repository, for example `bot-bootcamp`.
2. Click **Add file** then **Upload files**. Drag in **everything inside** `bot-bootcamp` (`index.html`, `README.md` and the whole `ai-or-real` folder), then click **Commit**.
3. Go to **Settings**, then **Pages**. Under Source, pick **Deploy from a branch**, then branch `main` and folder `/ (root)`, and click **Save**.
4. After about 1 minute your link will be `https://<your-username>.github.io/bot-bootcamp/`.

Tip: turn the link into a QR code (any free QR generator works) and print it, so visitors can play on their own phones too.
