```markdown
# Vai e Volta — Demo Web Site (React + Vite + Express Multibanco demo)

This repository contains a working demo website for "Vai e Volta" with:
- React + Vite frontend (Tailwind CSS, framer-motion, lucide-react)
- Express server that creates orders and returns Multibanco entity/reference (demo provider or real provider when configured)
- Webhook endpoint to receive payment notifications and mark orders as paid (for demonstration)

Structure:
- server/      -> Express server (API)
- client/      -> Vite React app (frontend)

Requirements:
- Node.js 18+ and npm

Getting started (development):

1. Start the server
   ```bash
   cd server
   npm install
   cp .env.example .env             # edit values if needed (MB_ENTITY or provider)
   npm start
   ```
   Server will run on http://localhost:3000 by default.

2. Start the frontend
   ```bash
   cd client
   npm install
   npm run dev
   ```
   Frontend will run on http://localhost:5173 and proxy /api requests to the server.

3. Use the app
   - Open http://localhost:5173
   - Add items to cart, checkout, submit order
   - The frontend will call POST /api/orders on the server and display the returned MB entity/reference
   - To simulate payment, POST to `/api/webhook/payment` (see demo examples below)

Demo webhook example (simulate provider calling your webhook):
```bash
curl -X POST http://localhost:3000/api/webhook/payment \
  -H "Content-Type: application/json" \
  -d '{"orderId":"VV-...","status":"PAID","paidAt":"2025-01-01T12:00:00Z"}'
```

Notes & next steps:
- The server currently stores orders in memory (Map). Replace with a DB (Postgres, SQLite, etc.) in production.
- To use a real Multibanco provider (IfthenPay, PayShop, Redunicre, bank gateway), set PROVIDER_API_URL and PROVIDER_API_KEY in server/.env and update provider-specific fields in the generateMBReference function.
- Secure the webhook endpoint with HMAC verification or provider-specific authentication and consider IP allow-listing and retries.
- Optionally add order status propagation (SSE/WebSockets) so the frontend is notified when payment is confirmed.

If you want, I can:
- integrate a specific provider (IfthenPay or another) using their API docs,
- add a persistent DB (SQLite for quick demo),
- prepare a production-ready Docker Compose setup.
```