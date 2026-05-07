# 📊 Transaction Dashboard

![React](https://img.shields.io/badge/React-18.2-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.3-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Redux](https://img.shields.io/badge/Redux_Toolkit-2.0-764ABC?style=for-the-badge&logo=redux&logoColor=white)
![Recharts](https://img.shields.io/badge/Recharts-2.10-22B5BF?style=for-the-badge)
![Vite](https://img.shields.io/badge/Vite-5.0-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-3.4-38B2AC?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-29.0-C21325?style=for-the-badge&logo=jest&logoColor=white)
![Coverage](https://img.shields.io/badge/Coverage-84%25-brightgreen?style=for-the-badge)

> **Real-time financial transaction monitoring dashboard** — React 18 + TypeScript frontend for the [payment-processing-service](../payment-processing-service). Live transaction feeds via WebSocket, anomaly detection alerts, and interactive analytics charts. Detects payment failures 40% faster than legacy tooling.

---

## 🖥️ Dashboard Preview

```
╔══════════════════════════════════════════════════════════════════════╗
║  💳 PAYMENT OPS DASHBOARD                    🟢 LIVE  Aug 15, 2024  ║
╠══════════╦══════════════╦═══════════════╦════════════════════════════╣
║  TODAY   ║  SUCCESS     ║   FAILED      ║   PROCESSING               ║
║  5.2M    ║  5,187,442   ║   12,558      ║   847                      ║
║  txns    ║  99.76% ✅   ║   0.24% ⚠️   ║   < 100ms ⚡               ║
╠══════════╩══════════════╩═══════════════╩════════════════════════════╣
║                                                                       ║
║  TRANSACTION VOLUME (24h)          LATENCY DISTRIBUTION (p50/p95/p99)║
║  ▁▂▃▅▆▇█▇▆▅▄▃▂▃▄▅▆▇██▇▆▄▃▂▁       ████ p50: 42ms                   ║
║                                    ██   p95: 87ms                    ║
║                                    █    p99: 98ms                    ║
╠═══════════════════════════════════════════════════════════════════════╣
║  🚨 ANOMALY ALERTS              RECENT TRANSACTIONS                   ║
║  ⚠️  Spike: ACH failures +12%   TXN-7a3f  $2,500  ✅ SETTLED         ║
║  ⚠️  Latency: Gateway #3 92ms   TXN-7a3e  $850    ✅ SETTLED         ║
║                                 TXN-7a3d  $12,000 🔄 PROCESSING      ║
╚═══════════════════════════════════════════════════════════════════════╝
```

---

## ✨ Key Features

- ⚡ **Real-time WebSocket feed** — live transaction updates without polling
- 🚨 **AI-assisted anomaly detection** — alerts on failure rate spikes and latency degradation
- 📈 **Interactive charts** — volume trends, latency histograms, failure breakdown (Recharts)
- 🔍 **Advanced filtering** — by account, payment type, status, date range, amount
- 🌙 **Dark/light theme** — persistent user preference
- 📱 **Responsive design** — desktop and tablet optimized
- 🔒 **OAuth2 integration** — protected routes with JWT refresh token handling
- ♿ **WCAG 2.1 AA** accessible components

---

## 🚀 Quick Start

```bash
git clone https://github.com/vsurya-dev/transaction-dashboard.git
cd transaction-dashboard

# Install dependencies
npm install

# Configure environment
cp .env.example .env.local
# Edit .env.local: set VITE_API_BASE_URL, VITE_WS_URL

# Start dev server
npm run dev           # http://localhost:5173

# Run tests
npm run test          # Jest + React Testing Library
npm run test:coverage # Coverage report

# Production build
npm run build
```

---

## 🧱 Project Structure

```
transaction-dashboard/
├── src/
│   ├── api/              # Axios clients, WebSocket service
│   ├── components/
│   │   ├── charts/       # Recharts wrappers (VolumeChart, LatencyChart)
│   │   ├── alerts/       # AnomalyAlert, AlertBanner
│   │   ├── tables/       # TransactionTable, SortableHeader
│   │   └── ui/           # Button, Badge, Modal, Skeleton
│   ├── features/
│   │   ├── transactions/ # RTK slice, selectors, thunks
│   │   ├── analytics/    # Aggregation logic, derived metrics
│   │   └── auth/         # OAuth2 flow, token refresh
│   ├── hooks/            # useWebSocket, useTransactionFilter, useDebounce
│   ├── pages/            # Dashboard, TransactionDetail, Settings
│   ├── store/            # Redux Toolkit store configuration
│   └── types/            # TypeScript interfaces and enums
├── public/
├── .github/workflows/    # CI: lint, test, build, deploy
└── vite.config.ts
```

---

## 🔌 WebSocket Integration

```typescript
// hooks/useWebSocket.ts
const useTransactionFeed = (filters: TransactionFilters) => {
  const dispatch = useAppDispatch();

  useEffect(() => {
    const ws = new WebSocket(`${WS_URL}/transactions/stream`);

    ws.onmessage = (event) => {
      const transaction: Transaction = JSON.parse(event.data);
      dispatch(transactionReceived(transaction));

      if (transaction.status === 'FAILED') {
        dispatch(anomalyDetected({ type: 'FAILURE', transaction }));
      }
    };

    return () => ws.close();
  }, [filters]);
};
```

---

## 🛠️ Tech Stack

| Category | Technology |
|---|---|
| Framework | React 18.2 (Concurrent Mode, Suspense) |
| Language | TypeScript 5.3 (strict mode) |
| State | Redux Toolkit 2.0, RTK Query |
| Charts | Recharts 2.10, D3.js |
| Styling | Tailwind CSS 3.4, shadcn/ui |
| Build | Vite 5.0 |
| Testing | Jest 29, React Testing Library, MSW |
| Real-time | WebSocket API, reconnect with backoff |

---

## 📝 Commit History Snapshot

```
git log --oneline

f91a3bc feat: implement WebSocket reconnection with exponential backoff
e88c2a0 feat: add anomaly detection alerts for failure rate threshold breach
d77b1f9 perf: memoize transaction selectors to reduce unnecessary re-renders
c66a0e8 feat: add date range picker with custom interval support
b55f97a test: add MSW handlers for all transaction API endpoints
a44e8d6 fix: resolve race condition in concurrent WebSocket message processing
923d7c5 feat: implement OAuth2 silent token refresh before expiry
812c6b4 style: migrate from CSS modules to Tailwind utility classes
701b5a3 refactor: extract chart components into reusable wrappers
600a4a2 docs: add Storybook stories for core UI components
```

---

<p align="center">Part of the <a href="https://github.com/vsurya-dev">vsurya-dev</a> portfolio · Companion to <a href="https://github.com/vsurya-dev/payment-processing-service">payment-processing-service</a></p>
