⚡ COINCUBEX
Interactive 3D Crypto Markets • Token Discovery • Dapp Explorer • Market Intelligence • Paper Trading

Explore the market. Navigate the cube. Understand the data.
🌐 COINCUBEX PLATFORM
Project: CoinCubeX Exchange
Repository: CoinCubeX source repository
Framework: React 19 · TypeScript · TanStack Start · Vite

CoinCubeX is an interactive cryptocurrency market platform built around a four-sided 3D Coin Cube. It brings market information, token discovery, charting, market activity, order-book depth, AI-assisted analysis, and simulated trading tools into one visual workspace.

The platform also includes a 3D token-card universe, a decentralized application directory, and individual token tracker pages.
🌌 ABOUT COINCUBEX
CoinCubeX is designed to make cryptocurrency market information easier to explore through interactive 3D interfaces and connected market tools.

The project combines:
- An interactive 3D Coin Cube market experience.
- Token discovery and 3D token cards.
- Individual token tracker pages.
- Market charts and market-activity views.
- Order-book and market-depth components.
- LOY AI-assisted market analysis.
- A searchable decentralized application (Dapp) directory.
- Paper-trading and virtual-account functionality.
The application is an evolving project. Feature availability can depend on market-data sources, configured services, account access, and network conditions.
🎯 PLATFORM OBJECTIVES
- Present cryptocurrency market information in an interactive 3D environment.
- Make token discovery and navigation consistent across the platform.
- Provide useful charting and market-context tools.
- Organize decentralized applications by category and network.
- Integrate AI-assisted market analysis with clearly identified data context.
- Provide a simulated environment for exploring trading workflows.
- Improve reliability, performance, accessibility, and mobile usability.
- Build a maintainable platform that can expand without fragmenting its core experiences.
🧠 CORE PLATFORM MODULES
1. 3D COIN CUBE
The central CoinCubeX experience is an interactive four-sided 3D market cube.

The main / route and the /cube route both load the Coin Cube experience. The cube is supported by market-data, interaction, chart, and visualization modules.

The experience is designed to bring together:
- Token selection and market context.
- Price and chart information.
- Market activity and transaction views.
- Order-book and market-depth information.
- LOY intelligence.
- Virtual trading tools.
The exact data displayed depends on the selected asset and the availability of its underlying market sources.
2. COIN CUBE MAX / PROFESSIONAL TERMINAL
The project includes a professional-terminal development direction for Coin Cube MAX.

The intended experience is a more connected market workspace in which the selected asset, charts, market panels, and trading tools work together. The terminal upgrade is tracked in the roadmap below; do not interpret every proposed terminal enhancement as already complete.
3. TOKEN CARDS / MARKET UNIVERSE
The /cards route opens an interactive token-card and market-discovery experience.

The repository includes a local token catalog containing 20,770 token records at the time this documentation was prepared. This is the size of the bundled catalog, not a guarantee that every record has complete metadata or a live quote.

The token experience includes:
- Token search.
- Category filtering.
- Token selection.
- A 3D market-universe presentation.
- Navigation into individual token tracker pages.
4. TOKEN TRACKER
Individual token pages use the /token/:symbol route.

The tracker experience is designed to present a selected token's market information and related tools, including charting, transaction activity, order-book context, LOY analysis, and paper-trading functionality where supported by the available data and configuration.
5. DAPP DIRECTORY
The /dapps route provides an interactive directory for decentralized applications.

The repository includes a bundled Dapp catalog containing 5,148 records at the time this documentation was prepared. The dataset includes fields such as application name, category, network information, description, URL, logo, and selected market metrics where available.

The directory experience supports:
- Dapp search.
- Category filtering.
- Network filtering.
- Selecting an application.
- Refreshing the directory data.
- Opening application destinations through their listed links.
Catalog size does not guarantee that every listing is current, verified, safe, or available. Users should independently review destinations before connecting a wallet.
6. LOY AI MARKET INTELLIGENCE
LOY is the project's AI-assisted market-analysis feature.

