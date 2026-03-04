<div align="center">

# ⚡ SOLANA MEV ARB BOT ⚡

### Industrial-Grade Maximum Extractable Value Arbitrage System

[![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Solana](https://img.shields.io/badge/Solana-9945FF?style=for-the-badge&logo=solana&logoColor=white)](https://solana.com/)
[![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![Jito](https://img.shields.io/badge/Jito-FF6B35?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2Zy8%2B&logoColor=white)](https://jito.network/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

```
██████╗ ██████╗  ██████╗      █████╗ ██████╗ ██████╗
██╔══██╗██╔══██╗██╔════╝     ██╔══██╗██╔══██╗██╔══██╗
██████╔╝██████╔╝██║  ███╗    ███████║██████╔╝██████╔╝
██╔══██╗██╔══██╗██║   ██║    ██╔══██║██╔══██╗██╔══██╗
██║  ██║██████╔╝╚██████╔╝    ██║  ██║██║  ██║██████╔╝
╚═╝  ╚═╝╚═════╝  ╚═════╝     ╚═╝  ╚═╝╚═╝  ╚═╝╚═════╝
```

**Panic-Free · Zero-Copy · Jito-Native · Real-Time Dashboard**

[🚀 Quick Start](#-quick-setup) · [🏗 Architecture](#-architecture) · [🛡 Security](#️-security-warning) · [📊 Dashboard](#3-real-time-dashboard-web-dashboard)

</div>

---

## 🧠 What Is This?

A **production-hardened** Solana MEV arbitrage engine built from the ground up with zero compromises on performance or security.

No Anchor. No Borsh. No `panic!`. Just raw, optimized Rust talking directly to the Solana runtime — with a sleek real-time control dashboard on top.

```
┌─────────────────────────────────────────────────────────┐
│                    SYSTEM OVERVIEW                       │
│                                                         │
│  [Raydium/Orca Pools]  ──►  [Off-Chain Searcher]        │
│         WS Feed              │  simulateTransaction      │
│                              │  preBalance/postBalance   │
│                              ▼                           │
│                      [Jito Bundle Engine]                │
│                              │  dynamic tip account      │
│                              ▼                           │
│                    [On-Chain Executor]                   │
│                       Native Rust                        │
│                       bytemuck + ArbError                │
│                              │                           │
│                              ▼                           │
│                    [Next.js Dashboard]                   │
│                    WebSocket · Live PnL                  │
└─────────────────────────────────────────────────────────┘
```

---

## 🌟 Key Features

### 1. 🔩 On-Chain Executor — `crates/executor`

| Feature | Detail |
|--------|--------|
| 🚀 **Zero-Copy Deserialization** | Raw `bytemuck` byte-slicing. No Borsh overhead, maximum CU efficiency |
| 🛡️ **Panic-Free Execution** | Custom `ArbError` enum throughout. Zero `panic!`, `unwrap()`, or `expect()` |
| 🔍 **Discriminator Validation** | Validates Raydium AMM account discriminators on-the-fly against fake/injected pools |
| 🔒 **Hop Limit Guard** | Hard stops at 4 AMM hops — returns `TooManyHops` instantly beyond limit |

```rust
// Example: Clean error handling, zero panics
match validate_pool_discriminator(&account) {
    Ok(_)  => execute_swap(accounts, amount_in),
    Err(e) => Err(ProgramError::Custom(ArbError::FakePool as u32)),
}
```

---

### 2. 🤖 Off-Chain Searcher — `crates/searcher`

| Feature | Detail |
|--------|--------|
| ⚡ **Jito MEV Integration** | `getTipAccounts` dynamic tip selection with `rand::thread_rng()` |
| 💰 **Live Profit Math** | `preBalances`/`postBalances` delta via `simulateTransaction` — no hardcoded fees |
| 📡 **Axum WebSocket Server** | Isolated `tokio::spawn` task — zero latency penalty to main bot loop |
| 🔄 **Bundle-or-Skip Logic** | Sends only when `Net_Profit = Balance_Delta - (Priority_Fee + Jito_Tip) > 0` |

```
Net_Profit = Balance_Delta_Out − (Priority_Fee + Jito_Tip)
                    ↑
         Simulated, not hardcoded
```

---

### 3. 📊 Real-Time Dashboard — `web-dashboard`

> Control your bot from your phone. Anywhere. Anytime.

- 🌑 **Dark Mode Next.js** — Shadcn/UI components, built for speed
- 🎮 **Remote Control** — Live Start/Stop, mutate Jito Tips & Priority Fees mid-run
- 📈 **Live Charts** — 24h cumulative SOL profit via Recharts wave graph
- 🖥️ **Live Terminal** — Rust stdout streams directly into the UI

---

### 4. 🏗 Operational Resilience — 7/24 Hands-Free

```
Bot Process
    │
    ├── writes → heartbeat.txt (every 5s)
    │
watchdog.sh (cron every 15s)
    │
    └── no heartbeat? → systemctl restart solana-arb
```

- 💾 **JSON Persistence** — Dashboard param changes survive reboots via `config_override.json`
- 🔁 **Watchdog Heartbeat** — `watchdog.sh` + `systemd` auto-recovers silent crashes
- ☁️ **VPS-Ready** — Drop into `/opt/solana-bot/`, enable systemd, done

---

## 🛠 Prerequisites

```bash
# 1. Rust toolchain
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# 2. Solana CLI (Agave)
sh -c "$(curl -sSfL https://release.solana.com/stable/install)"

# 3. Node.js 18+
node --version  # must be >= 18

# ⚠️  Linux/WSL strongly recommended (secp256k1 / OpenSSL C-bindings)
```

---

## 🚀 Quick Setup

### Step 1 — Environment Variables

```bash
cp .env.example .env
```

```env
# Wallet — Base64 encoded keypair (never commit this)
KEYPAIR_JSON="[YOUR_BASE64_PRIVATE_KEY]"

# RPC & WebSocket
RPC_URL="http://127.0.0.1:8899"
WS_URL="ws://127.0.0.1:8900"

# Jito Block Engine
JITO_BLOCK_ENGINE_URL="https://mainnet.block-engine.jito.wtf/api/v1/bundles"

# Dashboard API
API_PORT="3001"
ADMIN_PASSWORD="use-a-strong-password-here"
```

> 🔐 **Set your keypair safely — no shell history leaks:**
> ```bash
> read -s KEYPAIR_B64
> echo "KEYPAIR_JSON=$KEYPAIR_B64" >> .env
> ```

---

### Step 2 — Build the Executor (Smart Contract)

```bash
cargo build-sbf --manifest-path crates/executor/Cargo.toml
# → Outputs: solana-arb-executor.so
```

### Step 3 — Launch the Searcher (Backend)

```bash
cargo run --release --bin solana-arb-searcher
```

### Step 4 — Launch the Dashboard (Frontend)

```bash
cd web-dashboard
npm install
npm run dev
# → http://localhost:3000
```

---

## ⚙️ Production Deployment (Systemd + Watchdog)

```bash
# 1. Place files
cp -r . /opt/solana-bot/

# 2. Enable systemd service
sudo cp scripts/solana-arb.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable solana-arb
sudo systemctl start solana-arb

# 3. Enable watchdog via cron
crontab -e
# Add:
# * * * * * /opt/solana-bot/scripts/watchdog.sh
# * * * * * sleep 30; /opt/solana-bot/scripts/watchdog.sh
```

---

## 🏗 Architecture

```
solana-mev-bot/
├── crates/
│   ├── executor/                 
│   │   ├── src/
│   │   │   ├── error.rs           
│   │   │   ├── instruction.rs     
│   │   │   ├── lib.rs             
│   │   │   ├── processor.rs       
│   │   │   └── state.rs           
│   │   └── Cargo.toml
│   └── searcher/                  
│       ├── src/
│       │   ├── api.rs             
│       │   ├── config.rs          
│       │   ├── jito.rs            
│       │   ├── main.rs            
│       │   ├── pool_monitor.rs    
│       │   ├── simulator.rs       
│       │   └── transaction.rs     
│       └── Cargo.toml
├── web-dashboard/                 
│   ├── src/
│   │   ├── app/                   
│   │   ├── components/            
│   │   ├── hooks/
│   │   │   └── useWebSocket.ts    
│   │   └── lib/                   
│   ├── public/
│   ├── next.config.ts
│   └── package.json
├── scripts/
│   ├── solana-arb.service         
│   └── watchdog.sh               
├── .gitignore
├── .env.example
└── README.md
```

---

## ⚠️ Security Warning

> **This bot handles real money. Treat it accordingly.**

- 🚫 **Never** commit `.env` or private keys to version control
- 🔑 Use a **strong, unique** `ADMIN_PASSWORD` if exposing the dashboard to public IP
- 🧪 Always validate against **Devnet** before mainnet deployment
- 👁️ Monitor your VPS — an exposed port `3001` with a weak password is an attack vector

---

## 🤝 Work With Me

Building something on Solana? Need a **Rust developer** who understands MEV, on-chain program architecture, Jito integration, or real-time dashboard systems?

📬 Telegram: [@e3x6v](https://t.me/e3x6v)

Open to freelance contracts, collaborations, and long-term projects.

---

<div align="center">

**Built with 🦀 Rust · ⚡ Solana · 🔥 Jito**

*If this saved you time, a ⭐ on GitHub goes a long way.*

</div>
