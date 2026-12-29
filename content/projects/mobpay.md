+++
title = "mobpay"
description = "upi gateway using notifications"
weight = 8
+++

mobpay is a lightweight, self-hosted alternative to traditional payment gateway aggregators, built for indie developers accepting upi payments without a bank partnership. an android companion app listens for incoming upi payment notifications, extracts the amount and note, and forwards them to the backend to confirm the transaction in real time.

merchants generate a upi qr code per payment request, and can track its status via webhooks or server-sent events all without any third-party payment processor.

### tech stack
- **mobile app:** react native, android notification listener api
- **backend:** hono, cloudflare workers, server-sent events
- **database:** cloudflare d1, drizzle orm
- **sdk:** typescript, axios

### links
- [live demo](https://upigateway.vercel.app/)
- [android release](https://github.com/xydv/upi-gateway/releases)
- [github repository](https://github.com/xydv/upi-gateway)