The codebase includes a LOY analysis engine and a server function that connects the cube experience to AI analysis. The intended role is to help interpret a structured market snapshot and provide an analytical summary.

AI output can be incomplete or incorrect. It should be treated as an additional interpretation of market information, not as a verified prediction or trading signal.
7. CHARTING AND MARKET ANALYTICS
The project includes charting and market-analysis modules built around Lightweight Charts and Recharts.

Relevant code areas include:
- Chart market data and chart information.
- Chart layers and chart-reading utilities.
- Market indicators and pattern analysis.
- Token tracker chart presentation.
- Full-chart components.
Chart availability, historical depth, and displayed indicators depend on the selected token and the data returned by the relevant source.
8. PAPER TRADING / VIRTUAL EXCHANGE
CoinCubeX includes paper-exchange and simulated-trading modules.

The codebase contains paper-exchange server functions, execution logic, account storage, trading utilities, and database migration files.

Paper trading is a simulation. It does not represent a live exchange order, custody service, or guaranteed execution in an external market. Account persistence and signed-in behavior should be verified in the deployed environment.
9. VOICE AND LIVE INTERACTION SUPPORT
The repository contains voice-command, live-context, live-caption, and live-relay modules.

These are implementation areas for voice and live interaction support. Browser audio behavior and any owner-dependent configuration should be verified in the actual deployment before describing the full voice experience as operational.
🏗️ PLATFORM ARCHITECTURE
COINCUBEX
│
├── 3D COIN CUBE
│   ├── Four-Sided 3D Scene
│   ├── Cube Interaction
│   ├── Market Visualization
│   └── Coin Cube Experience
│
├── MARKET TERMINAL
│   ├── Market Data
│   ├── Charts and Chart Layers
│   ├── Market Activity
│   ├── Order-Book / Depth Components
│   └── Trading Workspace
│
├── TOKEN DISCOVERY
│   ├── Token Registry
│   ├── Token Catalog
│   ├── Token Cards / Market Universe
│   └── Token Tracker
│
├── DAPP DIRECTORY
│   ├── Dapp Catalog
│   ├── Category Filtering
│   ├── Network Filtering
│   └── Dapp Universe
│
├── LOY INTELLIGENCE
│   ├── LOY Engine
│   ├── Market Snapshot
│   ├── Indicators and Patterns
│   └── AI Analysis Function
│
├── PAPER EXCHANGE
│   ├── Paper Account
│   ├── Order and Position Logic
│   ├── Paper Execution
│   └── Account Storage
│
└── PLATFORM SERVICES
    ├── TanStack Routes and Server Functions
    ├── Market Data Services
    ├── Logo and Catalog APIs
    ├── Database / Drizzle Configuration
    └── Voice and Live Interaction Modules
🧰 TECHNOLOGY STACK
Area	Technology
UI framework	React 19
Language	TypeScript
Application framework	TanStack Start
Routing	TanStack Router
Build tooling	Vite
3D rendering	Three.js
React 3D integration	React Three Fiber and Drei
Charts	Lightweight Charts and Recharts
UI primitives	Radix UI
Styling	Tailwind CSS 4
Icons	Lucide React
Data validation	Zod
Server/data integrations	TanStack server functions, Supabase client package
Database tooling	Drizzle ORM / Drizzle Kit and PostgreSQL tooling
Testing	Vitest and Testing Library
Linting	Oxlint
Formatting	Prettier
Package lockfile	Bun
🔌 DATA AND SERVICE INTEGRATIONS
The source code contains market-data, catalog, AI-gateway, authentication, and database integration modules.

