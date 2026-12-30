# ⚡ CoinCubeX — Interactive 3D Crypto Markets & Intelligence

<p align="center">
  <strong>Explore the Market. Navigate the Cube. Understand the Data.</strong><br/>
  Interactive 3D Crypto Discovery · Market Intelligence · Dapp Explorer · Paper Trading
</p>

<p align="center">
  <a href="https://coincubex.com">🌐 Platform</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Web3-blueviolet" alt="Web3"/>
  <img src="https://img.shields.io/badge/Experience-Interactive%203D-blue" alt="Interactive 3D"/>
  <img src="https://img.shields.io/badge/Markets-Crypto-success" alt="Crypto Markets"/>
  <img src="https://img.shields.io/badge/AI-LOY%20Intelligence-purple" alt="LOY AI"/>
  <img src="https://img.shields.io/badge/License-MIT-green" alt="MIT License"/>
</p>

---

## 🌌 About CoinCubeX

**CoinCubeX** is an interactive cryptocurrency market platform built around a four-sided 3D Coin Cube.

It combines cryptocurrency discovery, market visualization, interactive charts, trading activity, order-book information, AI-assisted analysis, decentralized application discovery, and simulated trading into one connected digital experience.

Rather than presenting cryptocurrency information through conventional dashboards alone, CoinCubeX introduces a visual 3D environment where users can explore tokens, navigate market information, and access connected financial tools.

The platform brings together:

- Interactive 3D Coin Cube.
- Coin Cube MAX professional terminal development.
- Token Cards and 3D market universe.
- Individual token tracker pages.
- Market charts and analytics.
- Order-book and market-depth components.
- LOY AI-assisted market intelligence.
- Searchable decentralized application directory.
- Paper trading and virtual accounts.
- Voice and live-interaction modules.

**One connected environment for cryptocurrency discovery and market exploration.**

## 🚀 Platform Features

### 🧊 1. Interactive 3D Coin Cube

The central CoinCubeX experience is an interactive four-sided 3D market cube.

The main `/` and `/cube` routes provide access to the Coin Cube experience.

Features include:

- Interactive 3D environment.
- Four-sided cube visualization.
- Token selection and market context.
- Price and chart information.
- Market activity views.
- Order-book and market-depth components.
- LOY AI integration.
- Virtual trading tools.

The selected asset and available market data determine the information displayed.

### 📊 2. Coin Cube MAX — Professional Terminal

Coin Cube MAX represents the platform's professional-terminal development direction.

The goal is to connect the selected cryptocurrency with its charts, market panels, trading information, and analytical tools in one workspace.

Planned terminal improvements include:

- Connected asset selection.
- Interactive market charts.
- Market activity panels.
- Order-book visualization.
- Market depth.
- Chart overlays and indicators.
- Responsive terminal layouts.
- Integrated trading tools.

Terminal enhancements are tracked in the project roadmap and should not be interpreted as completed functionality until implemented and verified.

### 🪙 3. Token Cards — 3D Market Universe

Explore cryptocurrency assets through an interactive token-card environment.

The bundled repository catalog contains **20,770 token records** at the time of documentation.

Features include:

- Token discovery.
- Search by token information.
- Category filtering.
- Token selection.
- Interactive 3D market-universe presentation.
- Navigation to individual token pages.

Catalog size does not guarantee complete metadata or live market information for every record.

### 🔍 4. Individual Token Tracker

Explore individual cryptocurrencies through dedicated tracker pages.

Route:

`/token/:symbol`

The tracker is designed to connect:

- Token market information.
- Interactive charting.
- Transaction activity.
- Order-book context.
- LOY AI analysis.
- Paper-trading functionality.

Available information depends on the selected asset and its underlying data sources.

### 🌐 5. Decentralized Application Directory

Discover decentralized applications through the CoinCubeX Dapp Directory.

The bundled Dapp catalog contains **5,148 records** at the time of documentation.

Features include:

