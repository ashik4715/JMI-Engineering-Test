# Wind4Life — Candidate Exercise Guide

## Table of Contents

1. [Codebase Overview](#codebase-overview)
2. [Part 1 — Export Feature: Step-by-Step Guide](#part-1--export-feature-step-by-step-guide)
3. [Part 2 — Codebase Audit & Analysis (Interview Prep)](#part-2--codebase-audit--analysis-interview-prep)
4. [Interview Preparation Checklist](#interview-preparation-checklist)

---

## Codebase Overview

### Stack

| Layer         | Technology                               |
| ------------- | ---------------------------------------- |
| Framework     | Laravel 11                               |
| API Auth      | Laravel Sanctum (personal access tokens) |
| Database      | PostgreSQL (via Laravel Sail / Docker)   |
| Cache         | Redis                                    |
| Testing       | Pest v3 (PHPUnit under the hood)         |
| Orchestration | Laravel Sail + Docker                    |

### Directory Structure (key areas)

```
app/
├── Console/Commands/         # Artisan commands (e.g., w4l:create-anemometers)
├── Http/
│   ├── Controllers/Api/      # API controllers (Anemometer, Reading, Auth, User)
│   ├── Filters/              # ReadingFilter (tags_any, tags_exact)
│   ├── Requests/             # FormRequest validation classes
│   ├── Resources/            # API resource transformers (JSON shape)
│   └── Responses/            # DrfPagination helper
├── Models/                   # Eloquent models (Anemometer, Reading, Tag, User, BaseUuidModel)
├── Providers/                # AppServiceProvider
└── Repositories/             # AbstractRepository (convention only, not wired)
database/
├── factories/                # Model factories (Anemometer, Reading, Tag, User)
├── migrations/               # DB schema migrations
└── seeders/                  # InitialUserSeeder, DemoSeeder
routes/
├── api.php                   # All API routes
└── web.php                   # Frontend route
tests/
├── Feature/Api/              # API endpoint tests
├── Unit/                     # Unit tests (ReadingFilter, AnemometerModel)
├── Pest.php                  # Test helpers + bindings
└── TestCase.php              # Base TestCase
```

### Entity Relationships

```
Anemometer (uuid PK)
  ├── name, longitude, latitude
  └── hasMany → Reading (uuid PK)
                  ├── speed (float), recorded_at (timestamp)
                  ├── belongsTo → Anemometer
                  └── morphToMany → Tag (via taggables pivot)
User (integer PK — exception, not UUID)
  ├── username, email, password, name
  └── Sanctum API tokens
```

### Existing API Routes (authenticated via `auth:sanctum`)

| Method    | Path                                  | Action                                          |
| --------- | ------------------------------------- | ----------------------------------------------- |
| POST      | `/api/auth-token`                     | Obtain Sanctum token                            |
| GET       | `/api/users/me`                       | Current user                                    |
| GET       | `/api/users`                          | List users (filtered to self)                   |
| GET/PATCH | `/api/users/{username}`               | Show/update user                                |
| GET       | `/api/anemometers/recent-readings`    | Anemometers with avg speeds + 5 recent readings |
| CRUD      | `/api/anemometers`                    | Anemometer resource                             |
| GET       | `/api/anemometers/{id}/readings`      | Nested readings list                            |
| GET       | `/api/anemometers/{id}/readings/{id}` | Nested reading detail                           |
| CRUD      | `/api/readings`                       | Reading resource                                |
| POST      | `/api/readings/export`                | Export readings as JSON or CSV                  |

### Test Patterns (Pest)

- **`actingAsUser()`** — helper in `tests/Pest.php` that creates + authenticates a user via Sanctum
- **`RefreshDatabase`** trait applied to all Feature and Unit tests
- Tests use `$this->getJson()`, `$this->postJson()`, etc.
- Assertions use Pest's `expect()` + `->toBe()`, `->toContain()`, etc.
- Paginated responses follow DRF envelope: `{ count, next, previous, results }`

---

## Part 1 — Export Feature: Step-by-Step Guide

### Requirement

> Add an **export capability** supporting JSON and CSV formats.

The route comment in `routes/api.php:16` explicitly says this is the intentional gap:

```
// Intentionally omitted:
//   - GET /api/readings/export  (Part-1 gap the candidate fills)
```

Note: The actual implementation uses `POST` (not `GET`) for the export route. This avoids caching issues with query strings and keeps the URL clean — the export is a side-effect action (generating a file), not a pure retrieval.

### Step-by-Step Implementation

#### Step 1: Add the export route

In `routes/api.php`, add the export route **before** the `apiResource` for readings (so `/api/readings/export` isn't caught by `{reading}` wildcard):

```php
// Before the readings resource:
Route::post('readings/export', [ReadingController::class, 'export']);
Route::apiResource('readings', ReadingController::class);
```

#### Step 2: Add the export method to ReadingController

In `app/Http/Controllers/Api/ReadingController.php`, add:

```php
use Symfony\Component\HttpFoundation\StreamedResponse;

public function export(Request $request): StreamedResponse|JsonResponse
{
    $format = $request->input('format', 'json');
    abort_if(!in_array($format, ['json', 'csv'], true), 422, 'Invalid format. Supported: json, csv');

    $query = Reading::query();
    $query = ReadingFilter::apply($query, $request->only(['tags_any', 'tags_exact']));

    $readings = $query->with(['anemometer', 'tags'])->get();

    if ($format === 'csv') {
        return $this->exportCsv($readings);
    }

    return response()->json(ReadingResource::collection($readings));
}
```

**Why this approach:**

- Minimal new code, follows existing controller patterns
- Uses `POST` because export is a side-effect action (generates a file download), not a pure retrieval
- `$request->input()` reads from both JSON body and query params, making the endpoint flexible
- Reuses `ReadingFilter` so exports respect the same tag filters
- Builds CSV content in a temp stream, persists via `Storage::put()` (for audit/history), then streams to the client with `streamDownload`
- `Storage::makeDirectory()` ensures the exports directory exists before writing
- `Storage::put()` persists the generated file to `storage/app/exports/` — provides a record of what was exported and when. Could be extended with a cleanup policy or served via signed URLs for async exports
- JSON export reuses existing `ReadingResource` (consistency)
- CSV includes anemometer context (name, lat/lng) for utility
- **Frontend**: Modified `handleResponse()` in `public/vendor/scribe/js/tryitout-5.10.0.js` to detect `Content-Disposition: attachment` headers and trigger an actual browser file download (Blob + object URL + click) instead of displaying raw CSV text in the response pane. The native `fetch()` API does not trigger file downloads, so this JavaScript download handler bridges that gap for the Scribe Try It Out UI.

**Alternative approaches considered:**

- _Dedicated ExportController_ — cleaner separation but overkill for two formats
- _Job/Queue-based export_ — reasonable for large datasets but over-engineered for current needs
- _Separate package (Laravel-Excel)_ — adds dependency; not justified for CSV-only
- _GET endpoint_ — avoided because export triggers a file download (side effect), and POST prevents proxy/CDN caching of the generated file
- _`Storage::download()` only_ — considered but `Storage::download()` returns a `StreamedResponse` internally, and there's no clean `deleteFileAfterSend` mechanism. The hybrid approach (persist to Storage + stream) gives both persistence and immediate download.
- _Pure `streamDownload` without Storage_ — simpler but loses the audit trail. Since the file content is already built in memory for the stream, persisting it adds negligible overhead.

#### Step 3: Write tests

add below code to `tests/Feature/Api/ReadingTest.php`:

```php
<?php

use App\Models\Anemometer;
use App\Models\Reading;

it('exports readings as JSON', function (): void {
    actingAsUser();
    Anemometer::factory()->withReadings(3)->create();

    $response = $this->postJson('/api/readings/export', ['format' => 'json']);

    $response->assertOk();
    expect($response->json())->toBeArray();
    expect($response->json('0'))->toHaveKeys(['id', 'speed', 'recorded_at', 'tags']);
});

it('exports readings as CSV', function (): void {
    actingAsUser();
    Anemometer::factory()->withReadings(3)->create();

    $response = $this->post('/api/readings/export', ['format' => 'csv']);

    $response->assertOk();
    expect($response->headers->get('Content-Type'))->toContain('text/csv');
    expect($response->headers->get('Content-Disposition'))->toContain('.csv');
    expect($response->content())->toContain('speed,recorded_at,anemometer_id');
});

it('respects tag filters in export', function (): void {
    actingAsUser();
    $anemometer = Anemometer::factory()->create();
    $reading = Reading::factory()->for($anemometer)->hasAttached(
        \App\Models\Tag::firstOrCreate(['name' => 'gusty'])
    )->create();
    Reading::factory()->for($anemometer)->create(); // no tags

    $response = $this->postJson('/api/readings/export', ['format' => 'json', 'tags_any' => 'gusty']);

    $response->assertOk();
    expect($response->json())->toHaveCount(1);
    expect($response->json('0.id'))->toBe($reading->id);
});

it('rejects invalid export format', function (): void {
    actingAsUser();

    $response = $this->postJson('/api/readings/export', ['format' => 'xml']);

    $response->assertStatus(422);
});

it('requires authentication for export', function (): void {
    $response = $this->postJson('/api/readings/export', ['format' => 'json']);

    $response->assertStatus(401);
});
```

Run tests:

```bash
task tests
# or directly: ./vendor/bin/sail pest
```

### Verification Checklist

- [ ] `POST /api/readings/export` with `format=json` returns JSON array of readings
- [ ] `POST /api/readings/export` with `format=csv` downloads a CSV file
- [ ] CSV has proper headers and matches reading data
- [ ] `tags_any` and `tags_exact` filters work on export (sent in request body)
- [ ] Invalid format returns 422
- [ ] Unauthenticated requests return 401
- [ ] All existing tests still pass

### How to Submit

1. Fork the repository
2. Create a branch: `git checkout -b feature/reading-export`
3. Implement the changes
4. Commit: `git commit -m "Add POST JSON/CSV export endpoint for readings"`
5. Push: `git push -u origin feature/reading-export`
6. Open a PR from `feature/reading-export` into your fork's `main`
7. Share the PR link

---

## Part 2 — Codebase Audit & Analysis (Interview Prep)

Below are notes organized by topic. Use these to structure your thinking for the follow-up interview.

### Architecture

**Current state:**

- Straightforward Laravel API with Controller → Model → Database layering
- Controllers handle business logic directly (no service layer)
- Repository pattern is **declared but unused** — `AbstractRepository` exists in `app/Repositories/` but no controller uses it. This is acknowledged as "convention for the team"
- Custom `DrfPagination` helper reshapes Laravel paginators into DRF-compatible envelopes
- API Resources handle serialization (no `toArray()` on models)

**Strengths:**

- Clean separation of request validation (FormRequest), serialization (Resource), and routing
- UUID primary keys on domain models (good for distributed systems)
- `withoutWrapping()` in `AppServiceProvider` removes unnecessary `data` envelope

**Weaknesses / Discussion points:**

- Business logic lives in controllers (e.g., `ReadingController::syncTags()`, `AnemometerController::recentReadings()` with raw sub-selects). Extracting to a service/action class would improve testability and reusability
- Repository pattern is incomplete — either use it everywhere or remove it to avoid confusion
- No DTOs or typed data objects — arrays flow between layers

### Maintainability

**Strengths:**

- Good PHPDoc on classes explaining Django parity
- Consistent code style (typed properties, return types, PHP 8.3 features)
- Small, focused classes with single responsibilities

**Weaknesses:**

- No service/action layer — controllers mix HTTP concerns with business logic
- `ReadingFilter::filterTagsExact()` fetches all candidates into PHP for exact-set matching. This works but won't scale beyond thousands of readings (N+1 in memory)
- `syncTags()` in `ReadingController` creates tags on-the-fly — implicit side effect hidden inside a create/update action
- No logging or events (e.g., reading created, export downloaded)

### Code Quality

**Strengths:**

- Strong typing throughout (PHP 8.3 features: typed properties, union types, `static` return types)
- PSR-12 compliant (Laravel Pint configured)
- No dead code or commented-out blocks
- Docblocks reference the Django originals — helpful for maintainers familiar with the Python codebase

**Observations:**

- `AnemometerFactory::TAG_CHOICES` hardcodes 25 tag names duplicated from Django. If tags change, this breaks.
- `ReadingFactory::withTags()` has a `array_rand` call without `array_values()` — `array_rand` returns random keys, but the keys are preserved, which could cause issues with associative behavior
- `BaseUuidModel` uses `HasUuids` trait — Laravel generates UUID v4 automatically, which is fine but UUID v7 (time-ordered) would be better for index performance in PostgreSQL

### Security

**Current measures:**

- Sanctum token authentication on all API routes
- FormRequest validation enforces types, ranges, and existence checks
- SQL injection protection via Eloquent query builder (parameterized queries)
- Password hashing via Laravel's `Hash::make()`
- CORS presumably configured (not shown but standard Laravel)

**Gaps / Discussion points:**

- **No rate limiting** on `/api/auth-token` — brute-force attack vector
- **No authorization beyond authentication** — any authenticated user can read/update/delete any resource. No ownership checks, no admin/user roles enforced
- **No request logging / audit trail** — cannot trace who exported data or deleted a reading
- **Export endpoint** (Part 1) could expose large datasets — no pagination or limits on export
- **CSV injection** — if reading data contains `=`, `+`, `-`, `@` prefix, Excel/Sheets could execute formulas. Either sanitize or add a warning
- `.env.example` shows `APP_DEBUG=true` and `LOG_LEVEL=debug` — ensure these are `false`/`error` in production
- Sanctum tokens never expire by default — no token rotation or expiry policy

### Scalability

**Current bottlenecks:**

- `GET /api/anemometers/recent-readings` runs N+1 sub-queries: one for daily average, one for weekly average, then N queries for 5 recent readings per anemometer. At 50 anemometers this is ~100 queries. At 10,000 it breaks.
- `ReadingFilter::filterTagsExact()` loads all candidate readings into PHP memory — doesn't scale beyond thousands of records
- No cursor pagination — uses offset pagination which degrades on large datasets (page 1000 is slow)
- No caching — averages are recomputed every request. Redis is configured but unused
- Export streams all results in one response — no chunking or queue-backed export for large datasets

**Potential improvements:**

- Cache daily/weekly averages with Redis, invalidate on new reading creation
- Replace N+1 sub-queries with window functions or a single aggregation query
- Implement cursor-based pagination for high-traffic endpoints
- Use database-generated columns or materialized views for aggregates
- Queue large exports with Laravel Jobs + Notifications

### Developer Experience

**Strengths:**

- `taskfile.yml` with `task init-app`, `task tests`, `task reset-db` — one-command setup
- Dockerized via Sail — no local PHP or PostgreSQL required
- `actingAsUser()` helper in Pest.php reduces test boilerplate
- Clear README with getting started instructions

**Weaknesses:**

- No `composer.json` scripts for common tasks (sail is a `vendor/bin/sail` binary that requires `./vendor` to exist first — chicken-and-egg if using Sail directly without `task install-deps`)
- No Makefile (redundant with taskfile but more universal)
- No Local Valet or Herd configuration for non-Docker development
- `.env.example` has `APP_KEY=` empty — requires manual generation via `task install-deps`

### Future Product & Platform Evolution

**Potential features (discussion points):**

- **Real-time data ingestion** — WebSocket (Laravel Reverb) for live wind speed updates
- **User-facing dashboard** — separate frontend (React/Vue/Inertia) consuming the API
- **Multi-tenancy** — organizations managing their own anemometers
- **Geospatial queries** — filter anemometers by proximity to coordinates (PostGIS extension)
- **Alerting** — trigger notifications when wind speed exceeds thresholds
- **Historical analytics** — aggregation pipelines, time-series optimizations, downsampling
- **Public API** — some endpoints could be public (anemometer data) while others stay authenticated
- **API versioning** — `Accept: application/vnd.wind4life.v2+json` or `/api/v2/`

**Technical debt to address before new features:**

1. Extract business logic from controllers into services/actions
2. Implement proper authorization (Policies + Gates)
3. Add rate limiting
4. Cache aggregates in Redis
5. Replace offset pagination with cursor pagination
6. Add event system for audit trail (reading created, exported, etc.)
7. Consider UUID v7 for primary keys (better B-tree performance)
8. API documentation already added via Scribe with custom endpoint definitions

---

## Interview Preparation Checklist

### For Part 1 (Implementation)

- **Why add export to `ReadingController` vs. a new controller?** The export is a variation of listing readings with the same filters, same model, and same controller context. A dedicated `ExportController` would add a new class for a single method that shares most logic with `index()`. If we later add exports for anemometers, users, etc., a dedicated `ExportController` (or an action class `ExportReadingsAction`) would make sense. The principle: co-locate related behavior until a clear separation boundary emerges.

- **Why `streamDownload` for CSV vs. building in memory?** `streamDownload` writes directly to `php://output`, so the CSV is streamed to the client without buffering the entire file in PHP memory. For 100K readings, an in-memory string would consume ~50-100 MB. `streamDownload` keeps memory usage constant regardless of dataset size. The tradeoff: you lose the ability to `Content-Length` header, but for dynamically generated files this is acceptable.

- **Why support filters on export but not pagination?** Filters narrow the dataset (semantic filtering). Pagination is a UI concern for interactive browsing. An export should deliver all matching records — partial exports confuse users. If a user needs a subset, they filter first. If the dataset is truly massive (millions), a queue-based export with a download link is the correct solution rather than paginated API responses.

- **What if the dataset is 1M readings?** The current implementation loads all matching readings into a `Collection` (`$query->get()`) and streams CSV row-by-row. This still hydrates all Eloquent models in memory. For 1M+ records: (1) use chunked cursor iteration (`$query->cursor()` or `chunk()`), (2) push the export to a queue job, generate the file on disk/S3, and notify the user when ready, (3) add a progress indicator. The endpoint would return `202 Accepted` with a job ID instead of streaming the file synchronously.

- **CSV injection security?** CSV injection (aka formula injection) occurs when cell values start with `=`, `+`, `-`, or `@`. Excel/Sheets interpret these as formulas. Mitigations: (1) prefix dangerous values with a single quote `'`, (2) use tab-separated values (.tsv) which don't have formula auto-execution, (3) output as XLSX with `PhpSpreadsheet` (adds library dependency), (4) sanitize at the application layer by stripping leading `=+-\@` characters, (5) warn users to open CSV in a text editor or use "Import" rather than double-click. The simplest defense: prepend `\t` (tab) to values starting with dangerous characters.

- **Why no CSV library dependency?** Laravel's `fputcsv` handles standard CSV correctly. Adding `Laravel-Excel` (PhpSpreadsheet) would be justified for: XLSX generation, complex formatting, or large-file chunking. For two simple formats (JSON, CSV), a library adds ~2 MB of dependencies, increases composer install time, and introduces a new API to learn. `fputcsv` + `streamDownload` is zero-dependency and sufficient.

- **How would you test this?** Five Pest feature tests cover: JSON export (shape + keys), CSV export (Content-Type + headers + content), tag filter respect, invalid format rejection (422), and auth requirement (401). Feature tests are appropriate because they exercise routing, middleware, validation, and serialization end-to-end. Unit tests would be added for the CSV sanitization logic if extracted to a helper. Integration tests (e.g., HTTP client hitting the real Docker stack) are redundant since feature tests use the Laravel HTTP testing layer which simulates the full kernel.

### For Part 2 (Audit)

- **Most significant security issue?** Rate limiting on `/api/auth-token`. Without it, an attacker can brute-force credentials with unlimited attempts. Sanctum tokens also never expire by default. Fix: apply `RateLimiter` to the auth route (e.g., 5 attempts per minute per IP), implement account lockout after N failures, and configure Sanctum token expiration (`expires_at`). Secondary concern: no authorization beyond authentication — any user can delete any reading.

- **Scalability bottleneck to fix first?** `GET /api/anemometers/recent-readings` — it runs O(1+N) queries (one for each anemometer to fetch 5 recent readings). At 50 anemometers this is ~100 queries. At 10,000 it breaks. Fix: eager-load recent readings with a single window function query, or cache the computed response in Redis with a short TTL (30s), invalidating on new reading creation. Caching has the highest ROI since averages are read-heavy and write-light.

- **Most confusing thing about the codebase?** The `AbstractRepository` in `app/Repositories/`. It's declared but completely unused — no controller or service injects it. The comment says "convention for the team" but it's dead code that misleads newcomers. Either wire it up everywhere or remove it. Similarly, `DrfPagination` is a hand-rolled paginator wrapper when Laravel's built-in paginator can be customized via `Paginator::useBootstrap()` or API resource responses.

- **How would you evolve the architecture?** Four-phase approach: (1) Extract business logic from controllers into dedicated action classes (`Readings/ExportReadingsAction`, `Readings/SyncTagsAction`, `Anemometers/ComputeRecentReadingsAction`), (2) Add domain events (`ReadingCreated`, `ReadingExported`) for audit trail and side-effect decoupling, (3) Introduce DTOs for type-safe data transfer between layers, (4) Implement repository pattern properly if multiple data sources emerge (e.g., caching layer + primary DB). Current controllers are ~150 lines each — action classes would bring them down to ~20 lines of orchestration.

- **One thing to change immediately?** Rate limiting on `/api/auth-token`. It's a 5-minute fix with Laravel's built-in `RateLimiter` facade and has immediate security impact. Add to `AppServiceProvider::boot()`:
  ```php
  RateLimiter::for('auth', fn (Request $request) => Limit::perMinute(5)->by($request->ip()));
  ```
  Then apply `->middleware('throttle:auth')` to the auth-token route.

- **PostgreSQL port vs. Django original?** The Django codebase used PostgreSQL with Django ORM's auto-generated schema. The Laravel port uses identical PostgreSQL with deliberately different migration IDs and some column renames (e.g., `is_staff` retained for Django parity). Key differences: (1) Django's ORM uses `AppConfig` for relationships vs. Laravel's foreign ID conventions, (2) Django migrations are app-specific while Laravel uses flat migration files, (3) Laravel's `HasUuids` trait auto-generates UUIDs while Django requires `default=uuid.uuid4`, (4) Django's `FilterSet` pattern is replaced by a custom `ReadingFilter` class. The database schema itself is nearly identical — this was a deliberate port decision.

- **What to add for developer experience?** (1) Scribe API docs are already added with Try It Out support. (2) Response time monitoring via Laravel Telescope or Pulse for local debugging. (3) Structured error responses (consistently return `{ errors: {...} }` envelope for all 422s). (4) A `composer` script alias for `sail` (e.g., `composer sail` → `vendor/bin/sail`) to avoid the chicken-and-egg problem. (5) A Makefile for developers who don't have `task` installed. (6) Pre-configured Laravel Herd or Valet driver for non-Docker development. (7) GitHub Actions CI that runs `task tests` on push — confidence boost for contributors.
