# OctoFit Tracker architecture

OctoFit Tracker is a three-tier application for a school fitness program. The starter code includes API contracts and intentionally incomplete implementation points so you can use GitHub Copilot agent mode in a test-driven loop.

![Three-tier OctoFit architecture](../.github/images/octofit-architecture.svg)

## Tier boundaries

- **Presentation tier**: React 19, Vite, React Router, Bootstrap, and a shared API client in `octofit-tracker/frontend/src`.
- **Logic tier**: Express and TypeScript routes/services in `octofit-tracker/backend/src` expose `/api/*` behavior on port `8000`.
- **Data tier**: Mongoose models and seed data in `octofit-tracker/backend/src/models` and `src/scripts/seed.ts` persist to MongoDB on port `27017`.

## Ports and environment rules

- MongoDB: `27017`
- Express API: `8000`
- Vite frontend: `5173`
- The browser calls relative `/api` paths. Vite proxies them to `http://localhost:8000`, so the unauthenticated API port stays private in Codespaces. `VITE_API_BASE_URL` can override the base URL.

## API contract

| Capability | Method and path | Expected behavior |
| --- | --- | --- |
| Activity tracking | `GET /api/activities`, `POST /api/activities` | List and create valid activity records. POST accepts `userId`, `teamId`, `type`, and `minutes`; `userId` and `teamId` must be well-formed IDs for an existing user and team; otherwise respond with a deliberate 4xx (never a 500 from a cast error). A created activity stores the submitted `user`, `team`, `type`, and `minutes` plus computed `points` and `occurredAt`. |
| Teams | `GET /api/teams`, `POST /api/teams` | List and create teams with members. Created and listed teams keep the submitted `name` and `mascot`. Reject a team without a name with `400`. |
| Leaderboard | `GET /api/leaderboard` | Return teams ordered by the sum of their activity points, highest first. Each entry has `teamName`, `totalPoints`, and a 1-based `rank`. |
| Workout suggestions | `GET /api/workouts/suggestions/:userEmail` | Recommend workouts from recent activity patterns for the matching seeded user's email address. The first suggestion's `focus` matches that user's goal or recent activity, with a `reason` explaining why. An email with no matching user returns a deliberate 4xx (for example, `404`). |

## Implementation decisions

Record your plan here before editing code.

- Presentation tier decision: Keep route components and API rendering in `octofit-tracker/frontend/src/components`; use the shared API client and relative `/api` URLs for each capability. Render an accessible loading status, empty state, or alert for API failures, and keep presentation independent of Mongoose and Express.
- Logic tier decision: Keep HTTP validation and routing in `octofit-tracker/backend/src/routes/api.ts` and Express request handling in `octofit-tracker/backend/src/app.ts`; keep database operations and domain behavior in `octofit-tracker/backend/src/services/octofitService.ts`. Return deliberate 4xx responses for invalid input or missing resources and never expose cast errors as 500 responses.
- Data tier decision: Define required fields and ObjectId references in Mongoose schemas under `octofit-tracker/backend/src/models`. Keep MongoDB connection configuration on port `27017` and make `octofit-tracker/backend/src/scripts/seed.ts` preserve unrelated application data while updating demo records idempotently.
- Activity tracking approach: Validate `userId`, `teamId`, `type`, and `minutes`; require well-formed IDs that identify existing records. Store the submitted user/team/type/minutes plus computed points and `occurredAt`, and list stored activities unchanged.
- Team management approach: Require `name` and `mascot`, default `members` to an empty array, and convert submitted member IDs to team member references. Reject teams without a name with `400` and expose members through team responses.
- Leaderboard approach: Aggregate activity `points` by team, sum each team total, sort highest first, and add a 1-based `rank` with `teamName` and `totalPoints`.
- Workout suggestions approach: Find the user by email; return `404` for an unknown email. Prefer a workout matching the user's fitness goal or most recent/repeated activity focus, include a reason tied to that goal or activity, and expose it through the suggestions endpoint.

## Test plan

Record the commands you run and what each failure means.

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend`
  - Verified: all 5 data-contract tests pass, including Mongoose field validation and idempotent seed behavior.
- API command: `npm run test:api --prefix octofit-tracker/backend`
  - Verified: all 4 API contract tests pass for activities, teams, leaderboard ranking, and workout suggestions.
- Frontend command: `npm test --prefix octofit-tracker/frontend`
  - Verified: all 15 presentation contract tests pass for success, loading, empty, and accessible error states.
- Backend build command: `npm run build --prefix octofit-tracker/backend`
  - Must pass after implementation to verify TypeScript and contract signatures compile.
- Frontend build command: `npm run build --prefix octofit-tracker/frontend`
  - Must pass after implementation to verify React/TypeScript compilation and the Vite production bundle.
