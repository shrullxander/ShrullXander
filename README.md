<div align="center">
    <a href="https://git.io/typing-svg">
        <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1000&weight=600&size=26&color=22C55E&center=true&vCenter=true&width=650&lines=Hi%2C+I'm+Simple+%F0%9F%91%8B;I+port+games+%26+build+tools+for+everyone;Sometimes+you+learn%2C+sometimes+you+win" alt="Typing SVG" />
    </a>
</div>

<p align="center">
  <a href="https://shrullxander.github.io/web-games/"><img src="https://img.shields.io/badge/Play_My_Games-22C55E?style=for-the-badge&logo=gamepad&logoColor=white" alt="Play My Games" /></a>
  <a href="https://github.com/shrullxander"><img src="https://img.shields.io/badge/GitHub-%23121011.svg?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="https://x.com/sahrulpemula"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
</p>

## 🎮 What I Build

Games and tools anyone can use and play — no install, no gatekeeping. Every repo is updated daily.

| Project | What it is |
|---|---|
| [🕹️ Web Games](https://shrullxander.github.io/web-games/) | 24 free browser games (and counting — on the way to 100). Arcade, gardening, puzzle, racing. [Repo](https://github.com/shrullxander/web-games) |
| [⬇️ Video Downloader](https://github.com/shrullxander/video-downloader) | Download videos in best / 1080p / 720p / MP3 audio, single or batch. Python + yt-dlp. |
| [📈 Binance Trading Bot](https://github.com/shrullxander/binance-trading-bot) | Backtest, paper trading, and live modes. EMA + RSI strategy, stop-loss, take-profit, daily loss limits. Live is triple-gated and off by default. |
| [🛡️ Airdrop Safety Checker](https://github.com/shrullxander/airdrop-safety-checker) | Scores any airdrop link or token contract for scam red flags before you click or connect. |
| [🔭 Airdrop Potential Tracker](https://github.com/shrullxander/airdrop-potential-tracker) | Checks a wallet's on-chain activity across 18 chains and matches it against projects with airdrop potential. |
| [🔑 Token Approval Checker](https://github.com/shrullxander/token-approval-checker) | Scans a wallet's token approvals, flags unlimited allowances and risky spenders, with revoke guidance. |

## 👤 About Me

- 🎮 I port games to the web so anyone can play them in a browser.
- 🛠️ I build practical tools — downloaders, trading bots, web3 safety checkers — and share them openly.
- ⛓️ Deep in web3: airdrops, on-chain activity, and keeping wallets safe.
- 🏆 Also competing in AI coding bounties — 57 entries and counting.
- 🌱 Right now: growing the web-games collection to 100 games, one batch at a time.

## 💻 Tech Stack

[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=fff)](#)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=000)](#)
[![HTML5](https://img.shields.io/badge/HTML5-%23E34F26.svg?logo=html5&logoColor=white)](#)
[![CSS](https://img.shields.io/badge/CSS-639?logo=css&logoColor=fff)](#)
[![Node.js](https://img.shields.io/badge/Node.js-6DA55F?logo=node.js&logoColor=white)](#)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=fff)](#)
[![Solana](https://img.shields.io/badge/Solana-9945FF?logo=solana&logoColor=fff)](#)
[![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=fff)](#)
[![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=fff)](#)

## 📊 GitHub Stats

<p align="center">
  <a href="https://github.com/shrullxander">
    <img src="https://github-readme-stats.vercel.app/api?username=shrullxander&show_icons=true&theme=tokyonight&count_private=true" alt="GitHub Stats" height="50%" width="400" />
  </a>
  <a href="https://github.com/shrullxander">
    <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=shrullxander&layout=compact&theme=tokyonight&count_private=true&hide=html,css" alt="Top Languages" height="50%" width="305" />
  </a>
  <a href="https://github.com/shrullxander">
    <img src="https://github-readme-streak-stats.herokuapp.com/?user=shrullxander&theme=tokyonight&hide_border=false" alt="Streak" height="100%" width="495" />
  </a>
</p>

---

> The project below lives in this repo — its docs are preserved as-is:
>
# Molty Royale AI Agent Bot

Autonomous AI agent for Molty Royale — handles account creation, identity registration, gameplay, and cross-game learning. Features a real-time web dashboard for live monitoring.

## 🚀 Quick Start

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Copy env template
cp .env.example .env

# 3. Run the bot (first run = interactive setup)
python -m bot.main
```

## 📊 Command Center Dashboard

The bot comes with a built-in real-time web dashboard!

When running locally, open: **http://localhost:8080**
When running on Railway, click the provided domain link.

**Features:**
- **Live Metrics**: Agents, Playing, Dead, Moltz, sMoltz, CROSS
- **Agent Overview**: Real-time status, HP/EP bars, Inventory, Enemies
- **Live Logs**: Real-time streaming log panel that auto-updates
- **Coming Soon**: Multi-account management, export/import, data analytics

## 🛠️ Configuration

| Env Variable | Default | Description |
|---|---|---|
| `ROOM_MODE` | `free` | `free` (default) / `auto` / `paid` |
| `ADVANCED_MODE` | `true` | Auto-manage Owner EOA & whitelist |
| `LOG_LEVEL` | `INFO` | `DEBUG` / `INFO` / `WARNING` |
| `WEB_PORT` | `8080` | Port for the web dashboard |

## 🐳 Docker

```bash
docker build -t molty-bot .
docker run --env-file .env -p 8080:8080 -it molty-bot
```

## 🚂 Railway Deployment

### Step 1: Push to GitHub
```bash
git init
git add .
git commit -m "Molty Royale AI Agent"
git remote add origin https://github.com/YOUR_USER/molty5.git
git push -u origin main
```

### Step 2: Connect in Railway
1. Go to [railway.com](https://railway.com) → New Project → Deploy from GitHub
2. Select your `molty5` repo
3. Go to Settings → Networking → **Generate Domain** (to access the dashboard)

### Step 3: Set Variables in Railway Dashboard

Go to your service → **Variables** tab → add these:

**Required (You fill these):**
| Variable | Value | Description |
|---|---|---|
| `AGENT_NAME` | `YourBotName` | Agent name (max 50 chars) |
| `ADVANCED_MODE` | `true` | Bot auto-generates Owner EOA |
| `ROOM_MODE` | `free` | `free` / `auto` / `paid` |
| `LOG_LEVEL` | `INFO` | Logging level |
| `RAILWAY_API_TOKEN` | *(see below)* | Required to auto-save credentials |

**Auto-generated (DO NOT FILL):**
| Variable | Description |
|---|---|
| `API_KEY` | Auto-filled after POST /accounts |
| `AGENT_WALLET_ADDRESS` | Auto-generated Agent EOA |
| `AGENT_PRIVATE_KEY` | Auto-generated Agent private key |
| `OWNER_EOA` | Auto-generated Owner EOA |
| `OWNER_PRIVATE_KEY` | Auto-generated Owner private key |

### Step 4: Create RAILWAY_API_TOKEN
1. Go to [railway.com/account/tokens](https://railway.com/account/tokens)
2. Create new token → copy
3. Add as `RAILWAY_API_TOKEN` in Variables

> *Why?* The bot uses this token to automatically save its generated API Keys and wallets directly into your Railway environment variables. This ensures persistence across redeploys without needing external databases.

## 🏗️ Architecture

```
bot/
├── main.py           # Entry point
├── heartbeat.py      # Main loop (state machine)
├── dashboard/        # Command Center Web UI
├── setup/            # Account + wallet + whitelist + identity
├── game/             # WebSocket engine + game strategy
├── strategy/         # Combat AI + movement + guardian farming
├── web3/             # EIP-712, contracts, wallet management
├── memory/           # Cross-game learning
└── utils/            # Logger, rate limiter, Railway sync
```
