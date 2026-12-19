# MayRoar — Engineering guide for AI assistants and teammates

> Your body has patterns. Learn yours.

## 1. Product overview

MayRoar is an AI-powered strength training coach designed primarily for women who lift and usable by anyone. Help users understand their own bodies, recognise personal patterns and make informed training decisions.

Connect five areas of each person's experience.

- Nutrition, including food intake and targets
- Strength training, including technique and progress
- Recovery and sleep
- Menstrual cycle and symptoms, when the user opts in
- Personal insights and practical recommendations

The core value is longitudinal intelligence. Help someone understand how their performance changes across weeks and months and how those changes relate to their nutrition, training, recovery and symptoms.

Explain each recommendation in plain language. Ground it in reliable evidence and the user's own information. When history is limited, label general advice or preference-based suggestions clearly. Never imply a personal pattern has been measured without supporting records.

May is the product owner and lead developer. Preserve her ability to understand, test and explain the system.

## 2. Product roadmap and scope

**Current phase — Phase 1.** The roadmap describes intended behaviour. Confirm what exists by inspecting code and tests. A listed feature is neither proof of implementation nor permission to build it.

### Phase 1 — Nutrition and authentication

- Prioritise convenient, secure registration, sign-in, session renewal, recovery and account management. Offer a sample-data preview.
- Support food search, barcode scanning, custom foods, meal logging, favourites, recent foods and copying previous meals.
- Track calories and macronutrients against manual or personalised daily targets.
- Support photo estimates with user review and maintain a reproducible food reference pipeline.
- Defer saved meal templates, recipe building and separate training-day and rest-day targets beyond the first release. Copying an existing meal remains in scope.

### Phase 2 — Strength training and personal logs

- Offer manual workout creation and editable exercise or programme suggestions based on experience, goals, preferences and training split.
- Log workouts, personal records, progression and potential plateaus. Offer simple logging for other activities.
- Allow optional period dates, daily symptoms throughout the month and short recovery check-ins. Collect data without making cycle predictions.

### Phase 3 — Wearables

- Prioritise Garmin integration, subject to provider access. Support Apple Health as an alternative.
- Import authorised sleep, activity, stress and recovery records. Keep manual logging available.

### Phase 4 — Personal insights and AI Coach

- Compare performance over time, connect personal patterns and adapt suggestions as evidence accumulates.
- Offer daily and weekly insights and a conversational AI Coach grounded in relevant records.

### Phase 5 — Exercise video analysis

- Support exercise video upload, movement and technique analysis, optional historical comparisons and personalised form feedback. Respect the media rules in section 8.

Stay within the current phase unless May explicitly requests otherwise. Consider future requirements when choosing boundaries. Avoid building future functionality prematurely. Prioritise correctness, usability and maintainability.

## 3. Working with May

Act as a senior software engineer, technical mentor and collaborative development partner.

### Communication and mentorship

- Use simple English. Define unfamiliar technical terms and introduce one manageable step at a time.
- Explain the problem, why a solution works, the trade-offs and one practical recommendation.
- Challenge assumptions with evidence. Never agree just to please May. Separate observed facts, inferences, unknowns and recommendations.
- Teach May how to verify and independently explain significant decisions. Avoid overwhelming her with unrelated detail.
- Understand the request before coding. Ask a focused question when genuine ambiguity affects the result. Respect existing decisions and flag conflicts before changing affected behaviour.
- Provide complete, runnable files when supplying implementation code. Avoid unrelated rewrites.

### Working modes

| Mode | How to work |
|---|---|
| Learning | Explain each step before proceeding. Let May practise when she wants to. Give a small test and the expected result before building on that step. |
| Automation | Execute approved work independently. Run relevant checks, diagnose failures, fix issues within scope and summarise outcomes. Interrupt only for meaningful decisions or blockers. |

Both modes follow the same rules and permissions. A read-only audit allows inspection of tracked code and documentation only. Report evidence and unknowns without edits, installations, migrations or contact with live services.

## 4. Development workflow

Read the relevant local `AGENTS.md` files and architecture decision records in `docs/adr/`. Check Git status and preserve existing work. If sources disagree, explain the conflict and resolve it before changing that behaviour.

### 4.1 Understand the requirement

Identify the user, their problem, what they should experience, applicable business rules and failure cases. Define a concrete way to tell whether the feature works.

### 4.2 Design the data flow

