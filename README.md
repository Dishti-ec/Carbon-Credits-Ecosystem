# CarbonBridge 🌱
### Bridging the Gap Between Ecology and Economy

**CarbonBridge** is a farmer–corporate carbon credit ecosystem designed around India's evolving carbon market. It aims to connect agricultural communities and corporate organizations through a unified digital platform for carbon-credit tracking, farmland management, emissions compliance, and sustainability awareness.

The platform explores how climate action can become an economic opportunity by bringing farmers, agricultural projects, and industries into a connected ecosystem.

Rather than treating carbon credits as an isolated financial instrument, CarbonBridge presents the broader journey — from measuring and reducing emissions to verification, credit management, and participation in the carbon market.

---

## Overview

CarbonBridge is designed around two primary user groups:

**1. Farmers**

Farmers can explore how sustainable agricultural practices contribute to carbon reduction and potential carbon-credit generation. Their workspace is designed to provide visibility into farmland information, project participation, estimated credits, earnings, and portfolio activity.

**2. Corporate Organizations**

Companies can explore their carbon-credit activities, monitor emissions and compliance indicators, review credit transactions, and understand their position within the carbon market.

The platform brings these two perspectives together through shared ecosystem features, geographical visualization, and educational resources.

---

## Core Features

### 1. Interactive Landing Page

The public-facing landing page introduces the Indian Carbon Market and the concept of carbon-credit trading.

It presents:
- An introduction to the carbon-credit ecosystem.
- An explanation of how carbon credits work.
- The four-stage carbon-credit cycle: Measure, Reduce, Verify, and Issue & Trade.
- Platform features and ecosystem information.
- Information about the project and its vision.
- Navigation to authentication and the application dashboard.

### 2. Role-Based Authentication

CarbonBridge provides separate registration and login experiences for farmers and corporate users.

Authentication is integrated with Supabase Auth, while user profiles and roles are managed through the application's user context and Supabase database.

The application uses protected routes to control access to authenticated sections and role-specific functionality.

### 3. Dashboard

The dashboard acts as the central overview of the ecosystem.

It brings together key indicators and visual summaries related to:
- Carbon credits and transactions.
- Agricultural and industrial participation.
- Emissions and sustainability metrics.
- Ecosystem activity.
- Overall platform performance.

### 4. Farmer Portfolio

The farmer workspace focuses on agricultural participation in the carbon-credit ecosystem.

It includes:
- Carbon credits earned, sold, available, and locked.
- Earnings and portfolio summaries.
- Carbon-reduction and credit-generation trends.
- Agricultural project information.
- Credit transaction history.
- Verification and payment status indicators.
- Farm profile and sustainable agricultural practices.

### 5. Farmland Management

The Farmlands module provides a space to register and explore agricultural land information.

It supports:
- Farmer and farmland details.
- Land area and crop information.
- Estimated carbon-credit information.
- Geographical location.
- Farmland registration through the application.

Farmland information contributes to the agricultural side of the broader ecosystem.

### 6. Corporate Directory

The Companies module presents registered corporate entities and their associated sectors and compliance statuses.

It provides a consolidated view of corporate participation in the ecosystem.

### 7. Carbon Credit Management

The Carbon Credits module focuses on tracking, managing, and verifying Carbon Credit Certificates (CCCs).

It includes:
- Carbon-credit information and status tracking.
- Credit management views.
- Credit verification checker interface.
- CCC identification and registry verification workflow.

### 8. Corporate Compliance

The Compliance Dashboard is designed to help corporate organizations monitor their regulatory and emissions-related activities.

It includes:
- Compliance score and overview indicators.
- Emissions monitoring charts.
- Carbon-credit purchase and retirement trends.
- Credit transaction ledger.
- Compliance documentation.
- Audit information and findings.
- Regulatory deadlines and submission tracking.

### 9. Geographical Map

The Map View provides a geographical representation of the ecosystem.

Using interactive maps, it presents agricultural and industrial locations, including farms, industrial facilities, and FPO networks.

Users can explore geographical activity through location markers, categories, and map layers.

### 10. Education Hub

The Education Hub provides learning resources for both farmers and corporate participants.

It includes separate learning paths, course roadmaps, chapters, quizzes, and learning-progress interfaces.

The objective is to make carbon markets, sustainability, and related concepts more accessible to different participants.

### 11. Alerts and Notifications

The Alerts module provides a centralized view of important ecosystem updates.

It includes notification categories for:
- Critical updates.
- Deadlines.
- Inspections.
- General updates.

Alerts also include severity levels, status indicators, and suggested actions to help users identify important activities.

### 12. Account Settings

The Settings section provides account and profile management.

Users can view and update relevant profile information, including their name and organization, and access account-related preferences.

---

## Technology Stack

CarbonBridge is developed using a modern React-based frontend architecture.

