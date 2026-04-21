# AssetCompass – Technischer Überblick für Engineers

> **Für wen:** Software Engineers, die neu ins Projekt einsteigen  
> **Stand:** April 2026  
> **Primary App:** `webapp/` (Next.js 16, Port 3000)

---

## 1. Was ist AssetCompass?

AssetCompass ist ein persönliches **Wealth-Management-System** – eine Web-App, die alle Vermögenswerte an einem Ort zusammenführt:

- Aktien, ETFs, Anleihen (über mehrere Depots)
- Kryptowährungen
- Immobilien (Bewertung, Mietverwaltung, Hypotheken)
- Cash, Schulden, Kredite
- Steuer-Tracking (FIFO Tax Lots, Freistellungsauftrag)

Das Ziel: ein privates "Bloomberg Terminal" für Privatpersonen und kleine Familienvermögen.

---

## 2. Wie das Projekt aufgebaut ist

### Repository-Struktur

```
business1_assetcompass/
├── webapp/          ← PRIMARY APP  (Next.js 16 Full-Stack)
├── prototype/       ← Alt: Vanilla JS Demo, wird nicht mehr entwickelt
├── backend/         ← Alt: Python FastAPI Referenz-Impl., nicht integriert
├── testdata/        ← Beispiel-CSV/PDFs für Importe
├── docs/            ← Diese Datei + Deployment-Guides
└── .github/
    └── workflows/   ← CI/CD (aktuell: nur GitHub Pages für Prototype)
```

### Wie der Stack entstanden ist

| Phase | Was gebaut wurde | Tech |
|-------|-----------------|------|
| V0 – Prototype | Vanilla JS UI-Demo | HTML/CSS/JS, kein Framework |
| V0.5 – Backend PoC | Portfolio-Mathematik in Python | FastAPI, SQLite, Pydantic |
| V1 – Production App | Full-Stack Next.js App mit echter DB | Next.js 16, Prisma, SQLite |

Die `webapp/` ist die Synthese: alle Features der Python-Backend-Logik wurden in TypeScript reimplementiert, alles in einem Monolith zusammengeführt.

---

## 3. Tech Stack im Detail

### Überblick

| Kategorie | Technologie | Version | Wozu |
|-----------|------------|---------|------|
| Framework | Next.js | 16.2.1 | App Router, SSR, API Routes, Server Actions |
| Runtime | React | 19.2.4 | UI-Komponenten |
| Sprache | TypeScript | 5.x | Type Safety durchgehend |
| Bundler | Turbopack | (via Next.js) | Ersetzt Webpack, deutlich schneller |
| Datenbank | SQLite | via Prisma | Lokal, portable, kein Server nötig |
| ORM | Prisma | 7.5.0 | Schema-first, typsichere Queries |
| Styling | Tailwind CSS | v4 | Utility-first, kein CSS-in-JS |
| UI-Komponenten | Radix UI | v2 | Headless, zugänglich, 15 Packages |
| Charts | Recharts | 3.8.0 | SVG-basierte Diagramme |
| State | Zustand | 5.0.12 | Leichtgewichtig, für globalen UI-State |
| Data Fetching | TanStack Query | 5.95.2 | Server-State, Caching, Refetch |
| Marktdaten | yahoo-finance2 | 3.14.0 | Yahoo Finance API (inoffiziell) |
| Auth/JWT | jose | 6.2.2 | Edge-kompatible JWT-Bibliothek |
| Passwörter | bcryptjs | 3.0.3 | Password Hashing (12 Rounds) |
| Validation | Zod | 4.3.6 | Schema-Validation für alle Formulare/APIs |
| Datum | date-fns | 4.1.0 | Date-Utilities |
| Icons | Lucide React | 1.6.0 | SVG Icons |

### Programmiersprachen

| Sprache | Wo | Anteil |
|---------|----|--------|
| **TypeScript** | webapp/ – alles | ~95% |
| **SQL** (via Prisma) | Datenbankabfragen | implizit |
| **Python** | backend/ (Referenz, nicht aktiv) | ~5% |
| HTML/CSS | prototype/ (nicht aktiv) | Legacy |

---

## 4. Architektur der webapp/

### Grundprinzip: Next.js App Router