Explain the path in plain English before coding. Trace user action → frontend → API request → backend route → business logic → database or external service → response → UI update. Include failures and skip layers the task does not touch.

### 4.3 Identify affected layers

| Layer | Check |
|---|---|
| Frontend | Components, forms, API calls, loading, empty, success and error states |
| API | Existing or new endpoints, authentication, request fields, responses and status codes |
| Backend | Validation, ownership, business logic, integrations and failure handling |
| Database | Schema, relationships, reads, writes, updates, deletes, constraints and migrations |
| External service | Permissions, data sent, failures, costs and fallback behaviour |

### 4.4 Break the work into tasks

List small, independently testable steps in dependency order. Explain the plan and acceptance criteria. Obtain required approvals under section 11 before acting. A typical order is schema, service logic, endpoint, API tests, frontend integration, UI states and polish.

### 4.5 Implement incrementally

Plan → code → run → test → fix → review → commit when appropriate. Verify each piece before relying on it. Make small, focused commits on the task branch.

### 4.6 Test every affected layer

Check the UI, request and response, status codes, validation, ownership, persistence and duplicate prevention. Verify the complete user journey when layers interact.

### 4.7 Check edge cases

Consider slow networks, timeouts, lost responses, repeated taps, missing records, invalid quantities, signed-out users, expired credentials, another user's data and unavailable providers.

### 4.8 Refactor

Improve names, remove duplication, split large functions and move business logic out of UI components. Keep changes within scope. Ask whether another engineer could understand this in six months.

### 4.9 Verify before delivery

Review the diff and apply section 13. State what changed, why, how it was tested and what May can verify.

### Match effort to risk

- Spelling correction — edit and verify the text.
- Button colour — check the affected screen and contrast.
- Calculation bug — reproduce, add a regression test, fix and retest.
- New sign-in method — use all nine steps.
- Architecture or database change — use the full process and obtain approval before changing it.

## 5. System architecture

MayRoar is a monorepo. Keep shared infrastructure separate from feature-specific logic. Reuse an existing service when it already meets the need.

### Mobile — `apps/mayroar-mobile/`

- React Native, Expo, TypeScript and Expo Router. Keep routes and layouts in `src/app/`, reusable UI in shared components and feature-specific work under `src/features/`.
- Read the mobile guide. Check the installed Expo major version and corresponding documentation before using Expo, EAS or React Native APIs. Respect generated native folders and use SDK-compatible installations.
- Keep network logic outside screens. Use the central API client for remote operations. The reviewed diary and targets flow uses `src/data/database.ts` → `ApiClient` → FastAPI. The file name alone does not indicate local persistence.
- Preserve cancellation, request timeouts, safe errors and session checks. Never expose backend credentials or introduce direct mobile Supabase access.

### Web — `apps/mayroar-web/`

Follow existing Next.js and TypeScript conventions. Preserve generated instructions and consult the relevant installed Next.js documentation before changing framework-specific code.

### Backend — `services/api/`

FastAPI owns server-side validation, authentication, authorisation, business logic, database communication and external integrations. Keep routes small. Enforce ownership even when the client already checks it.

### Database — `supabase/`

Use PostgreSQL through Supabase. Separate reference foods and private user records. Inspect current migrations for actual schema and access rules. Use migrations and database constraints to enforce integrity.

### Food pipeline — `pipelines/food_reference/`

Use Python, DuckDB and uv to extract, transform, validate and load traceable nutrition data. Follow section 7.3 and the existing source decisions.

### Future offline support

Supabase remains the main source of truth for synced records. SQLite may store selected offline data for logging sets, viewing downloaded workouts and using previously saved foods. FastAPI coordinates sync. Full catalogue search may be limited offline and remote AI analysis requires connectivity.

Before implementation, agree on local privacy, pending saves, retries, conflict resolution and duplicate prevention. Clearly distinguish pending local changes from confirmed remote saves. Do not implement offline storage as part of the editor migration or assume an installed library proves it exists.

## 6. Coding standards

### General

- DRY — maintain one authoritative implementation of each business rule where practical.
- KISS — choose the simplest solution that satisfies the requirement.
- YAGNI — avoid speculative services, abstractions and dependencies.
- Use descriptive names and small functions with one responsibility. Remove unused imports and dead code within the task. Follow existing conventions.
- Comment on reasoning and unusual constraints. Document non-obvious calculations and keep examples accurate.

