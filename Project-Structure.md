# Project Structure

This document explains the directory layout of **Nexus Ultra Builder** and the purpose of each major folder.

---

# Repository Layout

```text
nexus-ultra-builder/
│
├── apps/
├── packages/
├── components/
├── templates/
├── agents/
├── services/
├── api/
├── database/
├── lib/
├── hooks/
├── types/
├── utils/
├── config/
├── public/
├── styles/
├── docs/
├── scripts/
├── tests/
├── .github/
├── .env.example
├── package.json
├── tsconfig.json
├── next.config.ts
├── README.md
└── LICENSE
```

---

# Folder Overview

## apps/

Contains all applications in the monorepo.

Examples:

- Web Dashboard
- Admin Panel
- Documentation
- API Server

---

## packages/

Reusable shared packages.

Examples:

- UI Components
- SDK
- Shared Utilities
- Configuration

---

## components/

Reusable React components.

Examples:

- Buttons
- Cards
- Forms
- Tables
- Navigation
- Dialogs
- Charts

---

## templates/

Project templates used by the AI Builder.

Examples:

- SaaS
- Landing Page
- Portfolio
- CRM
- Blog
- E-commerce
- Dashboard
- API Starter

---

## agents/

AI agents responsible for specialized tasks.

Examples:

- Code Agent
- UI Agent
- API Agent
- Database Agent
- Documentation Agent
- Testing Agent
- Deployment Agent

---

## services/

Business logic and external integrations.

Examples:

- Authentication
- AI Providers
- Email
- Storage
- Payments
- Notifications

---

## api/

API routes and backend endpoints.

Examples:

- Authentication APIs
- AI APIs
- Project APIs
- User APIs
- File APIs

---

## database/

Database-related files.

Examples:

- Schema
- Migrations
- Seed Data
- Models

---

## lib/

Core libraries and helper modules.

Examples:

- Database Client
- AI Client
- Logger
- Cache
- Validators

---

## hooks/

Reusable React hooks.

Examples:

- useAuth
- useTheme
- useProjects
- useAI
- useNotifications

---

## types/

Shared TypeScript types.

Examples:

- User
- Project
- Template
- API
- Database

---

## utils/

Utility functions.

Examples:

- Date Formatting
- File Helpers
- String Utilities
- Validators

---

## config/

Project configuration.

Examples:

- Environment
- Routes
- Feature Flags
- Constants

---

## public/

Static assets.

Examples:

- Images
- Icons
- Fonts
- Logos

---

## styles/

Global styles and design tokens.

Examples:

- Global CSS
- Tailwind
- Themes
- Typography

---

## docs/

Project documentation and GitHub Wiki source.

---

## scripts/

Automation scripts.

Examples:

- Build
- Setup
- Database
- Deployment

---

## tests/

Automated testing.

Examples:

- Unit Tests
- Integration Tests
- End-to-End Tests

---

## .github/

GitHub-specific configuration.

Examples:

- GitHub Actions
- Issue Templates
- Pull Request Templates
- Dependabot

---

# Configuration Files

| File | Purpose |
|-------|---------|
| `.env.example` | Environment variable template |
| `package.json` | Project metadata and dependencies |
| `tsconfig.json` | TypeScript configuration |
| `next.config.ts` | Next.js configuration |
| `README.md` | Project documentation |
| `LICENSE` | Open-source license |

---

# Architecture Principles

- Modular design
- Reusable components
- Feature-based organization
- Clear separation of concerns
- AI-first architecture
- Cloud-native deployment
- Scalable monorepo structure

---

# Next Steps

Continue with:

- [[AI Builder]]
- [[Website Builder]]
- [[App Builder]]
- [[API Builder]]
- [[Database Builder]]
- [[Deployment]]
- [[Security]]