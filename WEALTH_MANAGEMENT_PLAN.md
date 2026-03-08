# WealthOS — Vermögensverwaltungs-Website
## Vollständiger Implementierungsplan

> Apple-inspiriertes Design · Next.js 14 · TypeScript · Framer Motion · PostgreSQL

---

## Mindmap Übersicht

```
🏦 WealthOS
│
├── 🔐 AUTH (Nicht eingeloggt)
│   ├── / ............... Landing Page (Hero + Features + CTA)
│   ├── /login .......... Anmeldung (Email/Passwort + Google OAuth)
│   ├── /register ....... Registrierung
│   ├── /about .......... Über uns
│   └── /pricing ........ Preispläne
│
├── 🪄 ONBOARDING (nach Registrierung)
│   ├── Schritt 1 ....... Persönliche Daten (Name, Wohnort, Gehalt)
│   ├── Schritt 2 ....... Arbeitgeber (Suche + Google Verifikation → ✅)
│   ├── Schritt 3 ....... Vermögenswerte (Konten, Aktien, Immobilien, Krypto)
│   ├── Schritt 4 ....... Verbindlichkeiten (Kredite, Schulden)
│   ├── Schritt 5 ....... Ziele setzen (Rente, Haus, Notgroschen...)
│   └── Schritt 6 ....... Risikoprofil (5 Fragen → Konservativ/Moderat/Aggressiv)
│
└── 📊 DASHBOARD (eingeloggt)
    ├── /dashboard ............. Hauptübersicht (Nettovermögen, Quickstats)
    ├── /dashboard/portfolio ... Portfolio-Analyse + Charts
    ├── /dashboard/goals ....... Ziele & Meilensteine
    ├── /dashboard/insights .... KI-Empfehlungen
    ├── /dashboard/transactions  Transaktionshistorie
    └── /profile ............... Einstellungen, Arbeitgeber, Finanzdaten
```

---

## 1. Seitenarchitektur

### Öffentliche Routen

| Route | Beschreibung |
|---|---|
| `/` | Landing Page — Hero, Features, Testimonials, CTA |
| `/login` | Anmeldung |
| `/register` | Registrierung |
| `/about` | Produktinformation |
| `/pricing` | Abonnement-Pläne |

### Geschützte Routen (nach Login)

| Route | Beschreibung |
|---|---|
| `/dashboard` | Haupt-Dashboard mit Nettovermögen-Übersicht |
| `/dashboard/portfolio` | Portfolio-Aufschlüsselung und Analytik |
| `/dashboard/goals` | Zieltracking und Meilensteine |
| `/dashboard/insights` | KI-gestützte Empfehlungen |
| `/dashboard/transactions` | Transaktionshistorie |
| `/onboarding` | Multi-Step-Wizard für neues Konto |
| `/onboarding/employer` | Arbeitgeber-Verifikationsschritt |
| `/onboarding/financials` | Gehalt, Vermögenswerte, Verbindlichkeiten |
| `/onboarding/goals` | Ziele definieren |
| `/profile` | Kontoeinstellungen |

---

## 2. Datenbankschema (Prisma + PostgreSQL)

### Kernmodelle

```prisma
model User {
  id                 String           @id @default(cuid())
  email              String           @unique
  emailVerified      DateTime?
  name               String?
  image              String?
  passwordHash       String?
  onboardingComplete Boolean          @default(false)
  subscriptionTier   SubscriptionTier @default(FREE)
  createdAt          DateTime         @default(now())
  updatedAt          DateTime         @updatedAt

  financialProfile   FinancialProfile?
  employments        Employment[]
  goals              Goal[]
  assets             Asset[]
  liabilities        Liability[]
}

model FinancialProfile {
  id                String    @id @default(cuid())
  userId            String    @unique
  annualSalary      Decimal?
  currency          String    @default("EUR")
  country           String?
  state             String?
  city              String?
  riskTolerance     RiskLevel @default(MODERATE)
  investmentHorizon Int?      -- in Jahren
}

model Employer {
  id                 String             @id @default(cuid())
  name               String
  domain             String?            @unique
  industry           String?
  logoUrl            String?
  verificationStatus VerificationStatus @default(PENDING)
  verifiedAt         DateTime?
  verificationSource String?
}

model Employment {
  id          String    @id @default(cuid())
  userId      String
  employerId  String
  title       String?
  startDate   DateTime?
  isCurrent   Boolean   @default(true)
}

model Asset {
  id          String        @id @default(cuid())
  userId      String
  name        String
  category    AssetCategory
  value       Decimal
  currency    String        @default("EUR")
  institution String?
  ticker      String?
}

model Liability {
  id             String            @id @default(cuid())
  userId         String
  name           String
  category       LiabilityCategory
  balance        Decimal
  interestRate   Decimal?
  minimumPayment Decimal?
}

model Goal {
  id            String       @id @default(cuid())
  userId        String
  name          String
  category      GoalCategory
  targetAmount  Decimal
  currentAmount Decimal      @default(0)
  targetDate    DateTime?
  priority      Int          @default(1)
  status        GoalStatus   @default(ACTIVE)
  milestones    Milestone[]
}

// Enums
enum VerificationStatus { PENDING VERIFIED REJECTED MANUAL_REVIEW }
enum RiskLevel          { CONSERVATIVE MODERATE AGGRESSIVE }
enum SubscriptionTier   { FREE PLUS PREMIUM }
enum GoalStatus         { ACTIVE COMPLETED PAUSED CANCELLED }
enum GoalCategory       { RETIREMENT HOME EDUCATION TRAVEL EMERGENCY INVESTMENT OTHER }
enum AssetCategory      { CASH STOCKS BONDS REAL_ESTATE CRYPTO RETIREMENT_ACCOUNT OTHER }
enum LiabilityCategory  { MORTGAGE STUDENT_LOAN AUTO_LOAN CREDIT_CARD PERSONAL_LOAN OTHER }
```

