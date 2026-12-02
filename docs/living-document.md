# Encore — living document

Status: CSE 403 project plan. This file mirrors the team's living document; update both together as decisions, experiments, and feedback evolve. Points where the plan is still inconsistent or undecided are collected under [Open questions](#open-questions).

## 1. Team

| Member | GitHub | Area |
| --- | --- | --- |
| Alexander Knotwell | `alexknot` | Backend lead: shared data model for rankings, reviews, and lists |
| David Tong | `davidtm6` | Interface and accessibility lead; accounts and privacy |
| Lucas Mesfin | `lucasm16` | Movie search and data lead |
| Pavan Chaganti | `pavankc` | Ranking and review lead |
| Nathan Simon | `nsimon06` | Forward deployed engineer; testing and deployment lead |

Repository: <https://github.com/Davidtm6/Encore>

Day-to-day coordination happens in iMessage, and the team meets in person each week to plan. Decisions are recorded in a shared document, and tasks and reviews are tracked in GitHub issues and pull requests. Course questions go to Ed, following the course discussion rules.

## 2. Product description

**Abstract.** Encore is a social movie-ranking app. Users rank movies through head-to-head comparisons instead of giving each film a numerical rating. They write reviews of the movies they've watched. Social features (stretch goals) let them add friends, explore friends' reviews and rankings, and comment to start a discussion. Encore also aims to give personalized recommendations based on a user's rankings and viewing history.

**Goal.** Help users track the movies they've watched and see how those movies compare. Head-to-head choices replace numerical or star ratings, so the ranking reflects the user's real preferences.

**Current practice.** Letterboxd and IMDb use a 5-star or 1–10 scale. Both give users only about ten possible scores, so two films rated 4 stars or 8/10 sit tied even when the viewer prefers one.

**Novelty.** Encore focuses on comparing movies instead of rating them. Users have to decide what makes one movie more enjoyable than another. That pushes them to reflect on what they watched and on their preferences, and the result is a ranking that better represents their taste. Social features and recommendations make discussing and discovering films more interactive. We will test whether viewers find the comparison flow useful and easy to use.

**Effects.** Ranking, discussing, and discovering films becomes more engaging. Social features encourage conversations between friends and let each user share their view of a film. Recommendations based on personal rankings give users a broad selection of films to watch next. The aim is to turn personal opinions into discussion and discovery and to build a community.

**MVP features.**

1. Create an account and sign in.
2. Search movies and mark them watched.
3. Rank and re-rank movies through comparisons.
4. Write and edit one review per watched movie.

Users can view their saved watched list, ranking, and reviews after signing back in.

**Stretch goals.** Accepted friendships with shared reviews and comments; personalized recommendations based on a user's top-ranked movies and what their friends rank highly.

**Approach and scope.** A mobile app for iOS and Android in React Native (TypeScript) with Expo, run in Expo Go during development; Supabase (PostgreSQL) for auth, accounts, rankings, and reviews, with an Edge Function for movie search and database functions for ranking saves (a separate Node.js service was planned but deferred, see 7.5); TMDB as the movie-data source, with a seeded sample catalog for testing. Ranking uses binary insertion: the new movie is compared with movies already in the list until its position is narrowed down. Recommendations start simple, using the user's top-ranked movies and what their friends rank highly. We build a bare-bones app with the core flow (accounts, movie search) first, then add features incrementally, with GitHub for source control.

**Main challenge.** Comparisons may feel repetitive or fail to reflect changing preferences. Keep each choice simple, allow canceling and re-ranking, and test the flow early with movie viewers.

**Review abuse.** One review per user per movie, editable later. Rate-limit submitted matchups to 100 per user per hour.

## 3. Use cases (functional requirements)

### UC1 — Create an account (David Tong)

- **Actors:** new user.
- **Trigger:** user selects Sign up.
- **Preconditions:** user has an email address and can open the app.
- **Postconditions:** the account exists and the user is signed in.
- **Steps:** enter email, username, and password (each field shows its rules); submit; signed in.
- **Extensions:** an existing user chooses Sign in.
- **Exceptions:** invalid fields, duplicate email, or service failure show a clear message and a way to retry.