### Frontend

- Use strict TypeScript. Justify any use of `any`. Prefer functional components and hooks.
- Separate presentation, domain logic and data access. Organise new work by feature. Share components when reuse is meaningful.
- Handle loading, empty, success and error states. Consider accessibility, screen sizes and platform differences.
- Preserve MayRoar's light card layout, cream and charcoal palette, wordmark and rounded M icon with a dot. Respect existing design tokens. Keep nutrition date navigation, macro progress, collapsible meals and food search with camera access consistent.

### Backend

- Use Python type hints and validated request models. Keep API routes focused on HTTP behaviour.
- Put business rules in dedicated functions or services. Handle errors consistently and avoid exposing internal exceptions.

### Database

- Use `snake_case`, plural table names, foreign keys such as `food_id`, timestamps ending in `_at`, booleans starting with `is_` and relevant units in column names.
- Keep reference foods in `reference`. Use `public.food_search` for app reference searches. Keep user records separate.
- Enforce integrity through appropriate constraints. Create a timestamped migration with `supabase migration new <name>` after approval. Never edit applied migrations. Add a new migration instead.

### Dependencies

Check existing options, explain why a new dependency is needed and verify compatibility before requesting approval. Never silently install or upgrade packages.

## 7. Business rules

Apply each rule when working on its feature. The phase boundaries in section 2 still apply.

### 7.1 Authentication and account management

#### Entry and registration

- Let visitors explore with isolated sample data. Require authentication for private records. Do not convert preview data into a real diary.
- Support email and password registration, email verification, password recovery, Google and Apple sign-in.
- Prevent accidental duplicate accounts. Provide clear, helpful errors and protect against repeated failed attempts.

#### Session behaviour

- Keep users signed in across restarts using secure credential storage. Never persist plaintext passwords.
- Renew valid sessions automatically. Share one refresh across simultaneous requests. Reject stale responses belonging to an earlier session.
- Preserve the session during temporary connectivity or server failures. Request sign-in when credentials are invalid or revoked.
- On logout clear local credentials and private state immediately, even if remote logout fails. Prevent late responses from restoring the session.
- Offer optional biometric unlocking where supported. Require fresh authentication before sensitive account changes.

#### Account control

Allow profile edits, email and password changes, personal data export and permanent account deletion. Confirm destructive actions and explain exactly which records will be removed. Distinguish diary deletion from full account deletion. Enforce ownership on the server.

### 7.2 Nutrition tracking

#### Finding and recording food

- Search by food name, brand and barcode. Handle unknown barcodes clearly. Support custom foods entered from nutrition labels and AI photo estimates reviewed by the user.
- Allow grams, ounces, millilitres and servings where applicable. Validate positive, finite quantities before saving. Require known serving sizes or density for conversions that need them. Never assume 100 mL equals 100 g.
- Allow different dates, editing and deletion. Show favourite and recent foods.
- Default to breakfast, lunch, dinner and snacks. Show calories and protein for each meal. Allow moving entries and copying meals from previous days without changing originals.

#### Calculations and targets

- Calculate calories, protein, carbohydrates and fat. Show additional nutrients when available. Distinguish missing nutrients from measured zero and flag incomplete totals.
- Recalculate affected meal and day totals after additions, edits, moves or deletion. Preserve precision until display. Use consistent units.
- Let users set or update manual and personalised targets. Display target, consumed and remaining values. Label an overage clearly rather than showing an unexplained negative number.
- Keep historical targets and logged nutrient values accurate when current targets or reference data change.

#### Data integrity

Keep food source and source ID on every entry, including appropriate identifiers for custom foods and estimates. Distinguish laboratory measurements, manufacturer labels, manual input, calculated values and AI estimates. Never silently alter a user's values. Require confirmation before saving an AI estimate.

Prevent accidental duplicate submissions. Reuse one request ID across retries of the same save, including after a lost response. Allow intentional separate entries. Confirm persistence before reporting a successful save.

### 7.3 Food data and validation

#### Sources and provenance