---

## 3. Design System (Apple-Style)

### Farben

```css
/* Light Mode */
--background:     #ffffff
--surface:        #f5f5f7       /* Apple Hellgrau */
--primary:        #0071e3       /* Apple Blau */
--text-primary:   #1d1d1f
--text-secondary: #6e6e73
--glass-bg:       rgba(255,255,255,0.72)

/* Dark Mode */
--background:     #000000
--surface:        #1c1c1e
--primary:        #2997ff
--text-primary:   #f5f5f7
--glass-bg:       rgba(28,28,30,0.72)
```

### Glassmorphism (Kern-Design-Prinzip)

```css
.glass {
  background: var(--glass-bg);
  backdrop-filter: blur(20px) saturate(180%);
  border: 1px solid var(--glass-border);
  border-radius: 18px;
}
```

### Animationen (Framer Motion)

```typescript
// Karten erscheinen von unten
export const fadeUp = {
  initial: { opacity: 0, y: 24 },
  animate: { opacity: 1, y: 0 },
  transition: { duration: 0.5, ease: [0.22, 1, 0.36, 1] }
}

// Gestaffelte Listen (Stagger)
export const staggerContainer = {
  animate: { transition: { staggerChildren: 0.08 } }
}

// Modal / Card Einblenden
export const scaleIn = {
  initial: { scale: 0.95, opacity: 0 },
  animate: { scale: 1, opacity: 1 },
  transition: { duration: 0.35, ease: [0.22, 1, 0.36, 1] }
}
```

---

## 4. Feature-Beschreibung

### 4.1 Authentication

- **Landing Page:** Vollbild-Hero mit animiertem Hintergrund-Gradient (CSS Keyframes)
- **Login Card:** Glassmorphism, E-Mail + Passwort, „Mit Google anmelden"-Button
- **Register Card:** Name, E-Mail, Passwort mit Stärke-Indikator, Wechsel-Animation zwischen Login/Register
- **Verhalten:** Nach Login → Dashboard; nach Registrierung → Onboarding; unvollständiges Onboarding → Weiterleitung

### 4.2 Arbeitgeber-Verifikation ✅

**Ablauf:**
1. Nutzer tippt Arbeitgebernamen → Typeahead-Suche in DB
2. Kein Treffer → neuer `Employer`-Eintrag mit Status `PENDING`
3. Background-Job ruft externe APIs:
   - **Google Knowledge Graph API** → bestätigt "Organization"-Typ
   - **Clearbit Company API** → holt Logo, Domain, Branche
4. Bestätigt → Status `VERIFIED`, blauer Haken ✅ erscheint überall
5. Nicht bestätigt → Status `MANUAL_REVIEW`, gelbes Warnsymbol