### UC2 — Find and log a movie (Pavan Chaganti)

- **Actors:** signed-in user; movie-data service.
- **Trigger:** user searches for a movie.
- **Preconditions:** user is signed in.
- **Postconditions:** the selected movie appears once in the watched list.
- **Steps:** enter a title; inspect title/year matches; select the correct film; choose Mark watched; view the updated list.
- **Extensions:** the movie can remain unranked; an already-watched movie opens its existing record.
- **Exceptions:** no results, invalid search, or an unavailable service shows a useful message without creating a record.

### UC3 — Rank a watched movie (Lucas Mesfin)

- **Actors:** signed-in user.
- **Trigger:** user chooses Rank on an unranked watched movie.
- **Preconditions:** the movie is watched and unranked.
- **Postconditions:** the movie has one position in the saved ranking; existing movies keep their relative order.
- **Steps:** open comparison; say whether you loved it, thought it was okay, or didn't like it; choose the preferred film in each pair, which comes only from that tier; finish comparisons; confirm the result and its 0.0–10.0 score; view the saved ranking.
- **Extensions:** the first film in a tier takes that tier's place without comparisons; a pair that's too close to call can be skipped, and another film from the range is asked instead; cancel leaves the ranking unchanged.
- **Exceptions:** a failed save or another session changing the list prompts a retry; no partial ranking is saved.

### UC4 — Re-rank a movie (Nathan Simon)

- **Actors:** signed-in user.
- **Trigger:** user selects Re-rank on a ranked movie.
- **Preconditions:** the user owns the ranking; the movie already has a position.
- **Postconditions:** the movie appears once at its updated position; other movies keep their relative order.
- **Steps:** select the movie; start re-ranking; pick its tier again (the last answer is highlighted); answer or skip comparisons; confirm; inspect the updated order and score.
- **Extensions:** cancel preserves the old order; answers may produce the same position; picking a different tier moves the movie into that tier's part of the list.
- **Exceptions:** a failed save or conflicting edits preserve the last valid order and offer a retry.

### UC5 — Write or edit a review (Alex Knotwell)

- **Actors:** signed-in user.
- **Trigger:** user selects Write review or Edit review.
- **Preconditions:** the movie is in the user's watched list.
- **Postconditions:** one review is saved for that user/movie pair.
- **Steps:** open the review form; enter or change text; choose who can read it (Friends, the default, or Everyone); submit; view the saved review.
- **Extensions:** cancel preserves the existing review; an unranked watched movie can be reviewed; the author can change who can read a review at any time.
- **Exceptions:** empty or over-limit text shows validation; failed saves keep the text for retry; editing another user's review is rejected; text that fails the content filter is rejected.

## 4. Non-functional requirements

- **Usability:** at least 4 of 5 first-time testers can find, log, and rank a movie within three minutes without coaching. Check with a timed usability session on a prepared ten-film list.
- **Security and privacy:** users cannot read another user's private watched list or change their ranking or reviews. Verify with two test accounts, including direct requests that bypass the interface.
- **Data integrity:** canceled or failed ranking operations preserve the previous list; simultaneous edits never create duplicate positions or duplicate reviews. Verify with cancellation, interrupted-save, and concurrent-edit tests.
- **Accessibility:** all MVP actions work with VoiceOver (iOS) and TalkBack (Android), with labeled controls and a logical focus order. Check every MVP use case manually on both platforms and run the iOS Accessibility Inspector and Android Accessibility Scanner for serious errors.

## 5. External requirements

- **Expected errors:** Encore validates account, search, and review input and explains empty results, unavailable services, and save failures. Exercise these conditions before release; failures must not corrupt saved data.
- **Public access:** deploy the mobile app to testers through TestFlight (iOS) and Google Play internal testing (Android). A new tester must be able to install and open it, create an account, and complete the core movie flow without help from the team.
- **Build and developer documentation:** the repository explains how to run the app and service, create a fresh database, configure required services, load sample movies, and ship a new build. It documents the main components and the contribution process. Someone outside the team follows the instructions on a clean setup.
- **Feasible scope:** assign the four MVP features across the five members and finish them before stretch work. At weekly reviews, defer social or recommendation work if any core use case is incomplete. Update assignments if team size changes.