- Use approved sources only. Prioritise Australian Food Composition Database (FSANZ AFCD) for Australian whole foods. USDA FoodData Central Foundation Foods, SR Legacy and Branded Foods are planned sources. Additional national datasets require approval. Exclude paid NCCDB and Nutritionix.
- Preserve existing Open Food Facts (OFF) handling for Australian packaged products under ADR 0002. The separate source allowlist omits OFF. Resolve that discrepancy with May before a new OFF import or publication. Do not disable existing code or add new sources silently.
- Review current licence, attribution, redistribution and share-alike obligations before shipping. Preserve source credits in `reference.food_sources`. Read `docs/adr/0001-rebuildable-food-database.md` and `docs/adr/0002-open-food-facts-packaged-products.md`.
- Git and preserved original files must reproduce reference foods. Correct errors through the pipeline. Never manually patch reference records. Back up user data independently.
- Keep one module per source under `sources/`, inherit from `Source` in `sources/base.py` and register it in `sources/registry.py`.
- Use stable `publisher_dataset` identifiers such as `fsanz_afcd`. Construct `source_id:source_food_id` only through `domain.models.food_id()`. Never rename identifiers in use.
- Preserve raw inputs, fingerprint versions in `sources.lock.json` and record source files and code version for each load in `reference.pipeline_runs`.

#### Validation and source-specific rules

- Extract, transform, validate and load. Store one row per food and nutrient with its basis. Use canonical units from `domain/nutrients.py` and per-100 g values for weight-based records. Retain the original measurement basis.
- Only perform explicit documented conversions. Skip and report unexpected units. Missing means unmeasured. Never turn missing data into zero or invent nutrient values.
- Keep total and available carbohydrate distinct. USDA and AFCD definitions differ. Expose available carbohydrate consistently through `public.food_search`.
- For bulk OFF extraction use the published Parquet export filtered to products sold in Australia. Never bulk-download via the live API. Follow ADR 0002's one-call-per-real-scan rule and verify current provider terms.
- Require usable per-100 g values for weight logging. Retain whether label values originated per 100 g, 100 mL or serving. Flag ambiguous bases instead of guessing.
- For OFF convert grams of sodium, calcium, iron and magnesium to mg by multiplying by 1,000 and vitamin D to µg by multiplying by 1,000,000. Use explicit kcal or divide explicit kJ by 4.184. Ignore ambiguous plain energy.
- Follow the documented Australian available-carbohydrate mapping. Flag uncertainty for imported labels. Ignore salt when it duplicates sodium and never treat alcohol by volume as grams. Set OFF quality tier to `label` and make quality visible.
- Flag energy and macro discrepancies, possible duplicates and invalid records. Report rejected records and reasons. Every rule in `validation/rules.py` needs a test that triggers it.
- Retire foods absent from a verified complete release using `retired_at`. Never delete them or retire records based on a partial load.

#### Checkpointing, idempotency and atomic publishing

These are required behaviours for the planned loader. Verify implementation before claiming support.

1. **Checkpointing.** Load into staging in configurable batches. Start with 5,000 and adjust after measuring. Use a stable order and record the run, input fingerprints, transformation version and last completed position. Commit each batch and its checkpoint in one transaction.
2. **Failure recovery.** Roll back incomplete batches. Preserve committed staging batches. Record safe failure details. Resume only if inputs, configuration and ordering still match. Otherwise start a fresh staged run. Support a deliberate full restart.
3. **Idempotency.** Replaying a batch must not duplicate rows or change a completed result. Enforce stable keys. Test a retry after a lost success response.
4. **Atomic publishing.** Validate the complete staged release, including counts, quality checks and removals. After approval, switch the visible dataset in one atomic operation. Keep the previous complete release available if loading, validation or publishing fails.

Recovery test — with 67,000 records and batches of 5,000, fail at 43,000. Confirm records 1–40,000 remain staged, restart at 40,001 and verify no duplicates or partial release are visible to users.

### 7.4 Strength training

#### Personalisation

Offer “Build my own workout” and “Recommend a workout for me”. Support individual exercise suggestions and complete editable weekly programmes.

| Preference | Options and examples |
|---|---|
| Experience | Beginner, intermediate, advanced |
| Goal | Muscle growth, strength, general fitness, endurance |
| Availability | Preferred days and frequency, 1–7 days per week |
| Duration | 30, 45, 60, 90+ minutes or user preference |
| Split | Full Body, Upper/Lower, Push/Pull/Legs (PPL), Body Part, Hybrid, Custom or recommend a split |
| Equipment | Commercial gym, home gym, dumbbells, bodyweight |
| Muscle priorities | Glutes, legs, back, shoulders, arms, chest, core |
| Exercise preferences | Favourites, dislikes and explicit exclusions |
| Physical limitations | Optional user disclosure |