```
Browser
  │
  ├── Server Components  →  lesen direkt aus Prisma/SQLite
  │                         (kein API-Hop nötig)
  │
  ├── Client Components  →  holen Live-Preise via /api/yahoo/*
  │                         (React Query, 30s Refresh)
  │
  └── Server Actions     →  Mutations (Create/Update/Delete)
                            Typsichere RPC-Aufrufe vom Client
```

### Datenfluss

```
Yahoo Finance API
      │
      ▼
/api/yahoo/quote       (Next.js Route Handler)
      │
      ▼
useLivePrices Hook     (React Query, 30s interval)
      │
      ▼
HoldingsTable.tsx      (Client Component)
      │
      ▼
gain = qty × livePrice − bookValue    ← IMMER Live-Preis, nie DB-Cache
```

### Ordnerstruktur (webapp/src/)

```
src/
├── app/
│   ├── (auth)/                   # Login, Register
│   ├── (dashboard)/              # Alle geschützten Seiten
│   │   └── dashboard/
│   │       ├── page.tsx          # Haupt-Dashboard
│   │       ├── holdings/         # Portfolio-Tabelle + Detail
│   │       ├── market/[symbol]/  # Aktien-Analyse
│   │       ├── real-estate/      # Immobilien-Modul
│   │       ├── dividends/        # Dividenden-Prognose
│   │       ├── crypto/           # Krypto-Portfolio
│   │       ├── scenarios/        # Stress-Tests
│   │       ├── transactions/     # Transaktions-Ledger
│   │       ├── import/           # CSV + PDF Import
│   │       ├── cash-debt/        # Cash & Schulden
│   │       └── alerts/           # Preisalarme
│   └── api/
│       ├── yahoo/                # 6 Marktdaten-Routes
│       ├── import/               # 2 Import-Routes (CSV, PDF)
│       └── positions/            # Transaktions-Historie
├── actions/                      # 8 Server Actions (CRUD)
├── components/                   # 55 React-Komponenten
├── hooks/                        # useLivePrices
└── lib/
    ├── data/                     # Prisma-Datenschicht (server-only)
    ├── xirr.ts                   # Geldgewichtete Rendite (Newton-Raphson)
    ├── signals.ts                # 13 technische Indikatoren
    ├── finance/scenarioEngine.ts # Stress-Test-Mathematik
    └── auth.ts                   # Session-Handling
```

---

## 5. Datenbankschema (Prisma / SQLite)

Das Schema ist für **Multi-Tenancy** ausgelegt – jedes Workspace-Objekt kann mehrere Nutzer haben.

### Kern-Modelle

```
User ──┐
       ├── WorkspaceMember ──── Workspace ──┐
Session┘                                    │
                                            ├── Entity (Kontoinhaber)
                                            │     └── Account (Depot/Konto)
                                            │           ├── Position
                                            │           │     ├── TaxLot
                                            │           │     └── Transaction
                                            │           ├── Property
                                            │           │     ├── LeaseContract
                                            │           │     └── CapexItem
                                            │           └── LoanDetails
                                            │
                                            ├── Instrument (Wertpapier-Stammdaten)
                                            ├── PricePoint (Kurshistorie)
                                            ├── Valuation (Bewertungshistorie)
                                            ├── ImportJob / ImportRawRow
                                            ├── ForecastAssumption
                                            ├── Scenario (Stress-Test)
                                            ├── TaxPolicy (Steuerregeln)
                                            ├── Alert
                                            └── AuditEvent
```

### Wichtige Design-Entscheidungen im Schema

| Entscheidung | Begründung |
|-------------|-----------|
| `workspaceId` auf jeder Tabelle | Multi-Tenancy: ein DB für alle User |
| `Decimal`-Felder für Geldbeträge | Floating-Point-Fehler bei Finanzdaten vermeiden |
| `TaxLot`-Modell | FIFO/Steuer-Tracking auf Lot-Ebene |
| `transferMatchId` | Verknüpft Buchungspaare (raus/rein) |
| `AuditEvent` | Vollständige Change-History für Compliance |
| 30 `TransactionType`-Enums | Alle Asset-Klassen abgedeckt inkl. Crypto (Staking, Bridge) |

---

## 6. Authentifizierung

