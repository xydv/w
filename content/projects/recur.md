+++
title = "recur"
description = "solana based automatic subscription protocol"
weight = 5
+++

recur is an on-chain, automated subscription payment protocol built on solana. merchants define a subscription plan, a customer signs once to subscribe and fund a personal vault, and recurring charges are then executed automatically on-chain, no repeated wallet approvals, no off-chain cron jobs.

recurring charges are driven by tuktuk, an on-chain task automation network, which triggers the charge instruction on schedule. the program deducts usdc directly from the subscriber's vault, splits revenue between the merchant and a protocol fee wallet, and auto-cancels subscriptions after repeated failed charges.

devnet program id: [`ZtzP...nrop`](https://explorer.solana.com/address/ZtzPHWinzmfmxDBeoEUy2JDSt3qGp3pv1BuAFc6nrop?cluster=devnet)

### tech stack
- **smart contracts:** rust, anchor, solana
- **automation:** [tuktuk](https://www.tuktuk.fun/)
- **tokens:** spl token, usdc
- **languages:** rust, typescript

### links
- [youtube demo](https://youtu.be/oBTTh4F0LKg)
- [github repository](https://github.com/xydv/recur)

**note:** this was a capstone project for q4 accelerated builders (turbin3)