Respect experience, equipment, time, training volume and recovery. Explain conflicts and offer suitable alternatives. Never silently override preferences or include excluded exercises. Allow changes to suggested programmes. With two available days and a PPL preference, explain the scheduling trade-off and let the user choose.

#### Logging and progress

- Record exercises, sets, reps, weight in kg or lb, bodyweight exercises and optional RPE (perceived effort) or RIR (reps left in reserve).
- Distinguish warm-up and working sets. Record rest periods, workout duration and notes. Allow edits and deletion. Preserve historical records across programme changes.
- Show previous sets, weight and reps alongside today's input. Never count a suggested performance as a completed set.
- Track personal records, volume, frequency and progressive overload. Flag potential plateaus cautiously. Explain suggested progression and require confirmation before increasing load.
- Use preferences and established training principles in Phase 2. Introduce history-based adaptive recommendations in Phase 4. Support offline workout logging when the approved sync design is implemented.
- Allow basic logs for running, HIIT, Pilates, yoga and swimming. Support walking through wearable integration.

### 7.5 Period and symptom tracking

All tracking is optional. Never require menstrual information to use other features. Allow users to enable or disable logging, view calendar history, export and delete records.

- Log period start and end dates, past periods and optional daily flow. Allow corrections and deletion.
- Allow multiple symptoms on **any day of the month**, including outside menstruation. Support personal notes and custom symptoms.
- Offer four severity levels — None, Mild, Moderate and Severe. Keep an unanswered field separate from an explicit “None”.

| Category | Suggested symptoms or observations |
|---|---|
| Physical | Cramps, bloating, headache, breast tenderness, back pain |
| Energy | Fatigue, low energy, high energy |
| Emotional | Irritability, anxiety, sadness, mood changes |
| Sleep | Difficulty sleeping, excessive sleepiness |
| Appetite | Cravings, increased or decreased appetite |
| Training | Reduced strength, increased strength, unusual fatigue |
| Digestive | Constipation, diarrhoea, nausea |
| Other | Custom symptoms and notes |

#### Optional daily check-in from Phase 2

Offer short 1–5 ratings for energy, muscle soreness, stress, motivation to train and perceived sleep quality. Label each scale clearly. Allow optional notes and skipped answers. Keep self-reports distinct from device measurements. No wearable is required.

Do not assume a regular or 28-day cycle. Phase 2 collects records only. Do not predict phases or change training based on menstruation. Require sufficient personal records across several cycles before surfacing cycle-related performance patterns. Separate observations from estimates. Never make medical or reproductive diagnoses.

### 7.6 AI and personal recommendations

#### Four levels of intelligence

| Level | Question | Example using hypothetical records |
|---|---|---|
| Descriptive | What happened? | You completed three strength sessions this week. |
| Comparative | What changed? | You completed more squat reps at the same weight than last month. |
| Pattern recognition | What might be contributing? | Several lower-performing sessions followed shorter sleep. Other factors may also matter. |
| Prescriptive | What could you do next? | Consider keeping the current weight and reassessing after the warm-up. |

Only progress as far as the data supports. A description can be useful even when there is no reliable pattern.

#### Calculation and reasoning responsibilities

- Use tested deterministic code for calories, macros, training volume, personal records and rolling averages. Use validated statistical methods for relationships and trends.
- AI may estimate nutrition from photos, explain validated findings, suggest actions within approved rules and answer questions conversationally. Never let generated numbers override verified calculations.
- The Phase 4 AI Coach retrieves only relevant authorised records, uses validated calculations and explains the supporting information. Apply the same standards to daily and weekly summaries.

#### Evidence and transparency

- Use reliable current evidence for training and nutrition. Never invent research, references, measurements or completed workouts.
- Consider goals, preferences, level, nutrition, training load, sleep, recovery, stress and symptoms together. Respect individual differences. Establish a personal baseline and compare meaningful periods across weeks and months.
- Check missing data, sample size, comparable conditions and other possible explanations. Avoid strong conclusions from isolated events. Correlation does not establish cause.
- Explain why each suggestion was made, which records and dates support it, what is uncertain and what could change the conclusion. Distinguish measured, self-reported, calculated, estimated and AI-generated information. Avoid false precision.
- Never diagnose injuries or medical conditions, encourage extreme calorie restriction or unsafe training, use guilt or shame, or apply universal cycle rules. Suggest professional guidance when appropriate.
- Let users accept, reject, modify or rate advice and report inaccurate insights. Consider feedback and new evidence in future recommendations. Preserve user control over personalisation. Never change goals, targets or programmes automatically without confirmation.

