# 🐺 RedditLens

**Decode any Reddit profile, subreddit, or pair of accounts.**

RedditLens turns raw Reddit history into something readable. Enter a username, a subreddit, or two usernames to compare, and it pulls the public post and comment history and analyses it with AI.

No login. No backend server. No account. It runs entirely in your browser as a single HTML file.

**▶ Use it now:** `https://YOUR-USERNAME.github.io/redditlens`
*(open the link, then use your browser's menu → **Install app** / **Add to Home screen**)*

---

## ✨ What it does

RedditLens has three modes, picked from the tabs at the top.

### 1. User Analysis
Type a username and press **Analyze**. History is loaded from Arctic Shift and organised into four tabs:

| Tab | What you get |
|---|---|
| **Posts** | Every post as a clean card (title, subreddit, score, body). Search by keyword or subreddit. More posts load as you scroll, month by month, going back in time. |
| **Comments** | Each comment with its subreddit, score and text. For replies, the parent comment is fetched so you can see what was being answered. Searchable and filterable like Posts. |
| **Breakdown** | Subreddit activity chart, posting streak tracker (current streak, longest streak, longest dry spell), reply depth analysis, and a radial "activity by hour" clock. A **Load More Data** button pulls more history on demand. |
| **Controversial** | The **Struggle Analysis** (see below), plus a **Quick AI Summary** that costs a single API call. |

Above the tabs, the **AI Stance Analysis** reads the loaded posts and comments and gives a verdict on the person's stance on AI, from strongly anti to strongly pro. You get a score, a written explanation and a confidence bar. Results are cached, and a rerun button gives a fresh take.

### 2. Subreddit Scanner
Point it at a whole subreddit:

- **AI Analysis:** scans posts and comments for AI-related keywords (hundreds of terms: ChatGPT, Claude, Gemini, LLM, AGI, vibe coding, hallucination and more) and has Gemini judge the community's overall stance, with a verdict banner and reasoning.
- **General Analysis:** describes the community's culture instead (inside jokes, unspoken rules, overall vibe) from up to 150 posts and 300 comments, and lists the most active users in that window.
- **Breakdown:** top redditors, activity over time (by month, week or day of week), an hour-of-day clock, post type breakdown, and a score distribution that doubles as a Top 10 posts leaderboard.

### 3. Alt Account Comparison
Enter two usernames to estimate how likely it is that the same person runs both.

- Local signals are computed in your browser with no AI: subreddit overlap, posting-time correlation, content duplication and activity handoff patterns.
- Writing style, humour and tone are then sent to Gemini for a second opinion.
- You get a verdict from *Unrelated* to *Very Likely*, a signal breakdown and a list of evidence points.

> ⚠️ This is a probability signal, **not proof**. Different people can share interests and look alike. Treat it as a lead, not a verdict.

---

## 🛡️ Struggle Analysis (support use only)

The Controversial tab scans a user's history for signs of distress, venting, hardship or emotional pain. It exists **for support, help and welfare purposes only**, never for mocking, judging or harming anyone.

Before it runs, you must confirm that you:

- are using it for support, help or welfare purposes only,
- will not use it to mock, judge or harm the user,
- understand the results are AI-generated and may misread context such as dark humour or sarcasm,
- will treat all findings with empathy and confidentiality.

The screen also shows roughly how many Gemini API calls the scan will use and warns that it can be slow.

---

## 🎮 Games and fun facts while you wait

Long scans can take minutes, so every long-running task shows a **Play while you wait** row and a live fun-facts card:

- 🐍 **Snake** (swipe to steer)
- 🔢 **2048** (swipe to merge, each tile its own colour)
- 🐺 **Azuna Dash** (a three-lane endless runner: swipe to change lane, jump and slide, with shield and Chaos Mode power-ups)
- 🧱 **Chaos Blocks** (a Tetris-style falling-blocks game)

High scores are saved on your device. Games pause automatically and tell you when the task finishes.

**Fun facts** are fetched live, never stored in the app, so they don't run out. Categories include gaming, paranormal, true crime, weird-but-real, space and science, TV, movies, history, music, anime and manga, internet and tech, mythology, today's headlines and "on this day". Each card has a source link, and tapping it skips to the next fact.

The games and facts appear during: profile loading, AI stance analysis, quick and struggle summaries, struggle analysis, subreddit scans and analysis, and alt account comparison.

---

## 🔑 Getting started: the Gemini API key

1. Open the app and look for the **Gemini API key** banner at the top.
2. Get a free key at [aistudio.google.com/apikey](https://aistudio.google.com/apikey). No credit card is needed.
3. Paste it into the banner.

The key is stored **only in your browser** and is sent **only to Google's API** when a request is made. Without a key you can still pull and browse raw post and comment history. Only the AI features are skipped.

---

## 📱 Install it like an app

RedditLens is a Progressive Web App.

- **Android (Chrome):** menu ⋮ → **Install app** or **Add to Home screen**
- **iPhone (Safari):** Share → **Add to Home Screen**

The installed app always checks for the newest version when you open it, so updates arrive automatically with no reinstall.

---

## 🔒 Privacy

- There is **no RedditLens server**. Everything runs in your browser.
- Requests go directly from your device to: **Arctic Shift** (public Reddit data), **Google Gemini** (AI analysis, only when you use AI features), and **Wikipedia, Wikimedia and a trivia service** (fun facts only).
- Your API key, search history, cached analyses and game scores are stored locally in your browser.
- Cached results mean revisiting a profile costs no extra Gemini calls unless you press rerun.

---

## ⚙️ Good to know

- **Data comes from Arctic Shift**, a public Reddit archive. It can occasionally be slow or time out. If some batches fail, RedditLens shows what it already loaded and keeps retrying in the background until it reaches its limits (150 posts and 300 comments), instead of failing the whole search.
- **Gemini free-tier limits** apply. Large or very active subreddits can take 10 to 20 minutes, so start a scan and do something else.
- **Everything the AI says is judgment, not fact.** Sentiment scores, community vibes, struggle analysis and alt-account comparisons are starting points for your own thinking.
- Handle other people's information with care.

---

## 🎨 Themes and extras

- **Themes:** Crimson (default gothic red), Forest, and an Accessible theme for better readability.
- **Search history** drawer to jump back to previous lookups.
- **More Information** button reopens the in-app guide and Terms and Conditions at any time.

---

## 🗂️ Project files

| File | Purpose |
|---|---|
| `index.html` | The entire app (HTML, CSS and JavaScript in one file) |
| `manifest.webmanifest` | Makes the app installable (name, colours, icons) |
| `sw.js` | Service worker that always fetches the newest version first |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` | App icons |

### Publishing and updating (maintainer)

The app is served with GitHub Pages from the `main` branch (`/ (root)`). To update it, replace `index.html` and commit. Visitors get the new version the next time they open the app.

---

## 🧰 Built with

Vanilla HTML, CSS and JavaScript in a single file, with the Gemini API, the Arctic Shift API, and the Wikipedia and Wikimedia APIs. No frameworks, no build step, no backend. Built entirely on a phone.

Fun fact text comes from Wikipedia and is available under [CC BY-SA](https://creativecommons.org/licenses/by-sa/4.0/). Each card links to its source.

---

## 👤 Credits

Made by **u/AngelOfChaos06062** (formerly u/bullettothechest).

The wolfgirl emblem and the character **Azuna** are original creations and part of the project's visual identity.

---

## ⚖️ Disclaimer

RedditLens is an independent project and is not affiliated with, endorsed by, or sponsored by Reddit, Google, Arctic Shift or Wikipedia. It works with publicly archived data and AI-generated analysis that may be inaccurate. You are solely responsible for how you use the results. The creator accepts no liability for any use or misuse. Full terms are available in the app under **More Information**.

## 📄 Copyright and license

**© 2026 AzunaChaos. All rights reserved.**

This project is **not open source**. The code, design, text, artwork, icons and the character Azuna may not be copied, modified, redistributed, re-hosted, sold or used to make derivative works without written permission. Viewing the source does not grant any licence to use it. You are welcome to use the app through its official link. See [LICENSE](LICENSE) and the Terms inside the app.

The only exceptions are the rights GitHub's Terms of Service give to every user: viewing this repository and forking it within GitHub.