**Custom Session-System** (kein NextAuth/Auth.js):

```
Register/Login
     │
     ▼
bcryptjs (12 rounds) → Passwort-Hash in DB
     │
     ▼
jose → JWT (HS256, 30 Tage)
     │  Payload: { userId, workspaceId, email, name, role }
     │
     ▼
HTTP-only Cookie: "ac_session"
(secure=true in Production, SameSite=lax)
     │
     ▼
getSession() → React.cache() pro Request
```

**Warum nicht NextAuth?**  
→ Einfacher, kein Overhead, volle Kontrolle über Session-Payload, Edge-kompatibel.

---

## 7. Bekannte technische Einschränkungen

| Problem | Ursache | Workaround |
|---------|---------|-----------|
| PDF-Parse funktioniert nur für Text-PDFs | `pdf-parse` und `pdfjs-dist` sind CJS-Packages – Turbopack inkompatibel | Minimaler `zlib`-only Extraktor |
| FX-Kurse hardcoded | Noch keine live ECB-API-Integration | `{ EUR:1.0, USD:0.92, GBP:1.17, CHF:1.06 }` |
| SQLite bei Concurrent Writes | SQLite erlaubt nur 1 Writer gleichzeitig | Kein Problem bei Single-User; PostgreSQL für Multi-User Prod |

---

## 8. Setup & Entwicklung

### Ersteinrichtung

```bash
git clone <repo>
cd business1_assetcompass/webapp
npm install
npx prisma db push          # DB-Schema anlegen
npx prisma db seed          # Demo-Daten laden
npm run dev                 # http://localhost:3000
```

### Demo-Login

```
Email:    demo@assetcompass.app
Passwort: demo1234
```

### Wichtige Befehle

```bash
npm run dev              # Dev-Server (Port 3000, Turbopack)
npm run build            # Production Build
npm run lint             # ESLint
npx tsc --noEmit         # TypeScript prüfen (keine Ausgabe = ok)
npm run db:generate      # Prisma Client neu generieren (nach Schema-Änderung)
npm run db:push          # Schema in DB übernehmen (ohne Migration)
npm run db:migrate       # Schema mit Migration übernehmen (für Production)
npm run db:seed          # Demo-Daten
npm run db:studio        # Prisma Studio GUI (http://localhost:5555)
```

### Goldene Regeln

1. Kein `require()` für externe CJS-Packages → Turbopack bricht ab
2. Kein Prisma in Client Components → nur in `lib/data/*.ts` (server-only)
3. `gain` immer aus Live-Preis berechnen, nie `position.currentPrice` aus DB
4. Nach Schema-Änderungen: `db:generate` + `db:push` ausführen

---

## 9. Skalierungsplan: Vom Prototyp zum produktionsreifen System

### Aktueller Zustand (MVP)

```
Einzelner User / Familie
├── SQLite (eine Datei auf dem Server)
├── Next.js Monolith auf einem Server/Vercel
├── Yahoo Finance (inoffiziell, rate-limited)
├── Hardcoded FX-Kurse
└── Kein CI/CD für die webapp
```

### Stufe 1: Production-Ready (1-3 Monate)

**Ziel:** Stabiler Betrieb für 10–100 User

```
Änderungen:
├── DB: SQLite → PostgreSQL (Supabase, Neon, Railway)
│         Prisma-Adapter tauschen: @prisma/adapter-pg
│         Keine Schema-Änderungen nötig
│
├── Deployment: Vercel (naheliegend für Next.js)
│         oder Docker + VPS (mehr Kontrolle)
│
├── Auth: AUTH_SECRET als echtes Env-Secret setzen
│
├── FX-Kurse: ECB XML-API (kostenlos, täglich)
│         oder Frankfurter.app (kostenlos)
│
└── CI/CD: GitHub Actions → Test + Build + Deploy
         auf jedes Push zu main
```

**Aufwand:** ~2 Wochen für einen Engineer

---

### Stufe 2: Multi-Tenant SaaS (3-6 Monate)

**Ziel:** Öffentliches Produkt, beliebig viele Workspaces