Examples of identifiable integration areas include:
- Market-data retrieval through server-side market-data modules.
- Token and Dapp catalogs bundled under public/.
- The Lovable AI Gateway package for AI-assisted analysis.
- Supabase client and cloud-auth packages.
- Drizzle database configuration and migration tooling.
The repository does not establish that every external provider, network, or endpoint is enabled in every deployment. Availability, rate limits, coverage, and response formats can change. Confirm the active provider configuration in the deployment environment.
🗂️ PROJECT STRUCTURE
.
├── public/
│   ├── token-catalog.json       # Bundled token records
│   ├── dapp-catalog.json        # Bundled Dapp records
│   └── ...                      # Static assets and web app files
│
├── drizzle/
│   └── migrations/              # Database migration history
│
├── src/
│   ├── components/
│   │   ├── coincubex/           # CoinCubeX-specific scenes and trackers
│   │   ├── coin-cube-scene.tsx  # Main 3D cube scene
│   │   ├── market-universe.tsx  # Token-card market universe
│   │   ├── dapp-universe.tsx    # Dapp discovery universe
│   │   └── tracker.tsx          # Token tracker experience
│   │
│   ├── hooks/                   # Token and Dapp registry hooks
│   ├── lib/                     # Market, chart, LOY, trading and app logic
│   └── routes/
│       ├── index.tsx            # Main Coin Cube
│       ├── cube.tsx             # Coin Cube route
│       ├── cards.tsx            # Token Cards
│       ├── dapps.tsx            # Dapp Directory
│       └── token.$symbol.tsx    # Token detail route
│
├── package.json
├── bun.lock
├── drizzle.config.ts
├── roadmap.md                  # Existing project task tracker
└── README.md
🧭 APPLICATION ROUTES
Route	Purpose
/	Main 3D Coin Cube experience
/cube	Coin Cube experience
/cards	Token Cards / market universe
/dapps	Dapp directory
/token/:symbol	Individual token tracker
/api/token-logo/:id	Token logo API route
/api/dapp-logo/:id	Dapp logo API route
🚀 GETTING STARTED
Requirements
- Bun is recommended because the repository includes bun.lock.
- A compatible Node.js environment if using npm instead.
- A modern browser with WebGL support for the 3D experiences.
- Valid environment configuration for any hosted services used by the deployment.
Install
git clone <repository-url>
cd <repository-folder>
bun install
Run locally
bun run dev
Vite will print the local development URL in the terminal.
Build and preview
bun run build
bun run preview
Tests and code quality
bun run test
bun run lint
bun run format
Available package scripts are defined in package.json. The repository roadmap records a previous verification run of 130 passing tests; run the test suite again to confirm the current state.
🔐 SECURITY AND CONFIGURATION
The uploaded project archive contains a local .env file. Do not publish its contents.