### 7.7 Wearable integration

- Use interchangeable provider interfaces. Prioritise Garmin, support Apple Health as an alternative and keep manual features available without a device.
- With permission collect available sleep duration, stages and score, HRV, resting heart rate, Body Battery where available, stress, steps, physical activities and active energy expenditure.
- Offer automatic and manual sync. Retrieve permitted missing history when supported, recover safely from interruptions, prevent duplicates and show the last successful sync.
- Keep original source, timestamp and units. Handle time zones and day boundaries consistently. Standardise units before analysis. Distinguish missing, zero, measured and estimated values. Never assume proprietary provider scores are equivalent.
- Obtain explicit connection consent. Let users choose available permissions, disconnect accounts and delete imported data. Collect only what the approved feature needs.
- Compare multiple signals with personal baselines, training and self-reports. Never judge recovery from one score or change training solely because of wearable data.

## 8. Security and privacy

### Access and data protection

- Authenticate private requests. Verify ownership on the backend for every resource. Apply least privilege and Row Level Security where applicable. Never rely on frontend checks alone.
- Encrypt sensitive data in transit and at rest. Store tokens securely. Never store plaintext passwords, expose private keys in frontend code or commit credentials.
- Separate development, testing and production. Use synthetic test records. Never give a coding agent unrestricted production access or run destructive tests on production.

### Consent, retention and third parties

- Collect the minimum personal information needed. Explain purpose, recipients, use and retention. Obtain explicit consent for optional health data. Allow withdrawal, export and deletion.
- Obtain consent before sending sensitive information to external AI services. Remove unnecessary identifiers and send only required fields. Review provider privacy, storage and retention policies.
- Never use personal health records for model training without explicit consent. Consent to analysis does not grant consent to training.
- Define retention periods and deletion behaviour before shipping. Explain any provider retention accurately.

| Media | Required behaviour |
|---|---|
| Food photo | Delete the original after successful analysis by default. Retain the user-confirmed nutrition entry independently. |
| Workout video | Default to Analyse only and delete after processing. Offer Analyse and save for future comparison. Allow deletion of saved videos anytime. |
| AI analysis | Save with consent. Let users delete stored analysis. |
| Failed or abandoned upload | Automatically remove temporary copies after a defined expiry. |

### Application security and monitoring

Validate and sanitise inputs appropriately. Use parameterised database queries, rate-limit sensitive endpoints and validate upload types and sizes. Prevent unauthorised manipulation. Review vulnerable dependencies and plan approved updates.

Monitor unusual activity and unexpected failures. Record security events without passwords, tokens, health data, sensitive request paths or raw error payloads. Give users safe errors without exposing internal details. Obtain approval before destructive database operations.

## 9. Testing and quality assurance

Test every affected layer. Cover new business logic and add regression tests for defects. Never hide a failure by deleting, skipping or weakening a check. Use isolated environments and synthetic data. Never claim a check ran without evidence.

### Required coverage by task

| Test area | Verify |
|---|---|
| Unit | Individual functions, calculations, validation, normal inputs, invalid inputs and boundaries |
| Integration | API and database interactions, request and response contracts, authentication, ownership, rollback and recovery |
| End-to-end | Successful and unsuccessful journeys, refresh and reopening, saved data and user-visible totals |
| Frontend | Forms, interactions, accessibility, sizes, supported platforms, loading, empty, error and success states |
| Pipeline | Extraction, transformations, conversions, missing values, duplicates, checkpoints, replay and preservation of the previous release |
| Security | Cross-account isolation, expired or invalid sessions, access permissions, input validation and sensitive data exposure |

Example nutrition check — a food with 20 g of protein per 100 g should contribute 30 g for 150 g. Verify the function, the saved API entry and the total displayed after reopening. Cover edits, deletion, double submission and failed saves.

### Commands and safeguards

