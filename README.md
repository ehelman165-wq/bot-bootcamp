# BOT BOOTCAMP: Train Your AI!

A booth **AI mini-games dashboard** for visitors aged about 7 and up, in English and Bahasa Melayu. Players enter a nickname, then land on the **🎮 AI GAME ZONE** and pick any of 5 games in any order. Each game takes about 1–2 minutes.
The game is `index.html` plus the `ai-or-real/` folder, which Mission 5 uses. It needs no server and no internet, and you don't build anything.

## The 5 games
| # | Mission | What the player does | AI idea it teaches |
|---|---------|---------------------|--------------------|
| 1 | Teach Bobo 🏫 | Sorts 8 monsters into friendly or grumpy. Bobo then takes an exam on new monsters. | Machine learning and training data ("garbage in, garbage out") |
| 2 | AI or Not? 🔍 | Quick yes/no on everyday things like face unlock, a calculator or a fan | What counts as AI and what doesn't |
| 3 | Catch the Fib! 🕵️ | Chatbot Bobo answers questions. Some answers are confidently wrong. | AI hallucination: always double-check |
| 4 | Cookie Quest 🍪 | Places lava, then watches Bobo learn the maze by trial and error | Reinforcement learning (rewards and penalties) |
| 5 | Real or AI? Dash 📷 | Bobo sprints down a highway. At each of 5 forks, the player picks the REAL photo instead of the AI fake. | AI-generated images and deepfakes: check the source |

After each game, a lesson card teaches the AI idea behind it, then the player goes back to the dashboard. The dashboard shows ✅ and the best score on finished games, and NEW on unplayed ones. Replaying a game keeps the best score. The **🏆 Get my certificate** button unlocks after 1 game. The certificate shows the total score, a rank (play all 5 to reach the top rank), the lessons from the games played, and today's leaderboard. The 🎮 button at the top of every game goes back to the dashboard.

Mission 1 really trains a small Naive Bayes classifier on the player's labels. If the player labels wrongly on purpose, Bobo really does get confused.
Mission 4 really runs Q-learning, so the yellow glow shows the robot's learned values.

## Game 5: REAL or AI? DASH 🏃 (`ai-or-real/`)
Bobo runs down a neon highway. At every fork there are two pictures of the same kind of thing: one **real photo** and one **AI-generated** image. The player swipes, taps or uses the ←/→ keys to run to the **REAL photo**. Bobo **sprints** between forks, with speed lines, and speeds up after each correct answer. When the pictures get close he **brakes hard and creeps in** for about 10 seconds, so players can study them. Then he stops and a 10-second countdown starts. Choosing faster earns bonus points. To change the timing, edit `START_SPEED`, `MAX_SPEED`, `SLOW_A` (where braking starts), `CRAWL` (creep speed) and `WAIT_MS` (countdown) in `ai-or-real/index.html`. To make a run shorter, lower `forksPerRun` in `CONFIG`. After each fork, the game shows which picture was which and a clue about how to spot the fake. Inside the dashboard it has 5 forks, and its score (up to 100) counts toward the certificate. Opened on its own at `ai-or-real/index.html`, it has 10 forks per run and 3 lives. The end screen shows 6 tips for spotting AI pictures and a leaderboard.
- 12 picture pairs (24 images, about 3.5 MB) from Wikimedia Commons. The AI images come from Commons' AI-generated categories. The real photos come from Commons "Quality images", which must be genuine photographs.
- Photo credits and licences are listed on the **Photo credits** screen. Keep that screen: the CC BY / CC BY-SA licences require it.
- **To add your own pairs:** put `name-real.jpg` and `name-ai.jpg` in `ai-or-real/img/`, then add an entry to the `PAIRS` list in `ai-or-real/index.html`, including a clue in both languages.
- It can also run on its own at `ai-or-real/index.html`, with its own title screen and leaderboard.

## Booth tips
- Play it in a browser on a tablet or laptop. Tap ⛶ on the title screen for fullscreen.
- If nobody taps for 75 seconds, the game goes back to the title screen.
- The leaderboard is saved in that browser on that device. Use "reset scores" under the leaderboard to clear it.
- To change the UiTM or event text, edit the `CONFIG` block near the top of the `<script>`.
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
