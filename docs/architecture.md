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

- Presentation tier decision: Implement four capability components
  - Each handles: loading state, error state, empty state, success state
  - Use API client to fetch data
  - Components: Activities.tsx, Teams.tsx, Leaderboard.tsx, Workouts.tsx
  - Command: npm test --prefix octofit-tracker/frontend
  - Prerequisite: All backend services working
- Logic tier decision:
  - Implement createActivity() and createTeam() services
  - Implement getLeaderboard() service
  - Implement suggestWorkouts() service
- Data tier decision:
  - Add required: true constraints to User, Team, Activity, Workout schemas
  - Command: npm run test:data --prefix octofit-tracker/backend
  - Risk: Low — only schema changes, no behavior
- Activity tracking approach:
  - Input validation (required fields, well-formed IDs, existing references)
  - Return deliberate 4xx on validation failure (not 500)
  - Compute activity points and occurredAt timestamp
  - Command: npm run test:api --prefix octofit-tracker/backend (partial pass)
- Team management approach:
  - Input validation (required fields, well-formed IDs, existing references)
  - Return deliberate 4xx on validation failure (not 500)
  - Compute activity points and occurredAt timestamp
  - Command: npm run test:api --prefix octofit-tracker/backend (partial pass)
- Leaderboard approach:
  - Aggregate activities by team, sum points, sort descending, add 1-based rank
  - Requires activities to exist (depends on step 2)
  - Command: npm run test:api --prefix octofit-tracker/backend (partial pass)
- Workout suggestions approach:
  - Find user by email, check existence (return 4xx if missing)
  - Query user's recent activities to infer focus
  - Match workouts by focus or fallback to fitness goal
  - Return top suggestion with explanation
  - Requires seeding (depends on step 1)

## Test plan

Record the commands you run and what each failure means.

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend`
- API command: `npm run test:api --prefix octofit-tracker/backend`
- Frontend command: `npm test --prefix octofit-tracker/frontend`
- Backend build command: `npm run build --prefix octofit-tracker/backend`
- Frontend build command: `npm run build --prefix octofit-tracker/frontend`

Current Failing Tests
Data-tier tests (backend/tests/data.contract.test.ts):

✅ User validation (requires name, email, fitnessGoal)
✅ Team validation (requires name, mascot; members default to empty array)
✅ Activity validation (requires type, user, team, minutes, points, occurredAt)
✅ Workout validation (requires focus, minutes, difficulty)
❌ Seed idempotency - currently failing because models lack validation
API tests (backend/tests/api.contract.test.ts):

❌ Activity creation & listing - createActivity() throws 501 "not implemented"
❌ Team creation & listing - createTeam() throws 501 "not implemented"
❌ Leaderboard - getLeaderboard() returns empty array (no aggregation logic)
❌ Workout suggestions - suggestWorkouts() returns first workout without filtering/ranking
Presentation tests (frontend/tests/app.contract.test.tsx):

❌ All four capability pages - Components show placeholder text ("Implementation pending"); API responses are mocked but components don't render real data
