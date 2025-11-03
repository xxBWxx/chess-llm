# 🧠♟️ ChessLLM

**ChessLLM** is a minimal chess engine powered by Large Language Models (LLMs).  
It allows you to **play chess against an AI model** like GPT-3.5-turbo-instruct — the only model (so far) that plays reasonably well.

This project is intentionally simple — just enough to get everything working smoothly.  
Future improvements may come, but for now, it’s a clean, lightweight proof of concept.

👉 You can play a running version of this bot (using my API key) [on Lichess](https://lichess.org/?user=gpt35-turbo-instruct#friend).

## 📘 Overview

**ChessLLM** acts as a chess engine that communicates with a Large Language Model.  
It sends the **current game state as PGN (Portable Game Notation)** and receives the model’s move in return.

For example, after a standard King's Pawn opening:

```text
[White "Garry Kasparov"]
[Black "Magnus Carlsen"]
[Result "1/2-1/2"]
[WhiteElo "2900"]
[BlackElo "2800"]
```

```text
1. e4

The model might reply with:
e5

This means the engine interprets and executes the move `e5`.

```

## ⚙️ Installation

This project has minimal dependencies. To install everything you need:

```bash
pip install -r requirements.txt
```

If you want to run the Lichess bot, install its dependencies too:

```bash
pip install -r lichess-bot/requirements.txt
```

## 🔑 Setup

### 1. Add your OpenAI API key

Create a file named `OPENAI_API_KEY` in the project root and paste your OpenAI API key inside.

---

### 2. Run as a UCI Engine

If you already have a **UCI-compliant chess interface**, you can load this engine directly:

```bash
./uci_engine.py
```

This allows you to play against the model using any GUI or chess client that supports UCI.

### 3. Run as a Lichess Bot

The `lichess-bot/` directory is a lightly modified fork of [lichess-bot](https://github.com/lichess-bot-devs/lichess-bot),  
with some extra tweaks to make the bot **chatty** and **explain its moves**.

To run your own bot:

1. Create a new Lichess account (recommended).
2. Obtain a **Lichess API key** and enable **Bot mode** on the account.
3. Follow the steps in the [lichess-bot README](lichess-bot/README.md).
4. Put your API key in the first line of `config.yml`.

## 🚀 Possible Improvements

While the project works, there’s plenty of room to experiment. Some ideas for future versions include:

- **Search and Move Optimization** — instead of taking the model’s top-1 move, sample several candidates and evaluate the best one.
- **Resignation Logic** — detect clearly lost positions and resign automatically.
- **Model Support** — add compatibility with other LLMs once they become competent at chess.