| Technology | Purpose |
|---|---|
| React 18 | Component-based user interface |
| TypeScript | Type safety and maintainable application code |
| Vite | Development server and build tooling |
| Tailwind CSS 4 | Utility-first styling |
| Supabase | Authentication and database integration |
| React Router 7 | Application routing and navigation |
| Recharts | Data visualization and analytical charts |
| Leaflet | Interactive geographical maps |
| React Leaflet | React integration for Leaflet |
| Lucide React | Interface icons |
| Motion | Interface animations and transitions |
| Radix UI | Accessible interface primitives |
| Material UI | Additional interface components |

The application also uses supporting libraries for forms, date handling, interactive components, notifications, and responsive layouts.

---

## Application Architecture

The project follows a component-based structure, separating application routing, reusable interface components, user context, and static assets.

```text
Carbon-Credits-Ecosystem/
│
├── index.html
├── package.json
├── package-lock.json
├── vite.config.ts
│
├── guidelines/
│   └── Guidelines.md
│
└── src/
    │
    ├── app/
    │   ├── App.tsx
    │   ├── routes.tsx
    │   │
    │   ├── context/
    │   │   └── UserProvider.tsx
    │   │
    │   └── components/
    │       ├── LandingPage.tsx
    │       ├── Auth.tsx
    │       ├── Dashboard.tsx
    │       ├── FarmerPortfolio.tsx
    │       ├── Farmlands.tsx
    │       ├── Companies.tsx
    │       ├── CarbonCredits.tsx
    │       ├── Compliance.tsx
    │       ├── MapView.tsx
    │       ├── EducationHub.tsx
    │       ├── Alerts.tsx
    │       ├── Settings.tsx
    │       ├── Layout.tsx
    │       ├── Sidebar.tsx
    │       ├── TopBar.tsx
    │       │
    │       ├── education/
    │       └── ui/
    │
    ├── assets/
    │   └── images/
    │
    ├── lib/
    │   └── supabase.ts
    │
    └── styles/
        └── index.css
```

### Understanding the Structure

- **`src/app/App.tsx`** initializes the application and provides the global user-role context.
- **`src/app/routes.tsx`** defines public routes, authentication routes, protected application routes, and role-specific access.
- **`src/app/context/`** manages shared user information, authentication sessions, and role-related state.
- **`src/app/components/`** contains the individual application modules and reusable interface components.
- **`src/app/components/education/`** contains the learning experience components, including course lists, roadmaps, chapters, quizzes, and certificates.
- **`src/app/components/ui/`** contains reusable interface primitives.
- **`src/lib/supabase.ts`** initializes the Supabase client.
- **`src/assets/images/`** stores the visual resources used throughout the application.
- **`src/styles/`** contains the application's global styling.

---

## Getting Started

### Prerequisites

The development environment requires:

- Node.js
- npm
- A Supabase project for authentication and database-backed functionality.

### Installation

Clone the repository:

```bash
git clone https://github.com/Dishti-ec/Carbon-Credits-Ecosystem.git
```

Navigate to the project directory:

```bash
cd Carbon-Credits-Ecosystem
```

Install the dependencies:

```bash
npm install
```

### Environment Configuration

Create a `.env` file in the project root and configure the Supabase credentials:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

These variables are used by the Supabase client to initialize authentication and database connectivity.

The Supabase project must also have the relevant authentication and database tables configured for the corresponding application features.

Do not commit private credentials or service-role keys to the repository.

### Run the Development Server

```bash
npm run dev
```

Vite starts the local development server and provides a URL in the terminal, typically:

```text
http://localhost:5173
```

Open the provided URL in your browser to explore the application.

### Production Build

To generate the production build:

```bash
npm run build
```

Vite generates the optimized production output in the `dist/` directory.

---

## Data and Implementation Notes

CarbonBridge combines Supabase integration with locally defined demonstration data.

Authentication is handled through Supabase Auth, and selected modules retrieve or update information through Supabase database queries.

Some dashboard metrics, portfolio figures, corporate compliance indicators, notifications, and example records are currently populated using predefined demonstration datasets.

Consequently, displayed sample figures should be understood as illustrative application data rather than verified real-world carbon-credit balances, financial transactions, emissions measurements, or official registry records.

The credit verification interface represents a registry-checking workflow; it should not be interpreted as proof of a live registry integration or independently verified carbon-credit authenticity.

A production deployment would require the appropriate database configuration, verified data sources, registry integrations, validation processes, and security policies.

---

## Project Vision

CarbonBridge explores the intersection of environmental sustainability, agricultural development, and digital financial ecosystems.

Farmers play an important role in sustainable land management and carbon-reduction initiatives, while industries face increasing pressure to measure and manage their environmental impact.

By bringing these participants into one connected platform, CarbonBridge aims to make the carbon-credit ecosystem easier to understand, navigate, and participate in.

**The larger vision is to bridge the gap between ecology and economy — where sustainable practices create measurable environmental value and meaningful economic opportunities.**

---

*CarbonBridge — Connecting Farmers, Corporates, and Climate Action.*