- Dapp search.
- Category filtering.
- Blockchain network filtering.
- Application selection.
- Directory refresh.
- External application links.
- Available project metadata.
- Logo and market-information presentation where available.

Users can explore applications across supported categories and networks.

**Security note:** Catalog inclusion does not mean a Dapp is verified or safe. Always independently review external websites before connecting a wallet.

### 🧠 6. LOY AI Market Intelligence

Meet **LOY**, CoinCubeX's AI-assisted market-analysis feature.

LOY connects structured market information with AI-assisted interpretation.

The codebase includes:

- LOY analysis engine.
- Market snapshot integration.
- Server-side AI analysis function.
- Indicator and pattern analysis modules.
- AI-generated analytical summaries.

The objective is to provide additional context around cryptocurrency market activity and help users interpret available information.

AI-generated analysis can be incomplete or incorrect. It is not a guaranteed prediction or trading signal.

### 📈 7. Charting & Market Analytics

CoinCubeX includes charting and market-analysis modules built around:

- TradingView Lightweight Charts.
- Recharts.
- Chart data utilities.
- Chart layers.
- Market indicators.
- Pattern-analysis modules.
- Token tracker chart components.

Chart functionality depends on the selected asset and the availability of historical market data.

### 💹 8. Paper Trading — Virtual Exchange

Explore simulated trading through the CoinCubeX paper-exchange system.

The repository contains:

- Paper-exchange server functions.
- Execution logic.
- Virtual account storage.
- Trading utilities.
- Database migration files.
- Order and position modules.

Paper trading is designed for simulated trading workflows.

It does not represent real exchange execution, asset custody, or guaranteed execution in external markets.

### 🎙️ 9. Voice & Live Interaction

The repository includes modules for:

- Voice commands.
- Live context.
- Live captions.
- Live relay functionality.

Browser audio behavior, microphone permissions, and service-dependent functionality should be verified in the deployed environment.

---

## 🏗️ Architecture

CoinCubeX is organized into connected application modules.

```text
COINCUBEX
│
├── 🧊 3D COIN CUBE
│   ├── Four-Sided 3D Scene
│   ├── Cube Interaction
│   ├── Market Visualization
│   └── Coin Cube Experience
│
├── 📊 MARKET TERMINAL
│   ├── Market Data
│   ├── Charts and Chart Layers
│   ├── Market Activity
│   ├── Order-Book / Depth
│   └── Trading Workspace
│
├── 🪙 TOKEN DISCOVERY
│   ├── Token Registry
│   ├── Token Catalog
│   ├── 3D Token Cards
│   └── Token Tracker
│
├── 🌐 DAPP DIRECTORY
│   ├── Dapp Catalog
│   ├── Category Filtering
│   ├── Network Filtering
│   └── Dapp Universe
│
├── 🧠 LOY INTELLIGENCE
│   ├── LOY Engine
│   ├── Market Snapshot
│   ├── Indicators and Patterns
│   └── AI Analysis Function
│
├── 💹 PAPER EXCHANGE
│   ├── Paper Account
│   ├── Order and Position Logic
│   ├── Paper Execution
│   └── Account Storage
│
└── ⚙️ PLATFORM SERVICES
    ├── TanStack Routes
    ├── Server Functions
    ├── Market Data Services
    ├── Database / Drizzle
    └── Voice and Live Interaction
```

## 🧰 Technology Stack

| Category | Technology |
|---|---|
| UI Framework | React 19 |
| Language | TypeScript |
| Application Framework | TanStack Start |
| Routing | TanStack Router |
| Build Tool | Vite |
| 3D Rendering | Three.js |
| React 3D | React Three Fiber, Drei |
| Charts | Lightweight Charts, Recharts |
| UI Components | Radix UI |
| Styling | Tailwind CSS 4 |
| Icons | Lucide React |
| Validation | Zod |
| Server Integrations | TanStack Server Functions |
| Database | PostgreSQL |
| ORM | Drizzle ORM / Drizzle Kit |
| Authentication | Supabase client packages |
| Testing | Vitest, Testing Library |
| Linting | Oxlint |
| Formatting | Prettier |
| Package Management | Bun |

