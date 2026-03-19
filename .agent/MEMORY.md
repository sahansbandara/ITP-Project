# Memory

> Agent long-term memory. **READ THIS BEFORE EVERY SESSION.** Update IMMEDIATELY after any mistake, discovery, correction, or new learning.

---

## Mistakes — Never Repeat These

> Format: `[DATE]` What went wrong → Root cause → What to do instead

- [2026-03-19] Agent files were template/placeholder in Yatara-Ceylon repo → Never filled in with real project data → Always fill agent files with REAL project info immediately during setup

---

## Patterns That Work

> Solutions and approaches that proved reliable.

- **Branch isolation**: Each of 6 members works in isolated feature branch — prevents merge conflicts
- **Shared files go to main first**: Config files (package.json, tsconfig, tailwind.config, etc.) pushed to main before branches are created so all branches inherit them
- **One owner per shared file**: On Day 4, shared files like globals.css, layout.tsx, package.json have ONE assigned owner to avoid conflicts
- **Small commits**: Use small, reviewable commits instead of one massive push at the end of each day
- **Non-fast-forward merges**: When merging branches to main (Day 5), use `git merge --no-ff` to preserve branch history

---

## Project Knowledge

> Things specific to THIS project that an agent needs to know.

- **Repo**: https://github.com/sahansbandara/ITP-Project
- **Original dev repo**: Yatara-Ceylon (same codebase, different repo for ITP submission)
- **6 members, 6 branches** — see BRIEF.md for exact assignments
- **Tech**: Next.js 14+ App Router, TypeScript, Tailwind CSS, MongoDB Atlas, PayHere payments
- **Domain**: yataraceylon.me (Namecheap via GitHub Student Pack, free 1 year)
- **Hosting**: Vercel Hobby tier
- **Database**: MongoDB Atlas (with $50 student credit)
- **Payment Gateway**: PayHere (Sri Lanka)
- **Push plan**: 5-day schedule documented in `yatara_ceylon_student_pack_push_plan_clean.pdf`

---

## Dependencies & Versions

> Track every dependency. See package.json for full list.

- next@14.x — framework
- react@18.x — UI
- typescript@5.x — type safety
- tailwindcss@3.x — styling
- mongoose — MongoDB ODM
- shadcn/ui — component library (components.json configured)
- jest — testing

---

## Architecture Decisions

> Key decisions and WHY they were made.

- **Separate repo for ITP**: Original Yatara-Ceylon repo used for development; ITP-Project repo for university submission with clean branch history showing individual contributions
- **6 feature branches**: Each member pushes to their own branch so individual contributions are clearly visible for grading
- **Shared files on main first**: Root configs pushed to main before creating branches so everyone starts from the same base
- **No src/ files on main initially**: Members push their own assigned files to their branches — main only gets merged code on Day 5

---

## Environment & Commands

- Dev server: `npm run dev`
- Build: `npm run build`
- Lint: `npm run lint`
- Test: `npm test`
- Install deps: `npm install`

---

## Client / User Preferences

- User (Sahan) manages the main repo and does merges
- Each member pushes ONLY their assigned files to their branch
- Agent files must be updated every session for long-term memory
- Use the PDF push plan as the source of truth for file assignments
