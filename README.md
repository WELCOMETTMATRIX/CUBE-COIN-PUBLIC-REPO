CoinCubeX
CoinCubeX is an interactive crypto-market application built around a 3D Coin Cube and a collection of market, token-discovery, charting, intelligence, and paper-trading experiences.

The application uses React 19, TypeScript, TanStack Start/Router, Vite, Three.js / React Three Fiber, and Lightweight Charts. It is structured as a web application with file-based routes and server functions.
Main experiences
Route	Experience
/	Main Coin Cube experience
/cube	Coin Cube experience (alternate route)
/cards	3D token-card and market discovery universe
/dapps	Decentralized application directory
/token/:symbol	Individual token market and tracker page
Coin Cube
The main experience is an interactive four-sided 3D crypto-market cube. Its supporting components and market logic include market summaries, charts, order-book information, transaction activity, token selection, and LOY market-intelligence analysis.
Token Cards
The /cards experience presents token discovery through an interactive 3D card/universe interface. It uses the token registry and supports token selection, search, and category filtering.
Dapp Directory
The /dapps experience provides a searchable and filterable directory of decentralized applications. The interface supports app selection, category filtering, network filtering, and refreshing the directory data.
Token Details and Trading
Individual token pages use the tracker experience. The codebase also includes charting, trading workspace, paper-exchange, order, position, and paper-account modules. Paper trading is simulated; it is not a connection to a live brokerage or an instruction to execute real trades.
LOY Intelligence
LOY is the market-analysis feature integrated with the Coin Cube. Its server function submits a structured market snapshot to the Lovable AI Gateway and returns an analysis. AI analysis depends on the configured gateway and available account credits.
Technology
- Frontend: React 19, TypeScript
- Application framework and routing: TanStack Start and TanStack Router
- Build and development: Vite
- 3D rendering: Three.js, React Three Fiber, and Drei
- Charts: Lightweight Charts and Recharts
- UI: Radix UI, Tailwind CSS 4, and Lucide icons
- Data validation: Zod
- Server/data integrations: TanStack server functions, Supabase client package, Drizzle ORM/Kit, and PostgreSQL tooling
- Testing and code quality: Vitest, Testing Library, Oxlint, and Prettier
- Package manager lockfile: bun.lock
Project structure
.
├── public/                 # Static assets and token/dapp catalog data
├── drizzle/                # Database migration files and metadata
├── src/
│   ├── components/         # Coin Cube, 3D scenes, cards, charts, trackers, UI
│   ├── hooks/              # React hooks for token and dapp registries
│   ├── lib/                # Market data, trading, chart, LOY, and app logic
│   ├── routes/             # TanStack file-based routes
│   ├── styles/             # Application styles (if present)
│   └── ...
├── package.json
├── bun.lock
├── drizzle.config.ts
└── README.md
Important implementation areas include:
- src/components/coin-cube-experience.tsx — main Coin Cube experience.
- src/components/coin-cube-scene.tsx and related scene files — 3D cube rendering.
- src/components/market-universe.tsx — token-card market universe.
- src/components/dapp-universe.tsx — decentralized-app universe.
- src/components/tracker.tsx — individual token tracker.
- src/lib/token-registry.ts and src/hooks/use-token-registry.ts — token registry logic.
- src/lib/dapp-directory.ts and src/hooks/use-dapp-registry.ts — dapp directory logic.
- src/lib/market-data.server.ts — server-side market data retrieval.
- src/lib/paper-exchange.server.ts and src/lib/paper-exchange.functions.ts — paper-exchange logic and server functions.
- src/lib/cube-ai.functions.ts — LOY AI analysis server function.
- drizzle/migrations/ — database migration history.
Requirements
- Bun (recommended, because the repository includes bun.lock) or a compatible Node.js installation.
- A supported modern browser with WebGL enabled for the 3D experiences.
- Environment configuration for any enabled hosted services, authentication, database, or AI features.
Getting started
Clone the repository and install dependencies:
git clone <repository-url>
cd <repository-folder>
bun install
Start the local development server:
bun run dev
Vite will print the local URL in the terminal.

Build the production application:
bun run build
Preview the production build locally:
bun run preview
Run the test suite:
bun run test
Run the linter:
bun run lint
Format the project:
bun run format
If you use npm instead of Bun, the equivalent commands are npm install, npm run dev, npm run build, npm run preview, npm test, and npm run lint.
Environment configuration
The archive includes a .env file. Do not publish real credentials or private keys. Before sharing this repository publicly, review the file and remove any secret values. Keep local environment files out of version control and provide a safe .env.example containing variable names and placeholder values only.

The current project configuration references these environment-variable names:
SUPABASE_PROJECT_ID=
SUPABASE_PUBLISHABLE_KEY=
SUPABASE_URL=
VITE_SUPABASE_PROJECT_ID=
VITE_SUPABASE_PUBLISHABLE_KEY=
VITE_SUPABASE_URL=
Only put values intended for browser exposure in VITE_ variables. Never put service-role keys, database passwords, private API keys, wallet secrets, or other privileged credentials in client-exposed variables.

The Drizzle migration configuration also reads LOVABLE_DB_MIGRATION_URL when database migrations are run. Configure it securely in the environment where migrations are executed; do not commit its value.

Some functionality may require external services or network access. For example, LOY uses the Lovable AI Gateway, while market-data modules retrieve public market information from external market-data endpoints. External providers can impose rate limits, change response formats, or become temporarily unavailable.
Database
Drizzle configuration is present and points to drizzle/schema.ts and drizzle/migrations/. The checked-in schema file is currently an intentionally blank generated placeholder, while a migration file is present. Review the active database setup and migration history before attempting schema changes or deploying database-dependent functionality.
Development notes
- Routes are file-based and live in src/routes/.
- The route tree is generated by the TanStack Router tooling; do not hand-edit generated route-tree files.
- The main and cube routes both render the Coin Cube experience.
- The /cards and /dapps pages keep search/filter/selection state in route search parameters.
- 3D rendering performance depends on the device GPU, browser, scene complexity, and graphics settings.
- Live market data and AI output can be delayed or unavailable; show users the relevant loading, stale-data, or error state rather than treating missing data as a valid quote.
- Paper trading is a simulation. Confirm data freshness and execution assumptions before using any output for financial decisions.
Current project status
The repository's roadmap.md is the source of truth for tracked follow-up work. At the time this README was prepared, it lists these planned upgrades:
- Unify the All Tokens experience with the Token Cards finder.
- Load the full public dapp directory and expose its categories and networks.
- Upgrade Coin Cube MAX into an interactive professional terminal.
- Verify search, selection, chart tools, and mobile layout.
- Complete owner-dependent account import and sign-in verification where applicable.
These are roadmap items, not claims that the features are already complete.
Contributing
1. Create a branch for your change.
2. Keep the existing route and component architecture consistent.
3. Avoid committing secrets, local environment files, generated build output, or private user data.
4. Run the relevant tests and lint checks.
5. Submit a pull request describing the change and any environment or migration requirements.
Disclaimer
CoinCubeX provides market information, charting, analysis, and simulated trading functionality for informational and educational purposes. Market data may be delayed, incomplete, or incorrect. AI-generated analysis can be wrong. Nothing in the application is financial, investment, or trading advice. Users are responsible for independently verifying information and evaluating risk.
