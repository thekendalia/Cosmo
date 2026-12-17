# Cosmo

**A commerce platform that runs inside Discord.** Communities sell roles, subscriptions, downloads, license keys and physical items to their members. Buyers check out with a slash command or a storefront, pay by card or USDC, and get what they paid for automatically.

**Launched January 2026, with $140K+ processed for 400+ users.** Live at [visitcosmo.com](https://visitcosmo.com).

> The production code is private because Cosmo is a live business handling payments. This repo explains how it works. I'm happy to walk through the real code on a screen share.

<img width="1600" height="891" alt="Cosmo home page" src="https://github.com/user-attachments/assets/0aed50af-a7d7-44fd-a78c-0cb49606e330" />

## Why I built it

I spent years selling services inside Discord by hand: taking orders in ticket channels, chasing payments in DMs and giving out roles myself. When I graduated, the job market was rough. Instead of waiting, I built the tool I always wished I had.

## What it does

- **Sell anything a community wants:** VIP roles, monthly memberships, coaching, digital downloads, license keys and merch.
- **Checkout in Discord:** buyers run `/buy` or click a shop panel, pay on a secure checkout page, and come right back.
- **Automatic delivery:** roles are given the moment a payment clears and removed when a subscription ends. Keys and download links are sent by DM.
- **Two payment methods:** cards through Stripe Connect, and USDC on Base with escrow that holds funds until delivery.
- **AI tools:** an assistant that answers buyer questions and support tickets from live store data, and a builder that turns one sentence into a full Discord server.
- **Seller API:** Business plan sellers can sell on their own websites with API keys and signed webhooks.

<img width="1280" height="1130" alt="Selling in Discord" src="https://github.com/user-attachments/assets/c8047ca4-6427-4e03-b6e6-0f8134ab706a" />

## Tech stack

| Area | Tools |
| --- | --- |
| Frontend | React, TypeScript, Vite, Tailwind |
| Backend | Supabase Edge Functions (Deno, TypeScript), about 150 functions |
| Database | PostgreSQL with row level security, triggers and SQL functions |
| Payments | Stripe Connect (Express accounts, destination charges), USDC on Base |
| Blockchain | Solidity escrow contract, viem, EIP 712 signatures |
| Discord | HTTP interactions bot, OAuth2, REST API |
| AI | Tool calling models through an AI gateway |
| Hosting | Vercel, with custom domains for seller storefronts |

## Architecture

```mermaid
flowchart LR
    Buyer[Buyer in Discord or on a storefront] --> Web[React app on Vercel]
    Buyer --> Bot[Discord interactions endpoint]
    Web --> Fn[Supabase Edge Functions]
    Bot --> Fn
    Fn --> DB[(PostgreSQL)]
    Fn --> Stripe[Stripe Connect]
    Stripe -- webhooks --> Fn
    Fn --> Chain[USDC escrow on Base]
    Fn --> Discord[Discord API]
    Fn --> AI[AI models]
```

**How a card purchase flows**

1. A buyer runs `/buy` or clicks Buy on a storefront.
2. An Edge Function checks the store, product, stock and policy rules, then creates a Stripe Checkout Session.
3. The buyer pays. Stripe splits the payment between the seller and Cosmo's platform fee.
4. Stripe sends a signed webhook. Cosmo verifies the signature and marks the order paid.
5. Delivery runs automatically through the Discord API.

**The Discord bot has no server.** Discord sends every slash command and button click to an HTTPS endpoint. Each request is checked against Discord's Ed25519 signature before anything runs, so the bot scales with no always on process.

<img width="1600" height="1000" alt="Store Builder" src="https://github.com/user-attachments/assets/eda733f9-7aea-401e-b69e-0ea42088f793" />

## Interesting problems I solved

### Webhooks that are safe to receive twice
Stripe can send the same event more than once, and two paths can race to fulfill one payment. Every handler checks the order's current state before acting, uses database uniqueness for renewals, and sends idempotency keys on refunds, so a repeated event never delivers or refunds twice.

### Sellers editing columns they shouldn't
Row level security controls which **rows** a seller can touch, not which **columns**. A seller who could edit their store's name could also have edited its payment account field. I added one database trigger on each seller editable table that keeps the old value of any Cosmo only column, plus a test that fails if a new column isn't classified as seller editable or protected.

### Handing out license keys without duplicates
When ten buyers race for five keys, each key must go to exactly one buyer. A SQL function locks the order, claims an unused key with `FOR UPDATE SKIP LOCKED`, and returns the same key on any retry. If none are left, the order is refunded automatically.

### USDC escrow without making buyers pay gas
The backend signs each quote (order, buyer, seller, amount, fee, expiry) with EIP 712, so the contract rejects any changed price. Buyers confirm delivery by signing a free message, and a relayer wallet submits it and pays the gas. Status comes from each transaction's own receipt, and every status change is a compare and set, so two processes can never release the same order. Payout wallets are screened against the OFAC sanctions list.

### Buyers who pay before joining the server
A role can't be given to someone who isn't in the server, and a serverless bot never hears "member joined". After payment, the buyer can join and get the role in one Discord approval, or redeem a one time code later. Codes are hashed like passwords, guessing is rate limited, and refunds void unused codes. Nobody is added to a server before paying, because some sellers sell access to private servers.

### An AI assistant that can't invent prices
The assistant never sees the database directly. It calls store scoped tools for products, stock and order lookups, and refunds and disputes always go to human staff, enforced in code rather than in the prompt. Usage is capped per plan and failed replies don't count against the seller.

## Seller API

<img width="1280" height="945" alt="Buy button on any website" src="https://github.com/user-attachments/assets/10347bee-2d96-4f28-911f-4334c4fdebda" />

- **Keys:** publishable keys for websites (read only, limited to the seller's allowed domains) and secret keys for servers (refused from browsers). Keys are stored hashed and scoped to one store.
- **One payment path:** API checkouts reuse the same checkout functions as the rest of the platform, so there is only one payment flow to secure.
- **Signed webhooks:** each delivery carries an HMAC SHA256 signature with a timestamp, retries on a backoff schedule for up to 24 hours, and endpoints that keep failing are switched off.

<img width="1600" height="1000" alt="Developer dashboard" src="https://github.com/user-attachments/assets/c876fc20-5ffe-471a-9e7a-ea71ac11addc" />

## Trust and safety

- An acceptable use policy that bans game cheats, spoofers and account selling, enforced even for paying sellers.
- Admin moderation that makes stores private with a reason, with every change logged by a database trigger.
- Reviews require a verified purchase, one per order, and sellers can't hide them.

## How I built it

I built Cosmo with AI assisted development using Claude. I decided what to build, wrote the specs, made the product and security decisions, and tested everything before release. Some problems I caught in testing and planning: sellers being able to edit payment fields, a permission check that let every seller through, and a plan that would have added buyers to private servers before they paid.

## About me

I'm Kendall Tart, a CS graduate from UNC Charlotte (Summa Cum Laude). I'm looking for backend, support engineering and trust and safety roles.

[LinkedIn](https://www.linkedin.com/in/kendall-tart-9a0387259) · [visitcosmo.com](https://visitcosmo.com)