## 6. Team process

### Tools

| Purpose | Tool |
| --- | --- |
| Mobile app for iOS and Android (one codebase) | React Native + Expo |
| Auth, database | Supabase (Postgres with row-level security) |
| Builds and tester distribution | EAS Build, TestFlight (iOS), and Google Play internal testing (Android) |
| Source control, tasks, reviews | GitHub issues and reviewed pull requests |
| Automated checks | GitHub Actions running Jest with React Native Testing Library, and Maestro |
| Accessibility checks | iOS Accessibility Inspector and VoiceOver; Android Accessibility Scanner and TalkBack |
| Coordination and decisions | iMessage and Google Docs |

### Roles

Everyone codes, reviews, and tests. Each area has one owner.

- **David — accounts and privacy.** Every feature needs secure sign-in and private data. Fit: CSE 484.
- **Alex — backend.** Rankings, reviews, and lists share one data model. Fit: research and backend projects.
- **Lucas — search and data.** Every flow starts with finding a movie. Fit: API projects.
- **Pavan — ranking.** Head-to-head ranking is the core feature. Fit: algorithms coursework.
- **Nathan — testing, deployment, and feedback.** Five people merging need CI, a stable deploy, and user testing. Fit: internships shipping production apps.

### Subgroups and backups

Subgroups are A (David, Alex), B (Lucas, Pavan), and C (Nathan); each demos weekly. David and Alex back each other up, Lucas and Pavan back each other up, and David backs up Nathan. Decisions are recorded in Google Docs. Disagreements are settled at the weekly meeting, and the area owner makes the final call.

### Process

Weekly planning and demos, a midweek check-in, and one review per PR. No stretch work until the MVP passes.

### Risks