**Badge-Zustände:**
| Status | Icon | Farbe |
|---|---|---|
| VERIFIED | ✅ Ausgefüllter Haken-Kreis | Blau (#0071e3) |
| PENDING | 🕐 Uhr-Symbol | Grau |
| MANUAL_REVIEW | ⚠️ Warnung | Gelb |

### 4.3 Finanzielles Profil (Onboarding-Wizard)

**Schritte mit animierten Übergängen:**

| Schritt | Inhalt |
|---|---|
| 1 | Wohnort (Land → Bundesland → Stadt), Jahresgehalt + Währung |
| 2 | Arbeitgeber-Suche + Berufsbezeichnung |
| 3 | Vermögenswerte: Bargeld, Aktien, ETFs, Immobilien, Krypto, Altersvorsorge |
| 4 | Verbindlichkeiten: Hypothek, Studentenkredit, Autokredit, Kreditkarte |
| 5 | Ziele: Vorlage wählen (Rente, Haus, Notgroschen, Bildung, Custom) |
| 6 | Risikoprofil: 5 Fragen → Konservativ / Moderat / Aggressiv |

Fortschritt wird nach jedem Schritt in DB gespeichert → Nutzer kann jederzeit pausieren.

### 4.4 Dashboard

**Nettovermögen-Hero-Karte (volle Breite):**
- Große animierte Zahl (Counter-Animation beim Laden)
- Aufschlüsselung: Gesamtvermögen vs. Gesamtschulden
- Wochen/Monats/Jahresveränderung mit farbiger Prozentangabe
- Sparkline-Chart der letzten 12 Monate

**Quickstats-Reihe (4 Karten):**
- Monatliche Sparquote
- Portfolio-Rendite (YTD)
- Schulden-Einkommens-Verhältnis
- Notgroschen-Status (abgedeckte Monate)

**Portfolio-Übersicht:**
- Area-Chart: Nettovermögen über Zeit (1M / 3M / 6M / 1J / Alle)
- Donut-Chart: Asset-Allokation nach Kategorie

**Ziele-Raster:**
- Karte pro Ziel mit kreisförmigem Fortschrittsring (SVG animated)
- Verbleibende-Tage-Badge
- Schnell-Einzahlungs-Button

**KI-Insights-Panel:**
- 3–5 Empfehlungen (regelbasiert)
- z.B. „Sparrate erhöhen", „Depot umschichten", „Schulden schneller abbauen"

### 4.5 Portfolio-Seite

- Vollständige Holdings-Liste (sortierbar: Name, Wert, Anteil %, Veränderung)
- Performance-Chart mit Benchmark-Vergleich
- Sektor-Aufschlüsselung
- Inline Hinzufügen / Bearbeiten / Löschen von Assets

### 4.6 Ziele-Seite

- Kanban-Style: AKTIV / ABGESCHLOSSEN / PAUSIERT
- Jede Karte expandiert zu Meilenstein-Timeline
- Monatlicher Beitragsrechner
- „Was wäre wenn"-Projektion: Schieberegler für monatliche Rate → neues Zieldatum

---

## 5. Komponenten-Struktur

```
src/
  app/                          Next.js App Router
    (auth)/login/page.tsx
    (auth)/register/page.tsx
    (marketing)/page.tsx        Landing Page
    (app)/dashboard/page.tsx
    (app)/dashboard/portfolio/page.tsx
    (app)/dashboard/goals/page.tsx
    (app)/onboarding/page.tsx
    api/...

  components/
    ui/                         Design System Primitives
      Button.tsx
      Card.tsx
      GlassCard.tsx             ← Kern-Komponente (alle Karten basieren darauf)
      Input.tsx
      Modal.tsx
      Badge.tsx
      ProgressBar.tsx
      Combobox.tsx

    auth/
      LoginForm.tsx
      RegisterForm.tsx
      OAuthButtons.tsx

    onboarding/
      StepIndicator.tsx
      EmployerSearch.tsx
      EmployerVerificationBadge.tsx
      FinancialForm.tsx

    dashboard/
      NetWorthCard.tsx
      PortfolioChart.tsx
      AssetAllocationDonut.tsx
      GoalCard.tsx
      InsightCard.tsx
      QuickStats.tsx

    charts/
      LineChart.tsx             ← Recharts + Framer Motion
      DonutChart.tsx
      AreaChart.tsx

  lib/
    auth.ts                     NextAuth Konfiguration
    prisma.ts                   Prisma Client
    employer-verification.ts    Google KG + Clearbit Logik ← KRITISCH
    wealth-calculations.ts      Nettovermögen, Allokation, Sparquote
    insights-engine.ts          Regelbasierte Empfehlungen
    validators.ts               Zod Schemas

  hooks/
    useNetWorth.ts
    usePortfolio.ts
    useGoals.ts
    useEmployer.ts
```

---

## 6. API-Endpunkte

```
# Auth
POST /api/auth/[...nextauth]

# Nutzer
GET  PUT  /api/users/profile

# Arbeitgeber
GET       /api/employers?q=<suche>
POST      /api/employers
POST      /api/employers/verify
PUT       /api/employers/[id]

# Finanzprofil
GET  POST PUT  /api/financial-profile

# Vermögenswerte
GET  POST      /api/assets
PUT  DELETE    /api/assets/[id]

# Verbindlichkeiten
GET  POST      /api/liabilities
PUT  DELETE    /api/liabilities/[id]

# Ziele
GET  POST      /api/goals
PUT  DELETE    /api/goals/[id]
POST           /api/goals/[id]/milestones

# Portfolio & Analyse
GET  /api/portfolio
GET  /api/portfolio/analytics?period=1Y

# Insights
GET  /api/insights
```

---

## 7. Tech-Stack

| Bereich | Technologie |
|---|---|
| Framework | Next.js 14+ (App Router) |
| Sprache | TypeScript |
| Styling | Tailwind CSS + Custom CSS Variables |
| Animationen | Framer Motion |
| Auth | NextAuth.js (Credentials + Google OAuth) |
| Datenbank | PostgreSQL (Neon / Supabase / Railway) |
| ORM | Prisma |
| Charts | Recharts (wrapped mit Framer Motion) |
| Validierung | Zod |
| Employer API | Google Knowledge Graph + Clearbit |
| Deployment | Vercel |

---

## 8. Drittanbieter-Integrationen

| Integration | Zweck | API-Key nötig |
|---|---|---|
| Google OAuth 2.0 | Social Login | Ja |
| Google Knowledge Graph API | Arbeitgeber-Verifikation (Entity-Typ) | Ja |
| Clearbit Company API | Logo, Domain, Branche für Arbeitgeber | Ja |
| Recharts | Chart-Rendering | Nein (npm) |
| bcryptjs | Passwort-Hashing | Nein (npm) |
| Neon / Supabase | Hosted PostgreSQL | Ja |
| Vercel | Deployment | Ja |

---

## 9. Umgebungsvariablen

```env
# Datenbank
DATABASE_URL=

# NextAuth
NEXTAUTH_SECRET=
NEXTAUTH_URL=

# Google OAuth
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=

# Google Knowledge Graph
GOOGLE_KG_API_KEY=

# Clearbit
CLEARBIT_API_KEY=

# App
NEXT_PUBLIC_APP_URL=
NODE_ENV=
```

---

## 10. Implementierungsreihenfolge

### Phase 1 — Fundament (Woche 1–2)
1. Next.js 14 Projekt mit TypeScript + Tailwind CSS initialisieren
2. Prisma + PostgreSQL einrichten, Schema anlegen, Migration ausführen
3. NextAuth.js konfigurieren (Credentials + Google)
4. Design-System aufbauen: GlassCard, Button, Input, Badge, Skeleton
5. Navbar, Sidebar, ThemeToggle (Dark/Light Mode)

### Phase 2 — Auth & Onboarding (Woche 2–3)
1. Login/Register-Seiten mit Framer Motion Animationen
2. Onboarding-Wizard (Multi-Step, Fortschritt in DB persistieren)
3. Finanzdaten-Formulare
4. Arbeitgeber-Suche + Verifikations-API

### Phase 3 — Dashboard Kern (Woche 3–4)
1. Portfolio-API (Assets/Liabilities aggregieren)
2. Nettovermögen-Hero-Karte mit animiertem Counter
3. Asset-Allokation Donut-Chart
4. Ziele-Raster mit Fortschrittsringen

### Phase 4 — Erweiterte Features (Woche 4–5)
1. Portfolio-Analytics Zeitreihen-Chart
2. Ziele-Detail mit Meilenstein-Tracker + Projektion
3. Insights-Engine (regelbasiert) + Insights-Seite
4. Transaktionsliste (manuelle Eingabe)

### Phase 5 — Polish & Produktion (Woche 5–6)
1. Mobile-Responsiveness-Audit
2. Loading States, Error Boundaries, Empty States
3. Performance: React Suspense, dynamische Imports
4. Sicherheits-Audit: Rate Limiting, Input-Sanitierung
5. Deployment auf Vercel + PostgreSQL auf Neon

---

## 11. Kritische Dateien (Reihenfolge beachten!)

| Priorität | Datei | Warum kritisch |
|---|---|---|
| 1 | `prisma/schema.prisma` | Alle Features hängen davon ab |
| 2 | `src/lib/auth.ts` | Sichert alle geschützten Routen |
| 3 | `src/components/ui/GlassCard.tsx` | Setzt visuellen Ton der gesamten App |
| 4 | `src/lib/employer-verification.ts` | Kern-Businesslogik für blauen Haken |
| 5 | `src/lib/wealth-calculations.ts` | Nettovermögen, Allokation, Sparquote |

---

*Plan erstellt: 2026-03-08 | Projekt: WealthOS*
