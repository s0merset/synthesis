# synthesis
# 🦾 OpenClaw Financial Agent

An autonomous AI agent built on [OpenClaw](https://github.com/openclaw) that handles **secure financial transactions** and **hackathon registration** — scoped delegations, on-chain settlement, and browser automation in one stack.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Phase 1 — Install & Set Up OpenClaw](#phase-1--install--set-up-openclaw)
- [Phase 2 — Configure Your Identity (USER.md)](#phase-2--configure-your-identity-usermd)
- [Phase 3 — Hackathon Registration Skill](#phase-3--hackathon-registration-skill)
- [Phase 4 — Finance Agent Skill](#phase-4--finance-agent-skill)
- [Project Structure](#project-structure)
- [How to Use the Agent](#how-to-use-the-agent)
- [Contributing](#contributing)

---

## Overview

This project solves three core problems with AI agents handling money:

| Problem | Solution |
|---|---|
| No transparent spend scope | ERC-4337 scoped delegations — the agent can only spend what you explicitly allow |
| Trust depends on centralized registries | ERC-7710 on-chain identity — trust is cryptographic, not institutional |
| Agent leaks your metadata | Self-hosted OpenClaw Gateway — no intermediary sees your transaction data |

**Two skills power the agent:**

- **`hackathon-registration`** — autonomously fills and submits hackathon registration forms for you and your teammate
- **`finance-agent`** — executes on-chain payments with scoped delegations, on-chain receipts, and explicit user confirmation at every step

---

## Prerequisites

Before you start, make sure you have:

- **Node.js v22+** — [download here](https://nodejs.org)
- **Git**
- A terminal (macOS/Linux recommended; WSL2 on Windows)
- A browser (for the OpenClaw Control UI)

Check your Node version:

```bash
node --version
# Should output v22.x.x or higher
```

If you're on an older version, use `nvm`:

```bash
nvm install 22
nvm use 22
```

---

## Phase 1 — Install & Set Up OpenClaw

### 1.1 Install OpenClaw globally

```bash
npm install -g openclaw@latest
```

### 1.2 Run the onboarding wizard

```bash
openclaw onboard --install-daemon
```

This will:
- Configure your Gateway (the self-hosted backend your agent runs through)
- Set up auth
- Start a local Control UI at `http://127.0.0.1:18789/`

Open the URL in your browser to confirm the Gateway is running.

### 1.3 Bootstrap your agent

> ⚠️ Do this **before** sending any real tasks to the agent. If your first message is a task, bootstrap is skipped entirely.

Send this as your very first message to the agent:

```
Hey, let's get you set up. Read BOOTSTRAP.md and walk me through it.
```

This walks through naming your agent, setting its personality, and wiring up your `USER.md`.

---

## Phase 2 — Configure Your Identity (USER.md)

Your `USER.md` is the agent's single source of truth about you and your team. Both skills pull from this file automatically — you only fill it in once.

Open the file:

```bash
nano ~/.openclaw/workspace/USER.md
```

Fill it in with your details:

```markdown
# USER.md

name: Your Name
email: [email protected]
github: yourhandle
wallet: 0xYourWalletAddress

teammate:
  name: Teammate Name
  email: [email protected]
  github: teammatehandle

team_name: "Secure Claw"
skills: [Solidity, TypeScript, ERC-4337, ZK proofs]
bio: "Building secure autonomous financial agents"
```

Save and close. The agent will read this every time it acts on your behalf.

---

## Phase 3 — Hackathon Registration Skill

This skill lets the agent autonomously navigate to a hackathon registration page, fill in your details and your teammate's, and submit — pausing for your confirmation before it does.

### 3.1 Install the browser automation dependency

```bash
clawhub sync agent-browser
```

### 3.2 Create the skill folder

```bash
mkdir -p ~/.openclaw/workspace/skills/hackathon-registration
```

### 3.3 Create the skill file

```bash
nano ~/.openclaw/workspace/skills/hackathon-registration/SKILL.md
```

Paste in the following:

```yaml
---
name: hackathon-registration
description: >
  Registers the user and their teammate for a hackathon autonomously.
  Use this skill when the user says "register us for [hackathon]",
  "sign us up for [event]", or "submit our team to [hackathon]".
metadata:
  openclaw:
    requires:
      bins: [agent-browser]
      config: [user.name, user.email]
---

# Hackathon Registration Skill

## What This Skill Does
Autonomously fills and submits hackathon registration forms on behalf
of the user and their teammate using data from USER.md.

## Steps

1. Read USER.md to load name, email, teammate info, team name, and skills.
2. Use `agent-browser open <url>` to navigate to the registration page.
3. Use `agent-browser snapshot -i` to identify all form fields by ref.
4. Fill each field using `agent-browser fill @ref "value"` — never guess
   field refs, always snapshot first.
5. For team/teammate fields: click "Add Teammate" or equivalent, then fill
   teammate details from USER.md.
6. Before submitting, snapshot again and read back all filled values to
   the user for confirmation.
7. Only submit after explicit user approval.
8. After submission, snapshot the confirmation page and save it to
   memory/registrations/YYYY-MM-DD-<hackathon-name>.png as proof.

## Error Handling
- If a required field is missing from USER.md, pause and ask the user.
- If a CAPTCHA is detected, pause and ask the user to complete it.
- If submission fails, capture the error snapshot and report it.

## Example Invocations
- "Register us for ETHGlobal at https://ethglobal.com/events/..."
- "Sign our team up for the Devfolio hackathon"
- "Submit our registration to [url]"
```

### 3.4 Reload skills and test

```bash
openclaw agent --message "refresh skills"
```

Then test with a real registration URL:

```bash
openclaw agent --message "Register us for this hackathon: https://ethglobal.com/events/tbd"
```

The agent will snapshot the page, fill your details from `USER.md`, and pause for your confirmation before submitting.

---

## Phase 4 — Finance Agent Skill

Once registration is working, add the finance skill. This enables the agent to pay entry fees, interact with DeFi protocols, and settle on-chain — all with scoped ERC-4337 delegations so you stay in custody of your keys.

### 4.1 Install Foundry (for on-chain tx via `cast`)

```bash
curl -L https://foundry.paradigm.xyz | bash
foundryup
```

### 4.2 Set environment variables

```bash
export WALLET_PRIVATE_KEY=your_private_key_here
export RPC_URL=https://mainnet.infura.io/v3/your_key
```

> 🔐 Never commit these to Git. Add them to `.env` and add `.env` to your `.gitignore`.

### 4.3 Create the skill folder

```bash
mkdir -p ~/.openclaw/workspace/skills/finance-agent
```

### 4.4 Create the skill file

```bash
nano ~/.openclaw/workspace/skills/finance-agent/SKILL.md
```

Paste in the following:

```yaml
---
name: finance-agent
description: >
  Handles secure financial transactions using ERC-4337 scoped delegations.
  Use when the user asks to pay an entry fee, transfer funds, or
  interact with a DeFi protocol.
metadata:
  openclaw:
    requires:
      env: [WALLET_PRIVATE_KEY, RPC_URL]
      bins: [cast]
---

# Finance Agent Skill

## What This Skill Does
Executes on-chain transactions with scoped ERC-4337 delegations.
Never holds private keys directly — uses delegated permissions only.

## Steps

1. Parse the user's intent into a structured transaction object:
   { to, value, contract, method, args }
2. Validate against the active delegation scope before executing.
3. Display the full transaction details and require explicit approval.
4. Execute via `cast send` with the scoped wallet.
5. Log the tx hash and block confirmation to memory/transactions/.

## Safety Rules
- NEVER execute without explicit user confirmation.
- NEVER exceed the delegation's maxSpendPerTx limit.
- ALWAYS verify the recipient contract is in the allowedContracts list.
- If scope is exceeded, reject and explain why.

## Example Invocations
- "Pay the $25 ETHGlobal entry fee"
- "Send 0.05 ETH to the hackathon contract at 0x..."
- "Interact with Aave to deposit my winnings"
```

### 4.5 Configure your delegation scope

Create `~/.openclaw/workspace/delegation.json`:

```json
{
  "agents": {
    "list": [{
      "id": "finance-agent",
      "delegation": {
        "maxSpendPerTx": "0.1 ETH",
        "allowedContracts": ["0xUniswapRouter", "0xAavePool"],
        "requireConfirmation": true
      }
    }]
  }
}
```

Adjust `maxSpendPerTx` and `allowedContracts` to match your risk tolerance.

### 4.6 Reload and test

```bash
openclaw agent --message "refresh skills"
openclaw agent --message "Pay the ETHGlobal entry fee at 0xContractAddress"
```

---

## Project Structure

```
~/.openclaw/workspace/
├── USER.md                              ← Your identity + teammate info
├── MEMORY.md                            ← Agent's long-term learned context
├── SOUL.md                              ← Agent personality config
├── delegation.json                      ← ERC-4337 spend scopes
└── skills/
    ├── hackathon-registration/
    │   └── SKILL.md                     ← Phase 3
    └── finance-agent/
        └── SKILL.md                     ← Phase 4
```

---

## How to Use the Agent

Once both skills are installed, talk to the agent naturally:

```bash
# Register for a hackathon
openclaw agent --message "Register us for ETHGlobal: https://ethglobal.com/events/tbd"

# Pay an entry fee
openclaw agent --message "Pay the $25 entry fee for ETHGlobal"

# Do both in sequence
openclaw agent --message "Register us for ETHGlobal and pay the entry fee"
```

The agent will:
1. Pull your details from `USER.md`
2. Fill the registration form with browser automation
3. Pause and show you everything before submitting
4. Pay the fee via scoped delegation after your confirmation
5. Log a confirmation snapshot and tx hash to memory

---

## Contributing

1. Fork this repo
2. Clone it: `git clone https://github.com/yourhandle/openclaw-financial-agent`
3. Follow Phases 1–4 above to get your local environment running
4. Create a branch for your changes: `git checkout -b feature/your-feature`
5. Push and open a PR

**To add a new skill**, create a folder under `skills/` with a `SKILL.md` following the same YAML frontmatter + Markdown instructions pattern.

---

> Built for the ETHGlobal Hackathon · MIT License
