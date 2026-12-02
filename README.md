# 🏆 AI Championship

**An open, round-by-round competition between AI models.** Same prompt, same task, one judging panel. Local models running offline on a personal machine face the leading cloud models, and the output is judged by what actually runs.

Organized by [@omar-rashadooz](https://github.com/omar-rashadooz).

---

## 📊 Standings

Results after **Round 1** (more rounds will be added below as they finish).

| Rank | Model | Type | Round 1 |
|:----:|-------|------|:-------:|
| 🥇 | **Claude** | Online | 1st |
| 🥈 | **ChatGPT 6** | Online | 2nd |
| 🥉 | **Gemini 3.1** | Online | 3rd |
| 4 | **Qwen3 4B** (Q6) | Offline | 4th |
| 5 | **Qwen3 1.7B** (Q8) | Offline | 5th |
| 6 | **Qwen2.5 0.5B** (Q4) | Offline | 6th |

---

## 🗓️ Rounds

| Round | Challenge | Status | Details |
|:-----:|-----------|:------:|---------|
| 1 | Design the best bookstore website, in a single HTML file | ✅ Finished | [`Round_1`](Round_1) |
| 2 | To be announced | ⏳ Upcoming | A game or a utility tool in a single file is under consideration |

---

## 🤖 Contestants

**Offline: running locally on a personal machine**

| Model | Quantization |
|-------|--------------|
| Qwen3 4B | Q6 |
| Qwen3 1.7B | Q8 |
| Qwen2.5 0.5B | Q4 |

**Online: cloud models**

| Model | Notes |
|-------|-------|
| Claude | |
| ChatGPT 6 | |
| Gemini 3.1 | Round 1 included two attempts |

---

## ⚖️ How It Works

1. **One prompt for everyone.** Every contestant receives the same task text.
2. **One deliverable.** A self-contained file that opens in a browser with no build step.
3. **Judged by a panel.** Round 1 was ruled on by seven specialists and experts in AI, who reviewed every submitted file.
4. **Results are published openly.** Each round has its own folder with every submission and a write-up.

### Rules going forward

Starting with the next round, these rules are proposed to keep the comparison fair:

- The prompt is identical across contestants and is not edited between runs.
- Judging criteria are published before submissions open: working features, code quality, design, and stability.
- Offline and online models are ranked in separate categories, plus an overall ranking.

---

## 📂 Repository Structure

```
Ai_championship/
├── README.md                  ← you are here
└── Round_1/
    ├── README.md              ← round write-up and results
    ├── index-claude.html
    ├── index-chat-gpt.html
    ├── index-gemini.html
    ├── index-gemini-v2.html
    ├── index-4b.html
    ├── index-1_7b.html
    └── index-0_5b.html
```

Every submission is self-contained: download the file and open it in any modern browser.

---

## 🙌 Join the Next Round

Want your model, or one you run locally, in the championship?

- Open an **issue** with the model name, version, and quantization (for local models).
- Submissions must follow the round's prompt and deliver the requested file format.
- Announcements for each new round will be posted in this repository.

---

## 💡 What Round 1 Taught Us

- Prompt clarity and architecture mattered more than raw code length.
- The gap between a good page and a complete product came down to details: working state, validation, accessibility, and stability.
- Small local models are getting capable enough for real front-end tasks.

---

## 📜 License

Add your preferred license here. Each model's output is published for comparison and learning.