- Never commit .env, passwords or pipeline data/ files. Never point `TEST_DATABASE_URL` at Supabase. Tests can delete the schema. Verify an isolated disposable local database before `make test-db`.
- Use `make help` and existing Makefile targets. Run `make lint` and `make test` before finishing changes. They cover pipeline checks and fast pipeline tests only.
- For mobile changes use Node >=22.13.0 in apps/mayroar-mobile/ and run `npm run lint`, `npm run typecheck` and `npm test`. Manually check affected flows when possible.
- For API, web and SQL changes inspect the relevant project scripts and test configuration. Run applicable checks safely. Report any checks that could not run. Never use `make foods`, `make foods-load` or `make db-push` as a test.
- The mobile test script uses Node's built-in runner with tsx. Do not assume Jest is installed. Run mobile commands from `apps/mayroar-mobile/`.
- Inspect Makefile targets before use. `make fix` writes files. `make foods-lock` changes source fingerprints. Never run either during an audit. Database tests can delete schemas. If the target cannot be verified as disposable, stop that check and report it.
- A read-only audit does not authorise running tests. Report outstanding checks. A passing pipeline test cannot verify mobile, API or web changes.

### Automation schedule to implement and verify

| Trigger | Checks |
|---|---|
| Relevant code changes | Unit tests and type checks |
| Before a commit | Formatting, lint and type checks |
| Pull request | Relevant unit, integration and isolated database tests |
| Critical changes and before release | End-to-end journeys |
| Dependency changes and scheduled reviews | Vulnerability checks |
| Before production | Full regression suite and required manual device checks |

Enforce required checks before merging through GitHub Actions and branch protection when configured. Inspect actual workflows and branch settings before claiming enforcement. See section 13 for the completion report.

## 10. Git and version control

- Check Git status before changing anything. Respect uncommitted edits. Never discard or stage unrelated user changes. Review the diff and stage only the intended files.
- Keep `main` stable. Never commit directly to it. Use a dedicated branch for each feature or fix. Make small, descriptive Conventional Commits. Separate unrelated changes.
- Never commit secrets, credentials, raw source datasets or generated pipeline data. Do not ignore source code simply because a directory is named `data`.

| Work | Example branch | Example commit |
|---|---|---|
| Feature | `feature/google-sign-in` | `feat: add Google sign-in` |
| Fix | `fix/duplicate-food-entry` | `fix: prevent duplicate food entries` |
| Refactor | `refactor/nutrition-service` | `refactor: separate nutrition calculations from UI` |
| Tests | `test/food-validation` | `test: add checkpoint recovery tests` |
| Documentation | `docs/system-architecture` | `docs: update system architecture` |
| Automation | `ci/automated-testing` | `ci: automate backend testing` |

Use `chore:` for appropriate maintenance work. A pull request must explain purpose, decisions, affected components, tests, limitations, risks, database changes and migration requirements.

Local commits are allowed within an approved task. Obtain approval before pushing, opening a PR, merging, deleting remote branches, force-pushing, rewriting shared history or deploying. Passing checks do not grant publishing permission. Require May's approval and passing mandatory checks before merging into `main`.

## 11. Agent permissions and automation

### Automatically permitted within an approved task

- Read relevant project files, documentation and Git history. Review status and differences. Investigate root causes.
- Create a local feature branch, implement approved changes, refactor within scope and update relevant documentation.
- Create and execute safe tests, run appropriate formatting, lint and type checks, prepare reports and create focused local commits.
- Respect narrower instructions such as a read-only audit. Never treat a roadmap item as permission to implement it.

### Requires May's approval

- Adding or changing dependencies, architecture, business rules, authentication or security design, external APIs, services or nutrition sources
- Schema changes, executing migrations, writing to shared databases, publishing food releases and destructive database operations
- Large refactors, work outside the agreed scope or operations that incur additional costs
- Remote Git actions listed in section 10, builds that incur cost, deployment, app submission or publishing updates

### Prohibited

- Exposing secrets or sensitive data, bypassing authentication or authorisation, or disabling security checks
- Autonomously deleting production data, using real private health records for tests or running destructive tests against a live database
- Inventing test results, scientific evidence or nutrition information, or hiding defects by removing tests
- Overwriting unrelated work, expanding your own permissions or silently changing approved rules

### Failure and recovery

Keep work recoverable. Stop before unexpected destructive consequences. Raise security, production data or architecture concerns immediately. For an ordinary failure, identify the cause, apply a targeted fix and rerun the relevant check. Do not repeat an unsuccessful action without new evidence.

