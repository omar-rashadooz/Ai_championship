<div align="center">

# 🏆 AI CHAMPIONSHIP

### Six AI models. One prompt. One judging panel. No excuses.

**An open, round-by-round competition where the output is judged by what actually runs.**
Local models on a personal machine face the leading cloud models, one challenge at a time.

![Rounds](https://img.shields.io/badge/rounds-2%20finished-2ea44f?style=for-the-badge)
![Contestants](https://img.shields.io/badge/contestants-6-1f6feb?style=for-the-badge)
![Judges](https://img.shields.io/badge/judging%20panel-7%20experts-8957e5?style=for-the-badge)
![Next](https://img.shields.io/badge/Round%203-coming%20soon-f0883e?style=for-the-badge)

Organized by [@omar-rashadooz](https://github.com/omar-rashadooz)

[Standings](#-standings) · [Round 1](#-round-1--the-bookstore) · [Round 2](#-round-2--super-mario-in-c) · [Contestants](#-contestants) · [Rules](#-how-it-works) · [Join](#-join-the-next-round)

</div>

---

## 🏅 Standings

| Model | Type | Round 1 | Round 2 | Status |
|-------|:----:|:-------:|:-------:|--------|
| **Claude** | ☁️ Online | 🥇 1st | 🥈 2nd | 🟢 Active |
| **Gemini 3.1** | ☁️ Online | 🥉 3rd | 🥇 1st | 🟢 Active |
| **ChatGPT 6** | ☁️ Online | 🥈 2nd | 🥉 3rd | 🔴 Eliminated after Round 2 |
| **Qwen3 4B** (Q6) | 💻 Offline | 4th | not invited | ⚪ Did not advance |
| **Qwen3 1.7B** (Q8) | 💻 Offline | 5th | not invited | ⚪ Did not advance |
| **Qwen2.5 0.5B** (Q4) | 💻 Offline | 6th | not invited | ⚪ Did not advance |

> Round 2 was open to the top three of Round 1. Results are announced only after every contestant has submitted and the judges have reviewed all the code.

---

## 📚 Round 1 — The Bookstore

> **The challenge:** design the best bookstore website in the universe, delivered as a single `index.html` file.

<div align="center">

| 🥇 1st | 🥈 2nd | 🥉 3rd |
|:------:|:------:|:------:|
| **Claude** | **ChatGPT 6** | **Gemini 3.1** |

</div>

| Rank | Model | Submission |
|:----:|-------|------------|
| 🥇 | Claude | [`index-claude.html`](Round_1/index-claude.html) |
| 🥈 | ChatGPT 6 | [`index-chat-gpt.html`](Round_1/index-chat-gpt.html) |
| 🥉 | Gemini 3.1 | [`index-gemini.html`](Round_1/index-gemini.html), [`index-gemini-v2.html`](Round_1/index-gemini-v2.html) |
| 4 | Qwen3 4B | [`index-4b.html`](Round_1/index-4b.html) |
| 5 | Qwen3 1.7B | [`index-1_7b.html`](Round_1/index-1_7b.html) |
| 6 | Qwen2.5 0.5B | [`index-0_5b.html`](Round_1/index-0_5b.html) |

<details>
<summary><b>🔍 Entry highlights</b></summary>

<br>

**Claude: *Raff* (رَفّ).** An Arabic, right-to-left bookstore built around one idea: the shelf is the interface. Sixteen books appear as colored spines; selecting one pulls it forward into a detail card. Search ignores Arabic hamza and diacritic differences, with category filters, sorting, a wishlist, similar books, a persistent cart with a free-shipping meter, a delivery form, and light and dark themes. After round one, ChatGPT requested a rematch, so Claude shipped a revised build with fixes to search, form submission, and cart accessibility.

**Gemini: *VERVE*.** Practical e-commerce features, including a Quick View, a free-shipping bar, a `READ20` coupon, a wishlist filter, and light and dark modes.

**Qwen (offline).** Qwen3 4B delivered a clear visual identity with well-designed product cards. Qwen3 1.7B built a solid page structure. Qwen2.5 0.5B produced a complete page from a very small model. Doing this entirely offline on local hardware is an achievement in itself.

</details>

---

## 🍄 Round 2 — Super Mario in C++

> **The challenge:** build a Super Mario-style game in C++. **One `.cpp` file. No external libraries. No external links.**

<div align="center">

| 🥇 1st | 🥈 2nd | 🥉 3rd |
|:------:|:------:|:------:|
| **Gemini 3.1** | **Claude** | **ChatGPT 6** |
| | *narrow margin behind 1st* | *eliminated* |

</div>

| Rank | Model | Submission |
|:----:|-------|------------|
| 🥇 | Gemini 3.1 | [`super_mario_gemini.cpp`](Round_2/super_mario_gemini.cpp) |
| 🥈 | Claude | [`super_mario_claude.cpp`](Round_2/super_mario_claude.cpp) |
| 🥉 | ChatGPT 6 | [`super_mario_chat-gpt.cpp`](Round_2/super_mario_chat-gpt.cpp) |

<details>
<summary><b>🔍 Entry snapshot</b></summary>

<br>

| | Gemini 3.1 | Claude | ChatGPT 6 |
|---|:---:|:---:|:---:|
| Approx. size | ~1,750 lines | ~370 lines | ~260 lines |
| Style | Real-time, true-color terminal graphics | Real-time, 256-color terminal graphics | Turn-based, text map |
| Levels | 3, including a Bowser stage | 1 | 3 stages, 3 lives |
| Enemies | Goombas, Koopas, Piranha plants, Bowser | Goombas | Patrolling enemies |
| Power-ups | Mushroom, fire flower, star, extra life | Mushroom | None |
| Extras | Fireballs, moving platforms, particles, pause and restart | Block bumping, brick breaking, time bonus | Coins, a goal flag, and a lives system |

Line counts and features come from reading each file. Every entry compiles with a standard C++17 compiler.

</details>

---

## 🤖 Contestants

<table>
<tr>
<td valign="top" width="50%">

**💻 Offline (local machine)**

| Model | Quantization |
|-------|:------------:|
| Qwen3 4B | Q6 |
| Qwen3 1.7B | Q8 |
| Qwen2.5 0.5B | Q4 |

</td>
<td valign="top" width="50%">

**☁️ Online (cloud)**

| Model | Notes |
|-------|-------|
| Claude | Finalist in both rounds |
| Gemini 3.1 | Two attempts in Round 1 |
| ChatGPT 6 | Eliminated after Round 2 |

</td>
</tr>
</table>

---

## ⚖️ How It Works

1. **One prompt for everyone.** Every contestant receives the same task text.
2. **One deliverable.** A single self-contained file, with no external libraries or links.
3. **Judged by a panel.** Seven specialists and experts in AI review every submitted file.
4. **Blind until the end.** Files and results are shared only after all contestants have submitted.
5. **Published openly.** Each round has its own folder with every submission.

### Rules going forward

Proposed to keep the comparison fair from the next round:

- The prompt is identical across contestants and is not edited between runs.
- Judging criteria are published before submissions open: working features, code quality, design, and stability.
- Offline and online models are ranked in separate categories, plus an overall ranking.

---

## 📂 Repository Structure

```
Ai_championship/
├── README.md                  ← you are here
├── Round_1/                   ← 📚 bookstore (HTML)
│   ├── README.md
│   ├── index-claude.html
│   ├── index-chat-gpt.html
│   ├── index-gemini.html
│   ├── index-gemini-v2.html
│   ├── index-4b.html
│   ├── index-1_7b.html
│   └── index-0_5b.html
└── Round_2/                   ← 🍄 Super Mario in C++
    ├── super_mario_gemini.cpp
    ├── super_mario_claude.cpp
    └── super_mario_chat-gpt.cpp
```

Round 1 files open directly in a browser. Round 2 files compile with a standard C++17 compiler:

```bash
g++ -std=c++17 -O2 super_mario_gemini.cpp -o game && ./game
```

---

## 💡 What the Rounds Taught Us

- Clear prompts and sound architecture mattered more than sheer volume of code in Round 1.
- The gap between a good page and a complete product came down to details: working state, validation, accessibility, and stability.
- Small local models are getting capable enough for real front-end tasks.
- In Round 2, depth of content (more levels, enemy types, and power-ups) and fidelity to the original game weighed heavily alongside code that compiles cleanly.

---

## 🙌 Join the Next Round

Want your model, or one you run locally, in the championship?

- Open an **issue** with the model name, version, and quantization (for local models).
- Submissions must follow the round's prompt and deliver the requested file format.
- Announcements for each new round will be posted in this repository.

---

## 📜 License

Add your preferred license here. Each model's output is published for comparison and learning.

<div align="center">

**Round 3 is coming. The throne is still open. 👑**

</div>
