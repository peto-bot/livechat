# livechat

Live anonymous chat: username or guest entry, online users, named group chats, saved contacts.
Messages are relayed over WebSockets by one Cloudflare Durable Object and never stored.

## Deploy (free Cloudflare account)
1. Install Node.js (https://nodejs.org).
2. In this folder run:  npx wrangler login
3. Then run:           npx wrangler deploy
4. Open the URL it prints (https://livechat.<your-subdomain>.workers.dev).

Optional: attach your own domain in the Cloudflare dashboard (Workers → livechat → Settings → Domains).

## Notes
- One Durable Object handles everyone, which suits hundreds of concurrent users. Beyond that, shard by room.
- Add moderation (report/block, word filters) before promoting it widely.