## 🔌 Data & Service Integrations

The repository includes integration modules for market data, token discovery, Dapp catalogs, AI analysis, authentication, and database functionality.

| Integration | Purpose |
|---|---|
| Market Data Services | Cryptocurrency market information |
| Lovable AI Gateway | AI-assisted LOY analysis |
| Supabase | Client and cloud-auth integration |
| Drizzle ORM | Database configuration and migrations |
| Token Catalog | Bundled token discovery |
| Dapp Catalog | Bundled decentralized application discovery |

External service availability, supported networks, rate limits, and data coverage depend on the active deployment configuration.

## 🗂️ Project Structure

```text
.
├── public/
│   ├── token-catalog.json
│   ├── dapp-catalog.json
│   └── static-assets/
│
├── drizzle/
│   └── migrations/
│
├── src/
│   ├── components/
│   │   ├── coincubex/
│   │   ├── coin-cube-scene.tsx
│   │   ├── market-universe.tsx
│   │   ├── dapp-universe.tsx
│   │   └── tracker.tsx
│   │
│   ├── hooks/
│   ├── lib/
│   └── routes/
│       ├── index.tsx
│       ├── cube.tsx
│       ├── cards.tsx
│       ├── dapps.tsx
│       └── token.$symbol.tsx
│
├── package.json
├── bun.lock
├── drizzle.config.ts
├── roadmap.md
└── README.md
```

## 🧭 Application Routes

| Route | Description |
|---|---|
| `/` | Main 3D Coin Cube |
| `/cube` | Coin Cube experience |
| `/cards` | Token Cards / Market Universe |
| `/dapps` | Decentralized application directory |
| `/token/:symbol` | Individual token tracker |
| `/api/token-logo/:id` | Token logo API |
| `/api/dapp-logo/:id` | Dapp logo API |

## ⚡ Getting Started

### Requirements

- Bun (recommended).
- Compatible Node.js environment if using npm.
- Modern browser with WebGL support.
- Valid configuration for hosted services used by the application.

