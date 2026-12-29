<div align="center">

# 🐱 CatCrypt

**A cat flap for your software.**

Login, license keys and HWID lock for the programs you sell — CatCrypt remembers the first PC each customer signs in on and keeps every other PC out, even with the right password.

[![Live](https://img.shields.io/badge/Live-catcrypt.cv-brightgreen)](https://catcrypt.cv)
[![Discord](https://img.shields.io/badge/Discord-Script_Kittens-5865F2)](https://discord.gg/wYZeuJQNCy)
[![License](https://img.shields.io/badge/License-Proprietary-red)](https://catcrypt.cv)

[Live Site](https://catcrypt.cv) · [Discord](https://discord.gg/wYZeuJQNCy) · [Screenshots](#screenshots) · [Pricing](#pricing) · [SDKs](#sdks)

</div>

---

![CatCrypt landing page: a night street with cats at a cat flap, and the program they want to reach inside](docs/landing-catflap.jpg)

## What is CatCrypt?

Think of it as a cat flap for your software: it knows your customers and keeps everyone else outside.

CatCrypt protects your software with account-based licensing. Your users log in, their machine gets bound by HWID, and every session, key, and file download is checked against your rules — all from one live dashboard.

Built for developers who sell software and are tired of shared logins, leaked keys, and cracked copies.

## Screenshots

All names, numbers and addresses in these pictures are made up.

**Dashboard.** Who is inside now, who was let in and who was turned away.

![Dashboard with a chart of sign-ins, people signed in now and recent activity](docs/screenshots/dashboard.jpg)

**Users.** Plans, end dates, the PC each account is locked to, and bans.

![List of users with status, end date, last sign-in and PC lock](docs/screenshots/users.jpg)

**Licenses.** Make keys, sell them, and see who redeemed which one.

![List of license keys with plan, length and who redeemed them](docs/screenshots/licenses.jpg)

**Cat Agent.** Ask about your app, or tell it what to do. It asks before it deletes something.

![Cat Agent open next to the dashboard with suggested questions](docs/screenshots/cat-agent.jpg)

| Documentation | Sign in |
| --- | --- |
| ![Documentation page about login and license keys for Python](docs/screenshots/docs.jpg) | ![Sign-in page: a door with a cat in its window](docs/screenshots/sign-in.jpg) |

**On a phone**

<p>
  <img src="docs/screenshots/phone-landing.jpg" width="250" alt="Landing page on a phone">
  <img src="docs/screenshots/phone-dashboard.jpg" width="250" alt="Dashboard on a phone">
  <img src="docs/screenshots/phone-users.jpg" width="250" alt="Users page on a phone">
</p>

## How it works

| Step | What happens |
| --- | --- |
| **1. Create your app** | Add your product in the dashboard and get your App ID. |
| **2. Integrate the SDK** | Drop the SDK into your app — login, register, validate, done. |
| **3. Sell keys, stay in control** | Generate license keys, watch live sessions, ban abusers, push updates — all live. |

## Features

- 🔐 **HWID machine binding** — each account locks to a trusted machine. Shared accounts stop working.
- 🎫 **License keys** — generate, track, redeem, and delete keys (free / starter / pro / lifetime).
- 👥 **Users** — plans, expiry, HWID reset, ban/unban, API keys, and per-user session limits.
- 🟢 **Live sessions** — real-time view of active logins with instant revocation.
- 📁 **Runtime Vault** — serve protected files to authenticated, entitled users only.
- ⚙️ **Variables** — push runtime configuration to your apps from the dashboard, no rebuild needed.
- 🚫 **Blacklist** — block HWIDs, IPs, or usernames, per app or platform-wide.
- 👨‍👩‍👧 **Teams** — invite admins and viewers by email with distinct permissions.
- 📜 **Event logs** — full audit trail of logins, bans, redemptions, and changes.
- 🤖 **Cat Agent** — an AI assistant in the dashboard that answers questions from your live data and runs operator actions for you (users, keys, sessions, variables, blacklist, events).
- 📡 **Real-time dashboard** — stats, sessions, and logs update live without refreshing.
- 📱 **Mobile-ready** — the landing page and dashboard work beautifully on phones too.
- 🐈 **Try it before you sign up** — the landing page has a playable demo, a license key maker, and SDK examples.

## Pricing

| Plan | Price | What's included |
| --- | --- | --- |
| **Free** | **$0** | 3 apps with 10 users each, core licensing, community support |
| **Starter** | **$1** a month | 10 apps with 50 users each, variables, block list and private downloads |
| **Pro** | **$2** a month | 50 apps, unlimited users, all features, Discord alerts and dedicated support |

## SDKs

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
                              ├── Live dashboard (real-time SSE)
                              ├── Cat Agent (AI operator)
                              └── Runtime Vault (protected files)
```

## FAQ

**Can I try it for free?**
Yes — the Free plan is $0 and includes core licensing for 3 apps with 10 users each.

**Do my users need anything installed?**
No. They log in through your app with the SDK — no extra software.

**What if someone shares their account?**
HWID binding ties each account to one machine. A shared login on a new machine gets blocked, and you can see it in the event log.

**Can I sell CatCrypt licenses to my own customers?**
Yes — that's what the Starter and Pro plans are for. Generate keys, hand them out, and manage everything from the dashboard.

## Get started

1. Go to [catcrypt.cv](https://catcrypt.cv)
2. Create an account and your first app
3. Grab the SDK for your language and integrate it

Questions? Join the [Discord](https://discord.gg/wYZeuJQNCy) and open a ticket.

---

<div align="center">

**CatCrypt** — by [Script Kittens](https://discord.gg/wYZeuJQNCy)

*Let the right ones in.*

</div>
