<div align="center">

# 🐱 CatCrypt

**A cat flap for your software.**

Login, license keys and HWID lock for the programs you sell — CatCrypt remembers the first PC each customer signs in on and keeps every other PC out, even with the right password.

[![Live](https://img.shields.io/badge/Live-catcrypt.cv-FFC53D)](https://catcrypt.cv)
[![Discord](https://img.shields.io/badge/Discord-Script_Kittens-5865F2)](https://discord.gg/wYZeuJQNCy)
[![License](https://img.shields.io/badge/License-Proprietary-red)](https://catcrypt.cv)

[catcrypt.cv](https://catcrypt.cv) · [Discord](https://discord.gg/wYZeuJQNCy) · [Pricing](#cheaper-than-cat-food) · [SDKs](#one-file-one-login-call)

</div>

---

![CatCrypt landing page](docs/landing.jpg)

## Let the right ones in

CatCrypt adds a login to the programs you sell. Your customer signs in, their PC gets remembered, and every login after that is checked against your rules — is the program online, is the version allowed, is the user banned, is the subscription active, is this the right PC? All from one live dashboard.

Built for developers who sell software and are tired of shared logins, leaked keys, and cracked copies.

## How it works

| Step | What happens |
| --- | --- |
| **1. Create your app** | Add your product in the dashboard and get your App ID. |
| **2. Integrate the SDK** | One file, one login call — login, register, validate, done. |
| **3. Sell keys, stay in control** | Generate license keys, watch live sessions, ban abusers, push updates — all live. |

## Also in the box

- 🔐 **HWID lock** — each account locks to the first PC it signs in on. Shared accounts stop working.
- 🎫 **Keys that work once** — generate, track, redeem, and delete license keys (free / starter / pro / lifetime).
- 👥 **Users** — plans, expiry, HWID reset, ban/unban, API keys, and per-user session limits.
- 🟢 **Live sessions** — real-time view of active logins with instant revocation.
- 📜 **The door keeps a log** — full audit trail of logins, HWID denials, bans, redemptions, and changes.
- 📁 **Private downloads** — serve protected files to authenticated, entitled users only (Runtime Vault).
- ⚙️ **Variables** — push runtime configuration to your apps from the dashboard, no rebuild needed.
- 🚫 **Block list** — block HWIDs, IPs, or usernames, per app or platform-wide.
- 👨‍👩‍👧 **Team access** — invite admins and viewers by email with distinct permissions.
- 💸 **Resellers** — let resellers generate keys for your apps without giving them your dashboard.
- 🤖 **Cat Agent** — an AI assistant in the dashboard that answers questions from your live data and runs operator actions for you (users, keys, sessions, variables, block list, events).
- 📡 **Real-time dashboard** — stats, sessions, and logs update live without refreshing.

## Cheaper than cat food

| Plan | Price | What's included |
| --- | --- | --- |
| **Free** | **$0 forever** | Core licensing, 1 app, community support |
| **Starter** | **$1/mo** | More apps, private download hosting |
| **Pro** | **$2/mo** | Everything — all features included |

Not sure which fits? The [plan finder on catcrypt.cv](https://catcrypt.cv) picks the smallest plan that fits — the cat sits on it.

## One file, one login call

Integrate CatCrypt into your app in minutes. All SDKs have full feature parity — login, register, redeem, validate, variables, file download, HWID lock, and `is_paid` check.

| Language | Repository |
| --- | --- |
| Python | [CatCrypt-Python-Example](https://github.com/ScriptKittenss/CatCrypt-Python-Example) |
| C# | [CatCrypt-CSharp-Example](https://github.com/ScriptKittenss/CatCrypt-CSharp-Example) |
| C++ | [CatCrypt-CPP-Example](https://github.com/ScriptKittenss/CatCrypt-CPP-Example) |

> **Security note:** never put your app secret in client code. The secret is server-side only.

## Architecture

```
Your app (SDK) ──HTTPS──► CatCrypt ──► MongoDB
                              │
                              ├── Live dashboard (real-time)
                              ├── Cat Agent (AI operator)
                              └── Private downloads (Runtime Vault)
```

## Questions at the door

**Can I try it for free?**
Yes — the Free plan is $0 forever and includes core licensing for 1 app.

**Do my users need anything installed?**
No. They log in through your app with the SDK — no extra software.

**What if someone shares their account?**
The HWID lock ties each account to one PC. A shared login on a new machine gets blocked, and you can see it in the event log.

**Can I sell CatCrypt licenses to my own customers?**
Yes — that's what the Starter and Pro plans are for. Generate keys, hand them out, and manage everything from the dashboard.

## Get started

1. Go to [catcrypt.cv](https://catcrypt.cv)
2. Create your first app
3. Grab the SDK for your language and integrate it

Questions? Join the [Discord](https://discord.gg/wYZeuJQNCy) and open a ticket.

---

<div align="center">

**CatCrypt** — by [Script Kittens](https://discord.gg/wYZeuJQNCy)

*Let the right ones in.*

</div>