| # | Risk | Likelihood | Impact | Reduction | Detection | Mitigation |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | IMDb data unavailable (the official API is a paid commercial product; TMDB is free for noncommercial use with attribution) | High | Medium | Put all movie lookups behind one search module; use 50 sample films until the provider is confirmed; confirm TMDB terms and rate limits in week 1 | A CI test calls the provider and checks the response format on every run | Switch the search module to TMDB; nothing else changes |
| 2 | Comparison fatigue (binary insertion needs about log₂ n comparisons, roughly 7 for 100 films; not yet tested with users) | Medium | High | One simple question per screen; test the mockup with 3 users in week 2 | Users stalling or quitting in usability sessions; comparisons per ranking tracked in the app | Done (#60, #43): a tier question first limits comparisons to one tier, and any pair can be skipped as too close to call. Still to do: cap comparisons if counts stay high |
| 3 | Private data exposed (Supabase tables are reachable through its public API unless RLS is enabled on every table) | Medium | High | Enable RLS on every table from day one; David reviews policies on each schema PR | A security suite where a second account tries to read and edit the first account's data through direct API requests | Disable the affected endpoint, fix the policy, and add a regression test |
| 4 | Corrupted rankings (two open sessions or a dropped connection could save a partial or outdated order) | Low | High | Each save goes through one Supabase database function that checks the list hasn't changed since it was loaded and writes the whole order at once | Concurrent-session, cancel, interrupted-save, and offline tests in week 5; a check for duplicate positions | Reject the save, keep the last valid order, and prompt the user to retry |
| 5 | Mobile build or distribution blocked (TestFlight needs a paid Apple Developer account and Google Play needs a developer account; no EAS build run yet) | Medium | High | Set up both store accounts and run first EAS builds, a TestFlight upload, and a Play internal-testing upload in week 1; use Expo Go day to day | A CI build fails or a store upload is rejected | Test in Expo Go, the iOS Simulator, and the Android emulator while fixing the build; lend team phones to testers |

**Status of risk 2.** Large lists are measured (#64; the tables are in [testing](testing.md#ranking-large-lists)): placing one film takes at most 10 comparisons even at 1,000 films, so list length alone isn't the risk. Building a list from nothing is: 100 films take 480–573 comparisons. Tiers (#60) cut each placement by about 1.6 comparisons on a long list and skip (#43) helps with hard pairs, but a big import still means hundreds of questions, so the 100-per-hour matchup limit in #14 should be revisited. Still to measure with users: how many comparisons people put up with in a session (#38).

**Changes since the requirements document.** That document listed one risk: whether ranking stays consistent for a user with 12 movies versus 100+. We lowered it, because binary insertion works the same way at any list size; only the number of comparisons grows, which risk 2 now covers. Risks 1, 3, 4, and 5 are new, and risk 5 comes from switching to a mobile app.

**Status of risk 1.** Resolved for the first demo. Search uses TMDB through the `search-movies` Edge Function, with the token kept in Supabase secrets. The About screen shows the attribution TMDB's non-commercial terms require. The CI provider check is not built yet.

**External feedback.** Weeks 2, 6, and 8 with 3, 5, and 5 outside users. Measure against the 4-of-5-in-3-minutes target and file the top findings as issues.

### Schedule

| Milestone | Week | Goal |
| --- | --- | --- |
| M1 | 1 | Repo, CI, schema, sample data, first TestFlight and Play internal-testing builds |
| M2 | 2 | Mockup tested with 3 users |
| M3 | 4 | UC1–3 work end to end |
| M4 | 5 | MVP complete |
| M5 | 6 | MVP tested with 5 users |
| M6 | 7 | Fixes done; README verified |
| M7 | 8 | Final release; retest with 5 users |

Tasks are one person-week each unless noted; dependencies follow the semicolon.

| Week | Tasks |
| --- | --- |
| 1 | CI and mobile build setup, and the mockup (Nathan, 0.5 each). Schema design (Alex). Sample films (Lucas). Comparison-screen prototype (Pavan). Sign-up screen (David). |
| 2 | UC1 happy path (David; schema). UC2 on sample data (Lucas; schema, films). Ranking engine (Pavan; prototype). Data layer (Alex; schema). Mockup test (Nathan, 0.5; mockup). |
| 3 | UC1 errors and RLS test (David; UC1). Live provider (Lucas; UC2). UC3 happy path (Pavan; UC2, engine, data layer). Review API (Alex; data layer). E2E tests for UC1–2 (Nathan; UC1, UC2). |
| 4 | UC5 (Alex; review API). UC3 edge cases (Pavan; UC3). UC4 (Lucas; UC3). Screen-reader support (David; UC1). E2E test for UC3 (Nathan; UC3). |
| 5 | UC5 errors (Alex). Atomic saves (Pavan; UC4). Search errors (Lucas). API bypass tests (David). Concurrency tests (Nathan; atomic saves). |
| 6 | 5-user test (Nathan; M4). Bug fixes (everyone else; M4). |
| 7 | Feedback fixes (everyone else; week 6 test). README and outsider setup test (Nathan; M4). |
| 8 | 5-user retest (Nathan; week 7 fixes). Final fixes and release (everyone else). |

### Test plan and bugs

We test every MVP use case (UC1–5), including its exceptions, and every non-functional requirement. Each one maps to at least one suite below, which is why the plan is sufficient.

#### Test automation and CI

- **Framework:** Jest with `ts-jest`. Jest is Expo's default and works with React Native Testing Library.
- **Adding a test:** create a `*.test.ts` file next to the code and run `npm test`. Jest finds it automatically. See `docs/testing.md`.
- **CI:** GitHub Actions runs `.github/workflows/ci.yml`. We chose it because the code and reviews are already on GitHub, and results show on the pull request.
- **What CI runs:** all Jest unit tests, the database tests, app type-checking and lint, a type check of the `search-movies` Edge Function, a check of TMDB's live response format, and the Python prototype's tests. Maestro, accessibility, and usability tests run outside CI (see below).
- **Triggers:** opening or updating a pull request, and every push to `main`. A failing required check blocks the merge.
- **Protecting `main`:** the "Protect main" repository ruleset requires a pull request and the Jest, app, database, and Edge Function checks to pass before merging, and it blocks force-pushes and deleting the branch. It requires no approvals, so authors can merge their own PRs. The one review per PR in our process is a team rule that GitHub doesn't enforce. The Python prototype check isn't required, so the prototype can be removed without blocking merges. The TMDB format check isn't required either, so a TMDB outage can't block merges.

#### Suites

- **Unit tests (Jest):** the ranking engine (insertion, cancel, first movie, no duplicates) and input validation. Run on every PR.
- **Database tests (psql against Postgres in CI):** migrations, the seed and demo script, `save_ranking`, and row-level security, including a second account trying to read and change the first one's data. Run on every PR; see `docs/testing.md`.
- **System tests (Maestro on the iOS Simulator and Android emulator), run before each tester release:**
  - Use cases: one happy-path and one exception test per use case.
  - Security: a second account tries to access the first account's data.
  - Data integrity: cancel, interrupted save, and simultaneous sessions.
  - Accessibility: a VoiceOver and TalkBack pass on every MVP flow.
- **Usability tests:** 3, 5, and 5 outside users in weeks 2, 6, and 8. Target: 4 of 5 rank a movie within 3 minutes without help.

Every bug is filed in GitHub Issues with reproduction steps and labels for severity and use case. Bugs are triaged weekly, and each fix gets a regression test.

### Documentation plan

| Document | Audience | Contents | Owner, due |
| --- | --- | --- | --- |
| In-app help | Users | First-run tips for adding and ranking a movie (shown on an empty My List); a short FAQ explaining common errors (About → Help and FAQ, `app/src/app/help.tsx`) | David, week 7 |
| [User guide](user-guide.md) | Users | Searching, ranking and re-ranking, reviews, removing movies, friends, common errors, and reporting bugs | Alex, week 8 |
| README | Developers | Installing Expo, running the app in the iOS Simulator and Android emulator, setting up Supabase, loading sample movies, shipping TestFlight and Play builds; verified by someone outside the team on a clean machine | Nathan, week 7 |
| Architecture notes | Developers | Main components, the data model, and RLS policies | Alex, week 6 |
| Contributing guide | Team | Branch naming, PR review rules, and how to file bugs | Nathan, week 2 |
| Admin notes | Maintainers | Managing Supabase, rotating API keys, handling movie-provider limits | Lucas, week 7 |

Any PR that changes setup or behavior also updates the relevant doc.

## 7. Software architecture

### 7.1 Major components

- **Mobile app (React Native + Expo, iOS and Android):** sign up and sign in, movie search, the watched list, ranking by picking between two movies, and reviews.
- **Ranking engine (TypeScript, runs inside the app):** chooses the next pair to show, records each pick, and works out the movie's final position. Running on the phone keeps every tap instant. The database checks the final order before saving it (see 7.5).
- **Authentication (Supabase Auth):** sign up, sign in, and login tokens. Encore never stores or sees passwords. Password reset works with a code sent by email.
- **Movie search (Supabase Edge Function `search-movies`, Deno + TypeScript):** checks the caller's login token, searches TMDB, saves the results to `movies`, and returns them. If TMDB fails, it searches the movies already saved.
- **Database (Supabase Postgres):** profiles, movies, watched lists with each movie's rank position, and reviews. The app reads and writes it with the user's login token, so RLS on every table and the `save_ranking` function are the security boundary. Only the Edge Function can write `movies`.
- **Movie data (TMDB):** titles, years, and posters.
- **CI (GitHub Actions):** builds and runs the tests on every pull request.
- **Encore API (Node.js + TypeScript, deferred):** our own server, planned for the server-side ranking re-check and rate limits. It isn't built; see 7.5.

```mermaid
flowchart LR
    App[Mobile app<br/>React Native + Expo<br/>ranking engine] -->|sign up, sign in| Auth[Supabase Auth]
    App -->|reads and writes<br/>with login token| DB[(Supabase Postgres<br/>RLS on every table,<br/>save_ranking)]
    App -->|search with login token| Fn[search-movies<br/>Edge Function]
    Fn -->|verify token| Auth
    Fn -->|search, popular| TMDB[TMDB]
    Fn -->|save results| DB
```

### 7.2 Interactions

- **App → Supabase Auth:** sign up with email, password, and username; a database trigger creates the profile.
- **App → Database:** reads and writes the watched list and reviews with the login token attached. RLS limits each user to changing their own rows.
- **App → `save_ranking`:** sends the whole new order. The function locks the user's rows, checks that the order is complete and contains only their watched movies, and rewrites every position in one transaction, so a ranking either fully saves or changes nothing. If the list changed elsewhere, it fails with `40001` and the app restarts the comparison.
- **App → `search-movies`:** sends the search text with the login token attached.
- **`search-movies` → Supabase Auth:** verifies the token, so only signed-in users can search.
- **`search-movies` → TMDB:** title search, or popular movies for an empty search.
- **`search-movies` → Database:** saves the results to `movies` with the admin key and returns rows with Encore's own IDs.

### 7.3 Data storage

All data is stored in Supabase.

| Table | Stores |
| --- | --- |
| `profiles` | Username |
| `movies` | Title, year, poster, director, TMDB rating, and TMDB ID |
| `watched_movies` | Which movies each user has watched, with each one's rank position and tier |
| `reviews` | Review text and timestamps; one per user/movie pair |
| `follows` | Who added whom as a friend; two people are friends when each has added the other |
| `review_comments` | Comments on reviews: the review they belong to, the author, the text, and timestamps |

The migrations in `supabase/migrations/` implement:
- the tables `profiles`, `movies`, `watched_movies` (which also holds each movie's rank position and tier: `loved`, `okay`, or `disliked`), and `reviews`;
- `movies.director`, filled in from TMDB's credits by the `search-movies` function for films on someone's list, and `null` until then or when TMDB has none (see [movie search](movie-search.md#directors));
- `movies.vote_average` and `movies.vote_count`, TMDB's audience rating, saved by the `search-movies` function and shown in search results;
- a trigger that creates a profile at sign-up;
- `save_ranking`, the atomic save, which rewrites a user's whole order and each movie's tier in one statement after checking it against the saved list and checking that loved movies come first, then okay, then disliked;
- `reviews.visibility` (#15): `'friends'` (the default) lets the author and their friends read a review, and `'public'` lets every signed-in user read it. The author chooses per review. Reviews written before this existed became `'friends'`. `is_friend(other)` is the shared check for "the caller and `other` have each added the other";
- `review_comments` (#41): comments on a review, readable and writable by anyone who can read that review (checked through `reviews`' own RLS), editable and deletable only by their author, and deleted with the review. Only the text can be edited;
- `follows` (stretch goal, #39 and #40), with row-level security so people see only the adds they made or received, and a read-only policy on `watched_movies` that shows a user's list and ranking to people they're friends with. Writes to `watched_movies` stay owner-only, and the app filters its own list by user ID because RLS alone would now also return friends' rows.

Matchup rate limits are not in them yet. The planned genre, display name, and separate rankings table were dropped: rank position lives on `watched_movies`.

### 7.4 Assumptions

- Mobile only (iOS and Android); no web version for now.
- Free tiers of Supabase, Expo/EAS, and TMDB are enough.
- We don't build our own login.
- The movie catalog we cache isn't huge.

### 7.5 Architecture decisions

- **The app calls Supabase directly; the Encore API is deferred (decided for the beta, #16).** The original plan sent every request through our own API. Instead, the server side is the `search-movies` Edge Function plus RLS and database functions in Postgres. This covers every MVP use case with less to host and keep running. The API comes back when the server-side ranking re-check or rate limits need it; then only `app/src/services` changes.
- Run the ranking engine in the app for instant feedback. `save_ranking` checks that an order is complete and contains only the caller's watched movies, but doesn't replay comparisons yet; that re-check is the main reason to build the API.
- Keep TMDB behind the Edge Function, so the TMDB key never ships in the app and search results are saved for when TMDB is unavailable.
- **Who can read a review (#15):** each review's author chooses Friends (the default) or Everyone. Friends-only by default means nothing is shown to strangers unless its author opts in, and existing reviews were made friends-only for the same reason. Rankings stay friends-only with no public option. Anyone who can read a review can comment on it, and only a comment's author can edit or delete it, so a review's author can't remove other people's comments (#41). If a public review becomes friends-only, its existing comments stay and are readable by whoever can still read the review; a commenter who can no longer read it can't add more but can still delete their own.

## 8. Software design

The repository has two top-level code folders: `app/` (Expo app) and `supabase/` (database and movie search). A third, `server/` (Encore API and ranking re-check), is deferred (see 7.5). In the app, screens call hooks and hooks call services. There is one screen per use case area: sign in and sign up, my movies, search, ranking, and reviews, plus the social screens: friends, a friend's page, and a movie's page (your rank and review, friends' ranks and reviews, and public reviews, #40), and a review's comment thread (#41). Following the Expo template, app code lives under `app/src/`. Routes are in `app/src/app/`, and the folders below are `app/src/components`, `app/src/hooks`, and `app/src/services`. The ranking engine is in `app/src/ranking`.

- **Components (`app/components`):** a few shared display components (`MovieCard`, `ComparisonPair`, `RankedList`, `ErrorBanner`) that render data and collect input.
- **Hooks (`app/hooks`):** one per screen (`useSession`, `useMovieSearch`, `useMyMovies`, `useRanking`, `useReview`). Each holds the screen's state, calls services, and handles loading, errors, and retries.
- **Services (`app/services`):** one typed client per backend resource (`authService`, `movieService`, `watchedService`, `reviewService`, `rankingApi`), sharing types generated from the database schema.
- **Ranking service (`server/src`, deferred):** decides where each movie goes in a user's list. It first checks who is making the request and that the request makes sense. `RankingService` runs the comparison exchange and saves the final position; `RankingSession` picks the next pair and where the new movie belongs; `RankingRepository` reads and saves rankings.
- **Supabase (`supabase/`):** migrations create the tables and the rules for who can see what. The `search-movies` Edge Function (`supabase/functions/search-movies`) looks up movies on TMDB for the app and saves them to `movies`. If TMDB fails, it searches the movies already saved.

### Ranking algorithm

Maintain a best-to-worst list made of three tiers: every movie the user loved, then every movie they thought was okay, then every movie they didn't like. To add a movie, first ask its tier; the search only covers that tier's part of the list, and an empty tier places the movie with no comparisons. Within the tier, compare it with the middle movie of the remaining interval. If the user prefers the new movie, search the better half; otherwise search the worse half. Insert when one position remains. For `n` ranked movies this takes at most `ceil(log2(n + 1))` comparisons: up to 4 for 12 movies and up to 7 for 100; an empty list needs none. Canceling leaves the stored ranking unchanged. Re-ranking removes the movie from its position and repeats insertion into the remaining list, starting with the tier question.

**Skip (#43).** When a pair is too close to call, the user can skip it. The next opponent is the unskipped movie nearest the middle of the interval (middle + 1, then − 1, then + 2, …), and the interval narrows around whichever movie was shown. If every movie left in the interval has been skipped, the new movie goes in the middle of it. A skip can leave the movie one place away from where perfect answers would put it, always beside a movie it was never compared with.

**Score (#60).** Each ranked movie has a 0.0–10.0 score from its tier and its place in the tier: loved movies score 6.7–10.0, okay 3.4–6.6, and disliked 0.0–3.3. A tier's best movie gets the top of the band and its worst the bottom, with the rest evenly spaced, rounded to one decimal; a tier of one gets the top. The score is computed in the app (`app/src/ranking/score.ts`) from the saved order, so it's never stored and can't go stale. Rankings saved before tiers were split into thirds of each list by the `ranking_tiers` migration.

The Python prototype in `prototype/` explores this algorithm and tests every insertion position for list sizes 0 through 128. It is a reference for the TypeScript engine, not application code.

## 9. Coding guidelines

- **TypeScript:** [Google TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html), chosen because it is written for TypeScript and has clear rules that make review easier. Enforced with Google's `gts` package (ESLint, typescript-eslint, and Prettier).
- **React and JSX:** [Airbnb React/JSX Style Guide](https://airbnb.io/javascript/react/) for component naming, JSX formatting, props, and list keys. Skip its rules for class components, `.jsx` files, and PropTypes, since we use function components and TypeScript. Enforced by adding `eslint-plugin-react` and `eslint-plugin-react-hooks` on top of `gts`. Where the two guides conflict, such as default exports, follow Google's guide.

## Changes from the original plan

What we built differs from the plan above in these ways:
- **No Encore API server.** The app calls Supabase directly. Row-level security, the `save_ranking` database function, and the `search-movies` Edge Function do the server-side work (see 7.5), so the Express vs. Fastify question never came up.
- **Ranking:** binary insertion into one ordered list, not Elo, with re-ranking (UC4). Each ranking starts with a tier question (loved it, okay, didn't like it), a too-close pair can be skipped, and every ranked film shows a 0.0–10.0 score (see the ranking algorithm in section 8). Search can also file a film under a tier with no comparisons, to rank it exactly later.
- **The atomic save is a database function.** `save_ranking` locks the user's rows, checks the whole order, and rewrites it in one transaction; there is no API transaction.
- **Offline:** comparisons run on the phone, but loading the list and saving the ranking need a connection. Nothing is queued offline.
- **No email verification.** Sign-up signs the user in right away. Password reset emails a code, which reaches only members of the team's Supabase organization until we have our own email server.
- **Movie data comes from TMDB,** not IMDb, through the Edge Function, with a 50-film starter catalog in `seed.sql`.
- **Stretch goals built:** friends (two people are friends once each has added the other), each friend's ranking and reviews, per-review visibility (Friends or Everyone, #15), comments on reviews, and a movie page with friends' ranks and reviews. Personalized recommendations were not built.
- **Added from feedback:** director and TMDB rating in search, search by actor or director, typo suggestions, a poster grid for My List, a progress bar while ranking, first-run tips, an in-app FAQ and user guide, password reset, and a sign-out confirmation.
- **Not done:** the matchup rate limit (#14), the review content filter (#33), TestFlight and Play builds (#10), a production Supabase project (#11), Maestro end-to-end tests (#17), and the 5-user usability sessions (#19). Feedback came instead from a user-study walkthrough (issues labeled `user-study`) and the course peer review (#65–#82). The app runs in Expo Go.

## Open questions

These are places where the team document disagrees with itself or leaves a choice open. Resolve them in Google Docs and update this section.

- **Web leftovers.** The team document's accessibility requirement (section 4) still asks for keyboard use with visible focus. This file rewrites it for mobile (VoiceOver and TalkBack). The revised pitch's technical approach (section 2) also still says a React frontend deployed on Vercel with the IMDb API, which contradicts the Expo app and TMDB in the same section. This file keeps Expo and TMDB.
- **Where decisions live.** Section 1 says decisions go in a shared Word doc; section 6 says Google Docs.
- **iOS-only wording.** The team document says iOS throughout (TestFlight, VoiceOver, iOS Simulator). This file says iOS and Android, since Expo builds both; the team document should be updated to match, and the team needs a Google Play developer account and an Android test device.
- **Use-case owners.** Section 3's owners don't match the schedule or the roles:
  - UC2 (find a movie) lists Pavan, but Lucas owns search and builds UC2 in week 2.
  - UC3 (rank) lists Lucas, but Pavan owns ranking and builds UC3 in week 3.
  - UC4 (re-rank) lists Nathan, but the schedule gives it to Lucas in week 4.