```
Neue Features:
├── Billing/Subscription: Stripe
│         Workspace-Quotas (max. Positionen, Import-Limits)
│
├── Marktdaten: Yahoo Finance → offizielle API
│         (alphavantage, polygon.io, finnhub)
│         Caching in Redis (Upstash)
│
├── Background Jobs: Cron für tägliche Kurs-Snapshots
│         Vercel Cron, trigger.dev oder inngest
│
├── File Storage: Dokumente + Import-Files
│         AWS S3 oder Cloudflare R2 (billiger)
│
├── Email: Transactional E-Mails (Alarme, Reports)
│         Resend oder Postmark
│
└── Rate Limiting: API-Routes absichern
         Upstash Redis + @upstash/ratelimit
```

**Architektur:**
```
Browser
  │
  ▼
Vercel Edge Network
  │
  ├── Next.js App (Vercel Functions)
  │     ├── Server Components → Neon PostgreSQL
  │     ├── API Routes → Redis Cache (Yahoo Finance)
  │     └── Server Actions → Mutations
  │
  ├── Background Jobs (trigger.dev)
  │     ├── Daily price snapshots
  │     └── Weekly portfolio reports per E-Mail
  │
  └── Storage
        ├── Neon PostgreSQL (transactional data)
        ├── Redis (price cache, rate limiting)
        └── S3/R2 (documents, CSVs)
```

---

### Stufe 3: Skalierbare Microservices (6-18 Monate)

**Ziel:** 1.000+ aktive Workspaces, Enterprise-Features

```
Architektur-Shift:
├── Market Data Service (eigener Service)
│         Aggregiert mehrere Quellen
│         WebSocket für Real-Time Quotes
│         Dedicated Redis Cluster für Price Cache
│
├── Import Processing Service
│         Async Queue (BullMQ oder Inngest)
│         OCR für gescannte PDFs (AWS Textract)
│         Webhook-Callbacks für Broker-APIs
│
├── Analytics/Reporting Service
│         Materialisierte Views für Performance-Metriken
│         Snapshot-basierte XIRR-Berechnung (nicht on-the-fly)
│         Export: PDF-Reports, Excel
│
├── Auth: Auth0 oder Clerk (SSO, MFA)
│
└── Observability: Sentry, Datadog oder Grafana
```

**Datenbankstrategie:**
```
PostgreSQL (OLTP)          TimescaleDB oder ClickHouse (OLAP)
├── Users/Sessions         ├── PricePoints (Milliarden Rows)
├── Positions              ├── Performance-Zeitreihen
├── Transactions           └── Aggregations für Charts
└── Real Estate
```

---

### Zusammenfassung: Migrations-Pfad

```
Jetzt (MVP)
   │
   │  • SQLite → PostgreSQL (Prisma-Adapter)
   │  • Echte Env-Secrets
   │  • Vercel Deployment
   │
   ▼
Stufe 1: Production-Ready
   │
   │  • Stripe Billing
   │  • Redis Cache für Marktdaten
   │  • Background Jobs
   │  • S3 File Storage
   │
   ▼
Stufe 2: SaaS
   │
   │  • Market Data Service
   │  • Async Import Queue
   │  • OLAP für Analytics
   │  • SSO / Enterprise Auth
   │
   ▼
Stufe 3: Enterprise
```

**Das Schöne:** Das Prisma-Schema ist von Anfang an für Multi-Tenancy ausgelegt (`workspaceId` überall). Der Wechsel von SQLite zu PostgreSQL erfordert keine Schema-Änderungen – nur den Prisma-Adapter tauschen.

---

## 10. Technologie-Alternativen (bewusst nicht gewählt)

| Alternative | Warum nicht gewählt |
|------------|-------------------|
| NextAuth.js | Overkill für Custom Session-Bedarf; kein OAuth-Provider nötig |
| Webpack | Turbopack ist 5-10× schneller für Dev |
| Prisma Migrations statt `db push` | `db push` genug für lokale Entwicklung; Migrations für Production |
| GraphQL | Overhead für ein Team; Server Actions + REST reicht |
| Redux | Zustand ist kleiner, einfacher für den Use Case |
| Shadcn/ui | Radix UI direkt gibt mehr Tailwind-Kontrolle |
| MongoDB | Relationale Daten (Transaktionen, Tax Lots) brauchen SQL |
| Separate Frontend/Backend | Monolith einfacher, Next.js reicht für die Skalierung |