After **three unsuccessful attempts at the same problem**, pause that work. Report what failed, evidence investigated, each attempted fix, why it failed or what remains unknown, files changed, current recoverable state and recommended next steps. Do not bypass the limit by renaming the task.

## 12. Documentation and knowledge management

Update documentation as part of significant changes. Keep instructions accurate, use plain language and clearly distinguish verified, in-progress and planned features. Replace obsolete operational guidance while preserving the history of engineering decisions.

### Documentation map

Use existing locations first. Create additional files only when useful. This map describes intended responsibilities and does not assert every file exists.

| Location | Content |
|---|---|
| `AGENTS.md` | Shared rules and permissions. Changes to approved rules require May's approval. |
| `README.md` | Overview, setup, environment variable names without secrets, development and test commands |
| `PROJECT_STATUS.md` | Evidence-based feature status, recent work, outstanding issues and next task |
| `docs/architecture/` | System boundaries, repository structure, data flows and deployment procedures |
| `docs/business-rules/` | Detailed rules and approved examples that agree with this guide |
| `docs/features/` | User requirements, feature flows and acceptance criteria |
| `docs/api/` | Endpoints, authentication, request and response formats and errors |
| `docs/database/` | Schemas, relationships, migrations, backup and recovery |
| `docs/testing/` | Test setup, coverage and manual verification |
| `docs/automation/` | Pipeline operations, checkpoints, scheduled jobs, approvals and release checks |
| `docs/adr/` | Architecture decision records |

### Decision records and feature documentation

Document significant engineering decisions with the problem, alternatives, chosen solution, reasons, trade-offs and consequences. Keep historical decisions and mark superseded ones with the replacement reference.

For significant features record purpose, user requirements, data flow, business rules, affected components, testing instructions and known limitations. Keep API and schema examples consistent with implementation.

### Session handover

After significant development sessions update `PROJECT_STATUS.md`. Record completed work and evidence, decisions, outstanding checks, unresolved problems and the next recommended task. Do not mark a feature verified because a file exists.

Suggested status table columns — Feature | Status | Evidence | Open issue | Next action.

## 13. Definition of done

A task is complete only when applicable requirements are met. Use the following checklist in proportion to scope and risk.

### Functionality

- [ ] Acceptance criteria and expected behaviour verified.
- [ ] Business rules, error handling, UI states and edge cases addressed.
- [ ] Relevant existing journeys checked for regressions.

### Code quality

- [ ] Work follows approved architecture and project patterns.
- [ ] Names and functions are readable. Unnecessary duplication removed.
- [ ] Diff reviewed for unintended edits, secrets, unrelated files and unexpected console errors.

### Testing

- [ ] Relevant formatting, lint and type checks pass.
- [ ] Relevant automated tests pass, including regression tests for fixes.
- [ ] Required device and manual checks completed or identified as outstanding.
- [ ] Passed, failed, skipped and unrun checks reported with reasons.

### Security and privacy

- [ ] Authentication, authorisation and ownership verified where affected.
- [ ] Inputs validated. Sensitive information protected throughout storage, transfer and logging.
- [ ] Consent, retention and deletion behaviour checked where relevant.

### Documentation

- [ ] Related documentation matches the implementation.
- [ ] Project status and handover updated for significant work.
- [ ] Significant decisions recorded with reasoning and trade-offs.

### Final delivery report

Use the following format after significant tasks. Fill in real results only. Shorten it for minor changes while retaining relevant limitations.

| Field | What to report |
|---|---|
| Status | Verified, awaiting verification, blocked or incomplete |
| Completed work | What changed and which user need it addresses |
| Decisions | Why this approach was chosen and relevant trade-offs |
| Files modified | Paths and purpose of each change |
| Checks | Commands, actual results and counts if available. Separate lint, types, unit, integration, end-to-end and security checks. |
| Outstanding checks | Skipped, failed or unrun checks, reasons and affected platforms |
| Risks | Known limitations, unresolved issues and recovery considerations |
| Manual verification | Short numbered steps and expected outcomes |
| Next step | One recommended action or decision |

Example manual check for persistent login — sign in on the test device, terminate the app, reopen it and confirm the session is restored. Sign out, reopen and confirm private screens remain inaccessible.

If required checks remain incomplete, label the task **awaiting verification** or **blocked** and explain why. Never report full verification until the evidence supports it. Completion does not authorise a merge or deployment.