Before publishing or sharing the repository:
- Review local environment files for credentials and private values.
- Keep .env files out of version control.
- Provide an .env.example with variable names and safe placeholders only.
- Never expose database passwords, service-role keys, private API keys, wallet secrets, or privileged RPC credentials in browser-accessible variables.
- Treat any variable prefixed with VITE_ as potentially visible to browser users.
- Configure migration credentials only in the secure environment where migrations run.
- Do not include private user exports or account information in public documentation.
The database configuration references a migration URL through LOVABLE_DB_MIGRATION_URL. Its value must remain private.
🛡️ RISK AND RESPONSIBLE USE
CoinCubeX provides market information, visualization, AI-assisted analysis, and simulated trading tools for informational and educational use.
- Market data may be delayed, incomplete, inaccurate, or unavailable.
- AI-generated analysis can be wrong and is not a guarantee of future market movement.
- Charts and indicators do not guarantee a profitable outcome.
- Paper trading is simulated and is not live exchange execution.
- Dapp listings and external destinations are not automatically security-verified.
- Always verify a site's URL and assess wallet-connection risks before interacting with a Dapp.
- CoinCubeX is not a substitute for independent research or professional financial advice.
🚀 COINCUBEX DEVELOPMENT ROADMAP
The roadmap below combines the repository's existing roadmap.md with a broader, staged development plan. It distinguishes recorded work from planned improvements. A checked item reflects the existing repository roadmap and should be revalidated before a new release.
📍 CURRENT PROJECT STATUS
The repository's current task tracker records:
- [x] Main application imported and original CoinCubeX cube isolated.
- [x] Cloud paper-account schema restored.
- [x] Tests and desktop/mobile navigation and cube previously verified; 130 tests passed in that recorded run.
- [ ] Existing account/user import — awaiting optional owner-provided exports.
- [ ] Live voice audio verification — awaiting verification in the owner's browser.
- [ ] Original Vytron image — requires the actual image upload; the archive contains only an asset pointer.
- [ ] Signed-in saved paper-account verification — awaiting the owner's Google sign-in verification.
The repository also records these current upgrades as outstanding:
- [ ] Unify All Tokens with the Token Cards finder.
- [ ] Load the full public Dapp directory and expose its categories and networks.
- [ ] Upgrade Coin Cube MAX into an interactive professional terminal.
- [ ] Verify search, selection, chart tools, and mobile layout.
PHASE 0 — BASELINE, ACCESS AND PROJECT INTEGRITY
Objective: Establish a clean and verifiable development baseline before expanding the platform.
- [ ] Confirm the current development environment and required service configuration.
- [ ] Re-run the full automated test suite and record the current result.
- [ ] Run lint, formatting checks, and a production build.
- [ ] Resolve or document owner-dependent account import requirements.
- [ ] Verify signed-in paper-account persistence with the owner.
- [ ] Verify live voice audio in the target browser.
- [ ] Obtain the original image asset if it is still required.
- [ ] Review repository history and configuration for accidental secrets.
- [ ] Document external-service dependencies and known blockers.
Completion criteria: The application has a repeatable baseline, owner-dependent blockers are resolved or documented, and no private credentials are exposed.
PHASE 1 — CORE EXPERIENCE AND NAVIGATION
Objective: Make the primary application experience stable, consistent, and easy to navigate.
- [ ] Verify / and /cube load the intended Coin Cube experience.
- [ ] Verify navigation between Coin Cube, Token Cards, Dapps, and token details.
- [ ] Standardize loading, empty, stale-data, and error states.
- [ ] Ensure token selection and search state remain consistent when navigating.
- [ ] Verify query-string state restoration and browser back/forward behavior.
- [ ] Review mobile touch targets, overlays, controls, and navigation.
- [ ] Improve first-load experience and prevent avoidable scene re-renders.
- [ ] Add clear recovery behavior when market-data sources are unavailable.
Completion criteria: The main routes and core navigation work reliably on supported desktop and mobile browsers, with clear feedback for unavailable data.
PHASE 2 — UNIFIED TOKEN DISCOVERY
Objective: Connect All Tokens and Token Cards into one consistent token-discovery system.
- [ ] Unify the All Tokens experience with the Token Cards finder.
- [ ] Use a shared token registry as the source for both experiences.
- [ ] Provide consistent search by token name and symbol.
- [ ] Standardize category filters and sorting options supported by the data.
- [ ] Preserve selected token and filter state between views.
- [ ] Resolve duplicate-symbol ambiguity using stable token identifiers.
- [ ] Handle incomplete token metadata and unavailable quotes.
- [ ] Ensure selecting a token opens the correct /token/:symbol experience.
- [ ] Verify token-logo retrieval and fallback behavior.
- [ ] Review catalog refresh and update strategy.
Completion criteria: Token search, filtering, selection, and detail navigation behave consistently across the token-discovery experiences.
PHASE 3 — DAPP DIRECTORY EXPANSION
Objective: Make the Dapp directory comprehensive, searchable, and easier to evaluate.
- [ ] Review the bundled Dapp catalog and its data quality.
- [ ] Load the intended full public Dapp dataset.
- [ ] Expose all categories represented in the available source data.
- [ ] Expose all supported networks represented in the available source data.
- [ ] Improve search across Dapp name and available descriptive fields.
- [ ] Standardize category and network filtering.
- [ ] Handle missing logos, broken URLs, incomplete metadata, and duplicate listings.
- [ ] Add clear refresh and data-source status behavior.
- [ ] Distinguish catalog presence from security verification.
- [ ] Verify outbound links and wallet-connection warnings.
Completion criteria: The directory can search and filter the available dataset reliably and clearly communicates that listings are not automatically security-approved.
PHASE 4 — COIN CUBE MAX PROFESSIONAL TERMINAL
Objective: Evolve Coin Cube MAX into a connected professional market workspace while preserving the 3D identity of CoinCubeX.
- [ ] Define a clear terminal information hierarchy and responsive layout.
- [ ] Connect selected-token state across the cube and market panels.
- [ ] Connect price, chart, market activity, and depth views to the selected token where data exists.
- [ ] Improve chart time-range controls and supported chart interactions.
- [ ] Make chart tools and overlays respond consistently to user input.
- [ ] Ensure order-book and market-depth panels communicate data availability and timestamps.
- [ ] Improve transaction/activity presentation and loading behavior.
- [ ] Add useful panel resizing or layout controls where appropriate.
- [ ] Avoid unnecessary duplicated data requests between panels.
- [ ] Optimize 3D rendering and chart updates under frequent market refreshes.
- [ ] Create a deliberate mobile terminal layout rather than shrinking desktop panels.
Completion criteria: Selecting an asset updates the relevant market panels consistently, chart interactions work as labeled, and the terminal remains responsive across supported devices.
PHASE 5 — CHARTING AND MARKET ANALYTICS
Objective: Make charting and market context more useful, understandable, and reliable.
- [ ] Verify chart data mapping, timestamps, and symbol selection.
- [ ] Improve historical timeframe selection where source data supports it.
- [ ] Verify chart overlays and chart-layer interactions.
- [ ] Improve indicator and pattern presentation.
- [ ] Show the data source and freshness context where practical.
- [ ] Handle gaps, malformed candles, and provider errors safely.
- [ ] Ensure chart state follows the selected token.
- [ ] Add regression tests for chart updates and token changes.
- [ ] Keep analytical labels descriptive and avoid implying certainty.
Completion criteria: Charts display the correct asset and timeframe, communicate data limitations, and recover gracefully from missing or invalid data.
PHASE 6 — LOY AI INTELLIGENCE
Objective: Improve the clarity, context, and reliability of AI-assisted market analysis.
- [ ] Verify the market snapshot passed to LOY reflects the selected asset.
- [ ] Document the inputs used by the analysis engine.
- [ ] Separate raw market data, rule-based indicators, and AI-generated interpretation.
- [ ] Display loading, unavailable, and incomplete-input states.
- [ ] Handle AI gateway errors, timeouts, and rate limits.
- [ ] Prevent stale analysis from appearing as current analysis.
- [ ] Add timestamps and relevant asset context to analysis results.
- [ ] Review prompt and response structure for consistent output.
- [ ] Avoid presenting generated analysis as a guaranteed prediction or instruction to trade.
Completion criteria: LOY results are tied to a clear market context, distinguish analysis from source data, and disclose failures or incomplete inputs.
PHASE 7 — PAPER EXCHANGE AND ACCOUNT RELIABILITY
Objective: Make simulated trading workflows consistent and transparent.
- [ ] Verify paper-account creation and retrieval.
- [ ] Verify account balance calculations and persistence.
- [ ] Verify order validation and simulated execution behavior.
- [ ] Verify open positions, closed positions, and trade history.
- [ ] Prevent duplicate order submissions.
- [ ] Handle invalid quantities, unavailable prices, and stale market data.
- [ ] Verify signed-in account persistence with the owner.
- [ ] Review database migration behavior and recovery paths.
- [ ] Clearly label all simulated orders, balances, and positions as paper trading.
- [ ] Ensure no interface implies a simulated order was sent to a real exchange.
Completion criteria: Paper-account state is internally consistent, persistence works in the supported environment, and simulation is clearly distinguished from live trading.
PHASE 8 — VOICE AND LIVE INTERACTION
Objective: Verify and improve the repository's voice and live-interaction modules.
- [ ] Verify browser microphone permission and audio playback behavior.
- [ ] Verify voice-command recognition and supported command handling.
- [ ] Verify live-context and caption behavior.
- [ ] Verify relay connection and disconnection handling.
- [ ] Provide clear microphone, connection, and permission states.
- [ ] Ensure voice features fail gracefully when browser or service support is unavailable.
- [ ] Document supported browsers and any required service configuration.
Completion criteria: Supported voice interactions work in the target environment and provide clear feedback when permissions or services are unavailable.
PHASE 9 — PERFORMANCE, ACCESSIBILITY AND QUALITY
Objective: Improve the overall quality of the data-heavy 3D application.
- [ ] Profile 3D scene rendering on representative desktop and mobile hardware.
- [ ] Optimize scene complexity, animation, and avoidable component updates.
- [ ] Profile chart updates and market-data request frequency.
- [ ] Add progressive loading or virtualization where profiling demonstrates a need.
- [ ] Reduce unnecessary network requests and repeated parsing.
- [ ] Verify keyboard navigation and accessible labels.
- [ ] Review contrast, focus states, and reduced-motion behavior.
- [ ] Test supported browsers and screen sizes.
- [ ] Expand automated coverage for critical user journeys.
- [ ] Document performance limitations and supported device expectations.
Completion criteria: Critical flows remain usable under expected data and scene loads, and accessibility and browser checks are documented.
PHASE 10 — RELEASE AND MAINTENANCE
Objective: Prepare a stable, documented release process.
- [ ] Confirm production build succeeds.
- [ ] Confirm automated tests and lint checks pass.
- [ ] Verify production environment variables and service connectivity.
- [ ] Review database migrations and deployment requirements.
- [ ] Confirm no secrets or private data are included in the release.
- [ ] Verify all public routes and outbound links.
- [ ] Document known limitations and service dependencies.
- [ ] Add release notes for user-visible changes.
- [ ] Establish a repeatable post-deployment smoke-test checklist.
- [ ] Keep the README and roadmap aligned with the actual shipped product.
Completion criteria: The release is reproducible, core routes are verified, configuration is secure, and documented claims match the deployed application.
🏁 PRIORITY SUMMARY
Priority	Workstream	Outcome
P0	Baseline and owner-dependent verification	Confirm current project health and remove blockers
P1	Core navigation and data states	Reliable foundation
P1	Unified token discovery	Consistent token experience
P1	Dapp directory	Expanded discovery and filtering
P2	Coin Cube MAX terminal	Connected professional market workspace
P2	Charting and analytics	More dependable market context
P2	LOY AI intelligence	Clearer, context-aware analysis
P2	Paper exchange	Reliable simulated trading
P3	Voice and live interaction	Verified real-time interaction
P3	Performance and accessibility	Better usability and scalability
P3	Release and maintenance	Repeatable production process
✅ RELEASE ACCEPTANCE CHECKLIST
A release should not be described as production-ready until the relevant checks have been completed:
- [X] Main Coin Cube routes load correctly.
- [X] Token discovery, search, filtering, and selection work.
- [X] Token detail pages resolve the correct asset.
- [X] Dapp search and category/network filters work.
- [X] Chart and market panels show correct asset context.
- [ ] LOY analysis communicates its source context and limitations.
- [X] Paper trading is clearly simulated and account behavior is verified.
- [X] Loading, stale-data, and error states are present.
- [X] Desktop and mobile layouts have been checked.
- [X] Tests, lint, and production build pass.
- [X] Secrets and private configuration values are excluded.
- [X] Public documentation reflects shipped functionality.
📌 PROJECT STATUS
CoinCubeX is an evolving interactive crypto-market project. Its repository already contains the 3D Coin Cube, token-card and Dapp experiences, token tracker, charting and market-analysis modules, LOY AI integration points, paper-exchange code, and voice/live-interaction modules.

The roadmap focuses on connecting these experiences, verifying service- and account-dependent behavior, improving the professional terminal, and preparing the platform for reliable wider use. Planned items remain development targets until implemented and tested.
⚡ COINCUBEX
Explore the market. Experience the cube.

Interactive 3D cryptocurrency discovery and market intelligence.
