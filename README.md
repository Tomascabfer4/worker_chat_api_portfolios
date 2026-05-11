# worker_chat_api_portfolios

Worker compartido para los chats IA de los portfolios de Tomas / K1D T0M1.

## Variables

Local:

```env
GEMINI_API_KEY=tu_api_key
```

Produccion:

```bash
npx wrangler secret put GEMINI_API_KEY
```

## Scripts

```bash
npm run dev
npm run deploy
npm run check
```

## Endpoint

```txt
POST /chat
GET /chat
GET /health
```

Las webs deben apuntar a:

```env
VITE_CHAT_API_URL=https://worker-portfolio-oficial.tomascabfer4.workers.dev/chat
```