### Clone Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd <REPOSITORY_FOLDER>
```

### Install Dependencies

```bash
bun install
```

### Start Development Server

```bash
bun run dev
```

Vite will display the local development URL in your terminal.

### Production Build

```bash
bun run build
```

### Preview Build

```bash
bun run preview
```

### Tests & Code Quality

```bash
bun run test
bun run lint
bun run format
```

Available commands are defined in `package.json`.

The repository roadmap records a previous verification run of 130 passing tests. Run the current test suite to verify the latest state.

## 🔐 Security & Configuration

Security is essential when developing and deploying cryptocurrency applications.

Before publishing or sharing the repository:

- Review local environment files for credentials.
- Keep private `.env` files out of version control.
- Provide `.env.example` with safe placeholders.
- Never expose private API keys in browser-accessible variables.
- Protect database passwords and service-role credentials.
- Protect wallet secrets and privileged RPC credentials.
- Keep migration credentials restricted to secure deployment environments.
- Review external service configuration before production deployment.

Variables prefixed with `VITE_` may be exposed to browser users.

The database configuration references `LOVABLE_DB_MIGRATION_URL`. Keep its value private.

**Important:** The original project archive contained a local `.env` file. Its contents must never be published. If a real credential was exposed, revoke and rotate it.

## 🛡️ Responsible Use

CoinCubeX provides cryptocurrency market information, visualization, AI-assisted analysis, and simulated trading tools.

Please remember:

- Market data may be delayed, incomplete, inaccurate, or unavailable.
- AI-generated analysis can be incorrect.
- Charts and technical indicators do not guarantee profitable results.
- Paper trading is simulated, not live exchange execution.
- Dapp listings are not automatically security-verified.
- Always verify external URLs before connecting a wallet.
- Evaluate financial risks independently.

## 🗺️ Development Roadmap

CoinCubeX is an evolving project. The roadmap distinguishes existing functionality from improvements that still require implementation and verification.

### Phase 0 — Project Integrity
- [ ] Re-run automated tests and production build.
- [ ] Verify service configuration.
- [ ] Review repository history for accidental secrets.
- [ ] Verify account persistence.
- [ ] Verify voice functionality in supported browsers.

### Phase 1 — Core Experience
- [ ] Improve navigation consistency.
- [ ] Standardize loading and error states.
- [ ] Improve mobile interaction.
- [ ] Optimize initial 3D scene loading.
- [ ] Improve market-data recovery behavior.

### Phase 2 — Unified Token Discovery
- [ ] Unify All Tokens and Token Cards.
- [ ] Improve token search and filtering.
- [ ] Resolve duplicate-symbol ambiguity.
- [ ] Improve token metadata and logo handling.
- [ ] Standardize token selection and navigation.

### Phase 3 — Dapp Directory
- [ ] Expand the available public Dapp dataset.
- [ ] Improve category and network filtering.
- [ ] Improve metadata and logo handling.
- [ ] Handle duplicate and broken listings.
- [ ] Improve external-link warnings.

### Phase 4 — Coin Cube MAX
- [ ] Develop the professional terminal experience.
- [ ] Connect selected-token state across panels.
- [ ] Improve charts and market activity.
- [ ] Improve order-book and market-depth presentation.
- [ ] Optimize desktop and mobile terminal layouts.

### Phase 5 — Charting & Analytics
- [ ] Improve timeframe selection.
- [ ] Verify chart timestamps and data mapping.
- [ ] Improve chart overlays and indicators.
- [ ] Add stronger data-quality handling.
- [ ] Expand regression testing.

### Phase 6 — LOY AI Intelligence
- [ ] Improve market snapshot accuracy.
- [ ] Separate market data from AI interpretation.
- [ ] Improve analysis timestamps and context.
- [ ] Improve AI error handling.
- [ ] Prevent stale analysis from appearing current.

### Phase 7 — Paper Exchange
- [ ] Verify account persistence.
- [ ] Verify order and position calculations.
- [ ] Improve simulated execution validation.
- [ ] Prevent duplicate order submissions.
- [ ] Verify trade history and balance consistency.

### Phase 8 — Voice & Live Interaction
- [ ] Verify microphone permissions.
- [ ] Test voice commands.
- [ ] Verify live captions and context.
- [ ] Improve connection and recovery states.

### Phase 9 — Performance & Accessibility
- [ ] Optimize 3D rendering.
- [ ] Reduce unnecessary network requests.
- [ ] Improve keyboard navigation.
- [ ] Review accessibility and contrast.
- [ ] Expand automated testing.

### Phase 10 — Release & Maintenance
- [ ] Verify production builds.
- [ ] Review deployment configuration.
- [ ] Verify external services.
- [ ] Review security and secrets.
- [ ] Maintain accurate release documentation.

## 📌 Project Status

The repository contains the main Coin Cube experience, Token Cards, Dapp Directory, token tracker, charting and market-analysis modules, LOY AI integration points, paper-exchange code, and voice/live-interaction modules.

The existing task tracker also identifies owner-dependent verification and further development work. Features should only be described as production-ready after their relevant tests and deployment checks pass.

## 🤝 Contributing

Contributions are welcome.

To contribute:

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Run tests and code-quality checks.
5. Submit a pull request.

Help improve the platform while preserving its 3D identity, application architecture, and existing functionality.

## ⚖️ License

Released under the **MIT License**.

See the [`LICENSE`](LICENSE) file for details.

---

<p align="center">
  <strong>⚡ COINCUBEX</strong><br/><br/>
  Explore the market. Experience the cube.<br/>
  Interactive 3D cryptocurrency discovery and market intelligence.
</p>
