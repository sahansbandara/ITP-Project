# Project: Yatara Ceylon (ITP-Project)

## ⚠️ MANDATORY AGENT RULES
**On every new session, before writing any code:**
1. Read `.agent/TODO.md` → Last Session section first
2. Read `.agent/MEMORY.md` → avoid past mistakes
3. Read `.agent/BRIEF.md` → know the requirements

**While coding, update `.agent/` files live:**
- Task started/completed → edit `.agent/TODO.md`
- Bug found/fixed → edit `.agent/MEMORY.md` → Mistakes
- Pattern discovered → edit `.agent/MEMORY.md` → Patterns
- Dependency added → edit `.agent/MEMORY.md` → Dependencies
- Session ending → edit `.agent/TODO.md` → Last Session with full handoff

**These updates are not optional. They are part of the task.**

---

## Tech Stack
- Framework: Next.js 14+ (App Router)
- Language: TypeScript
- Styling: Tailwind CSS
- Database: MongoDB Atlas (Mongoose)
- Hosting: Vercel Hobby (custom domain via Namecheap yataraceylon.me)
- Auth: Custom JWT (src/lib/auth.ts, src/lib/rbac.ts)
- Payments: PayHere (Sri Lanka gateway)
- UI Components: shadcn/ui (components.json configured)

## Code Standards
- ES modules only
- No inline styles — Tailwind classes only
- No console.log in production
- Handle all error states (loading, error, empty)
- All colors as CSS custom properties or Tailwind config
- Functions max ~30 lines
- Semantic HTML5
- Use App Router conventions (page.tsx, route.ts, layout.tsx)

## Folder Structure
```
ITP-Project/
├── .agents/
│   └── agent.md         ← Auto-loaded by Antigravity (DO NOT DELETE)
├── .agent/
│   ├── CLAUDE.md        ← This file (project config)
│   ├── TODO.md          ← Tasks + handoff state
│   ├── MEMORY.md        ← Mistakes + patterns + knowledge
│   └── BRIEF.md         ← Requirements + member assignments
├── CLAUDE.md            ← Auto-loaded by Claude Code (points here)
├── src/
│   ├── app/             ← Next.js App Router pages & API routes
│   ├── components/      ← React components (dashboard/, public/, ui/, layout/)
│   ├── lib/             ← Utilities, auth, DB, validation
│   ├── models/          ← Mongoose models
│   └── data/            ← Static data files
├── public/
│   └── images/          ← Static assets
├── docs/                ← Project documentation
├── .env.example         ← Template for env vars (NEVER commit .env)
├── .gitignore
└── package.json
```

## 6-Member Branch Structure
| Branch | Member | SLIIT ID | Module |
|--------|--------|----------|--------|
| feature/account-management | Member 1 | IT21381768 | Account Management + Shared Layout |
| feature/products-content | Member 2 | IT21381218 | Products & Content + Homepage |
| feature/vehicle-fleet | Member 3 | IT21293504 | Vehicle Fleet + UI Components |
| feature/booking-reservation | Member 4 | IT21381768 | Booking & Reservation + Shared Dashboard |
| feature/finance | Member 5 | IT21293504 | Finance + Shared Utils & Styles |
| feature/partner-management | Member 6 | IT21381218 | Partner Management + Remaining Pages |

## Environment Variables (from .env.example)
- MONGODB_URI — MongoDB Atlas connection string
- JWT_SECRET — for auth tokens
- PAYHERE_* — PayHere payment gateway credentials
- NEXT_PUBLIC_* — client-side env vars
