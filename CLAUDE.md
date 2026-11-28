# koreanews-imsi

> **Owner**: 고광욱 (호칭: 주인님)
> **Project**: imsi - 코리아NEWS 지역 뉴스 포털 (나주 샘플 모델, 226개 시군구 확장 예정)

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 상세 참조 — 그 일을 할 때 먼저 Read (2026-11-28 200줄 정리)
늘 실리는 이 파일에는 규칙·명령만 둔다. 아래 절은 같은 폴더 `CLAUDE_상세.md` 에 원문 그대로 옮겼다(지운 것 없음) — 그 주제를 다루기 전에 그 절을 읽는다.
- Architecture

## Project Overview

**imsi** - Regional news portal for Korea NEWS, focused on Naju as a sample model for nationwide expansion to 226+ sigungu (municipalities).

- **Framework**: Next.js 15 (App Router) + React 19 + TypeScript
- **Styling**: Tailwind CSS v4 (theme tokens in `src/app/globals.css` `@theme` block)
- **ORM**: Prisma 7 + PostgreSQL 16 (migrating from Supabase)
- **Domain**: https://imsi.koreanewsone.com
- **Port**: 3001 (local dev)
- **Scrapers**: Python + Playwright (4 active regions)

## Infrastructure

| Item | Value |
|------|-------|
| Gitea repo | http://192.168.1.201:3030/admin/imsi |
| Clone | `git clone http://192.168.1.201:3030/admin/imsi.git` |
| Git account | developer / Developer2026 |
| Domain | https://imsi.koreanewsone.com |
| DB name | imsi |
| DB user/pass | imsi / admin1234 |
| DATABASE_URL (server) | `postgresql://imsi:admin1234@localhost:5432/imsi` |
| DATABASE_URL (local) | `postgresql://imsi:admin1234@100.83.86.82:5432/imsi` |
| Server SSH | `ssh ko@112.218.137.84` |
| App path (server) | `/home/ko/apps/imsi/` |

### Deployment

Push to `main` branch triggers auto-deploy within 3 minutes. Manual deploy: run `./deploy.sh` on the server.

### Local DB Access

Install Tailscale, then connect to `100.83.86.82:5432`. Set in `.env.local`:
```
DATABASE_URL=postgresql://imsi:admin1234@100.83.86.82:5432/imsi
```

## Commands

```bash
npm run dev              # Dev server on port 3001
npm run dev:clean        # Clear .next cache, then dev
npm run build            # Production build
npm run start            # Production server on port 3001
npm run lint             # ESLint
npm run clean            # Delete .next directory
npx tsc --noEmit         # Type check (run before deploy)
```

### Prisma

```bash
npx prisma generate      # Generate client after schema change
npx prisma migrate dev   # Create and apply migration
npx prisma migrate deploy # Apply migrations in production
npx prisma studio        # Visual DB browser
```

### Scrapers

```bash
python scrapers/naju/naju_scraper.py            # Run single scraper
python scrapers/jindo/jindo_scraper.py
python scrapers/naju_council/naju_council_scraper.py
python scrapers/jindo_council/jindo_council_scraper.py
```

Scrapers can also be triggered via Admin UI at `/admin/bot/run` or API `POST /api/bot/run`.

## Critical Rules

### Prisma Conventions (P0)

- Field names use **camelCase** (snake_case is not allowed)
- Prisma 7 requires `@prisma/adapter-pg`
- No Korean in code comments or variable names (UTF-8 encoding issues)

### Hot Reload

Next.js hot reloads on file save. Never restart `npm run dev` after code changes. Exceptions requiring restart: `.env.local`, `next.config.ts`, `package.json`.

### No Hardcoding

Categories, regions, menus, and features are DB-driven. Never hardcode these values:

```typescript
// WRONG
const categories = ['government', 'council', 'education'];

// RIGHT
const categories = await getCategories(regionCode);
```

- Categories: managed in `categories` table, API `/api/categories?gnb=true`
- Regions: `REGION_CODE_MAP` in `src/lib/reporter-utils.ts`
- Positions: `POSITION_LABELS` in `src/lib/reporter-utils.ts`

## Design System

- **Primary color**: `#A6121D` (Korea NEWS Red), defined in `globals.css` `@theme`
- **Fonts**: Pretendard (body), ChosunilboMyungjo (headlines)
- **Container**: 1400px max-width, 90px header height
- **Icons**: lucide-react
- **Toasts**: sonner (never use `alert()`/`confirm()`)
- **Rich editor**: Tiptap
- **Animations**: framer-motion
- **State fetching**: SWR (client-side)
- **Path alias**: `@/*` maps to `./src/*`

### Admin UI

Admin pages are desktop-first, data-dense. Use tables over cards, 25-50 items/page, compact spacing. See `.claude/rules/admin-ui-rules.md`.

## Conventions

| Item | Language |
|------|----------|
| Documentation (.md) | Korean |
| Code comments | English |
| Variables/functions | English (camelCase) |
| Prisma fields | English (camelCase, NOT snake_case) |
| UI text | Korean |
| Commit messages | English |

No emojis in code files. No Korean in code comments or variable names.

## Git & Deploy

```bash
# Gitea repo
git remote set-url origin http://192.168.1.201:3030/admin/imsi.git
# Credentials: developer / Developer2026

# Deploy: push to main -> auto-deploy in 3 min
git push origin main

# Manual deploy on server
ssh ko@112.218.137.84
cd /home/ko/apps/imsi && ./deploy.sh
```

Always run `npx tsc --noEmit` before pushing.

## Environment Variables

Required in `.env.local`:
- `DATABASE_URL` - PostgreSQL connection string (local: `postgresql://imsi:admin1234@100.83.86.82:5432/imsi`)
- `JWT_SECRET` - Admin JWT signing key

Legacy (still used during migration):
- `NEXT_PUBLIC_SUPABASE_URL` - Supabase URL
- `NEXT_PUBLIC_SUPABASE_ANON_KEY` - Supabase anon key
- `SUPABASE_SERVICE_ROLE_KEY` - Supabase service role key

Optional: `OPENAI_API_KEY`, `GPT_MODEL`, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `BOT_API_URL`, `BOT_API_KEY`

## Reference Documents

| Document | Purpose |
|----------|---------|
| `DEVELOPER-GUIDE.md` | Detailed dev guide (Tailscale, Prisma, troubleshooting) |
| `docs/COMMON-ERRORS-QA.md` | Common error solutions |
| `docs/DESIGN_SYSTEM.md` | Stitch design system |
| `docs/architecture/ADMIN_HUB.md` | Central admin hub design |
| `docs/architecture/DEV_STANDARDS.md` | Standard library patterns |
| `.claude/rules/` | Detailed rules (admin UI, git, workflow, etc.) |
