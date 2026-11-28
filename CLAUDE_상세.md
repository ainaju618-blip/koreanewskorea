# koreanews-imsi 지침 상세 — CLAUDE.md 에서 옮김(2026-11-28)

원문 그대로·원래 순서. CLAUDE.md 는 늘 실리므로 200줄 안(공식 권장)으로 두고, 참고 자료는 여기서 필요할 때 읽는다.

## Architecture

### Route Groups

```
src/app/
  (site)/           # Public pages (StitchHeader/StitchFooter layout)
    page.tsx         # Homepage
    region/naju/     # Naju region (3rd tier sample)
    region/jindo/    # Jindo region (3rd tier sample)
    region/[code]/   # Dynamic region routing
    category/        # Category news pages
    news/[id]/       # Article detail
    search/          # Search
  admin/             # Admin dashboard (AdminAuthGuard + AdminSidebar layout)
    bot/             # Scraper management (run, logs, schedule, monitor)
    articles/        # Article CRUD
    settings/        # AI, categories, menus, layouts, hero-slider
    users/           # Members, reporters, roles
  reporter/          # Reporter dashboard (auth protected)
    write/           # Article writing (Tiptap editor)
    articles/        # Reporter's own articles
  author/[slug]/     # Author profile page (by name, not UUID)
  api/               # API routes
  blog/              # Blog system
  cosmos/            # CosmicPulse (Three.js scene)
```

### 3-Tier Region Hierarchy

```
Level 1: National HQ (/) - imsi.koreanewsone.com
Level 2: Metropolitan (17 sido) - /region/{sido} (gwangju in development)
Level 3: Municipal (~226 sigungu) - /region/{sigungu} (naju, jindo active)
```

Each region page can have: news, government briefings, council news, education news, food, travel.

### Database (Migration Context)

The codebase is migrating from Supabase to PostgreSQL + Prisma 7. Legacy Supabase client files still exist:

| Client | File | Status |
|--------|------|--------|
| Browser | `src/lib/supabase.ts` | Legacy (migrating to Prisma) |
| Server | `src/lib/supabase-server.ts` | Legacy (migrating to Prisma) |
| Admin | `src/lib/supabase-admin.ts` | Legacy (migrating to Prisma) |

`src/middleware.ts` currently refreshes Supabase sessions. Will need updating as migration progresses.

### Authentication

**Admin**: JWT-based via `jose` library. Cookie name: `admin_token` (24h expiry). Protected by `withAdminAuth()` wrapper in API routes. Login at `/admin` via password.

**Reporter**: Currently Supabase Auth (email/password). Reporter layout checks auth then verifies against `reporters` table.

**Key files**: `src/lib/admin-auth.ts` (JWT create/verify), `src/middleware.ts` (session refresh)

### API Response Standard

All API routes use standardized responses from `src/lib/api-response.ts`:

```typescript
import { successResponse, handleApiError } from '@/lib/api-response';

export async function GET() {
  try {
    const data = await fetchData();
    return successResponse(data);
  } catch (error) {
    return handleApiError(error, 'context description');
  }
}
```

Available helpers: `successResponse()`, `createdResponse()`, `badRequestResponse()`, `unauthorizedResponse()`, `forbiddenResponse()`, `notFoundResponse()`, `handleApiError()`.

### Bot/Scraper System

The scraper pipeline is managed from the admin UI and executed server-side:

```
Admin UI (/admin/bot/run)
  -> POST /api/bot/run
  -> bot-service.ts: createBotLog() + executeScraper()
  -> Spawns Python process (child_process)
  -> Python scraper -> utils/api_client.py -> POST /api/bot/ingest
  -> Updates bot_logs table with status/results
```

Key files:
- `src/lib/bot-service.ts` - Process management (spawn, kill, timeout 30min)
- `src/lib/scheduler.ts` - Cron scheduler from `site_settings.automation_schedule`
- `scrapers/utils/api_client.py` - Python->API bridge

Active scrapers: `naju`, `naju_council`, `jindo`, `jindo_council`, `gwangju_edu`, `jeonnam_edu`. All others are in `scrapers/_disabled/`.

### Reporter Byline System

`posts.author_name` stores "name position" format (e.g., "name branch_manager"). Queries use `ilike` to match by name prefix. Position codes map to Korean labels via `POSITION_LABELS` in `src/lib/reporter-utils.ts`.

### Key Database Tables

- `posts` / `articles` - News articles (status: draft/pending/published)
- `categories` - DB-managed categories (drives GNB menus)
- `reporters` - Reporter profiles (linked to auth users)
- `bot_logs` - Scraper execution logs (status: running/success/failed/stopped)
- `site_settings` - Site configuration (automation schedule, etc.)
- `region_config` / `region_features` / `menu_config` - Region-specific settings
