# UniRide Wiki — Schema & Agent Instructions

## Project Context

**UniRide** is a university ride-sharing iOS app built with SwiftUI + Firebase + Google Gemini AI.
Repository: https://github.com/MovilesGN01/GN1-Swift (branch: `develop`)
Language: Swift 5.9+, iOS 17+, Xcode 15+

---

## Directory Layout

```
VaultMoviles/
├── CLAUDE.md          ← this file — schema & agent rules
├── raw/               ← immutable source documents (never modify)
│   └── assets/        ← downloaded images referenced by sources
├── wiki/
│   ├── index.md       ← catalog of all wiki pages (update on every ingest)
│   ├── log.md         ← append-only chronological record
│   ├── overview.md    ← high-level project summary (always keep current)
│   ├── entities/      ← one page per model/data type (Ride, User, etc.)
│   ├── concepts/      ← one page per architectural pattern or technology
│   ├── features/      ← one page per app feature or user flow
│   └── sources/       ← one summary page per ingested source document
```

**Rule:** Never modify files under `raw/`. The wiki is entirely owned by the LLM.

---

## Page Conventions

### Frontmatter (YAML, required on every wiki page)
```yaml
---
title: Page Title
type: entity | concept | feature | source | overview
tags: [tag1, tag2]
related: [other-page.md, another.md]
source_count: 0          # only for entity/concept/feature pages
last_updated: YYYY-MM-DD
---
```

### Body structure
- Use `##` for top-level sections, `###` for subsections.
- Cross-link aggressively: `[[PageName]]` Obsidian-style or `[PageName](path/to/page.md)`.
- Mark contradictions with `> ⚠️ Contradiction: ...` blockquotes.
- Mark open questions with `> ❓ Open: ...` blockquotes.
- Mark stale/unverified claims with `> ⏳ Needs verification: ...`.

---

## Workflows

### 1. Ingest a new source
When the user drops a file into `raw/` and asks to ingest it:
1. Read the source file.
2. Discuss key takeaways with the user (ask if needed).
3. Create a summary page under `wiki/sources/`.
4. Create or update relevant `entities/`, `concepts/`, and `features/` pages.
5. Update `wiki/index.md` (add the new source page and any new entity/concept/feature pages).
6. Append an entry to `wiki/log.md` with format: `## [YYYY-MM-DD] ingest | <Title>`.
7. Touch `wiki/overview.md` if the new source changes the big picture.

### 2. Answer a query
When the user asks a question:
1. Read `wiki/index.md` to find relevant pages.
2. Read those pages.
3. Synthesize an answer with citations (`[PageName](path)`).
4. If the answer is substantial and reusable, offer to file it as a new wiki page.
5. Append an entry to `wiki/log.md`: `## [YYYY-MM-DD] query | <Question summary>`.

### 3. Lint the wiki
When the user asks for a health check:
- Find pages with no inbound links (orphans).
- Find cross-references that point to non-existent pages.
- Find contradictions between pages.
- Find concepts mentioned but lacking their own page.
- Suggest new sources or questions to fill gaps.
- Append: `## [YYYY-MM-DD] lint | <summary of findings>`.

### 4. Sync with repo
When the user asks to sync with the GitHub repo:
1. Fetch current file structure and key source files from the `develop` branch.
2. Update entity/concept/feature pages that have changed.
3. Note structural changes (new files, deleted files, renamed modules).
4. Log: `## [YYYY-MM-DD] sync | repo develop branch`.

---

## UniRide-Specific Taxonomy

### Entities (data models)
`User`, `Ride`, `RideRequest`, `RideHistory`, `UserAnalytics`, `WeatherData`

### Services (singletons)
`AuthService`, `FirestoreService`, `CloudFunctionsService`, `OpenWeatherMapService`,
`LocationService`, `LocationSearchService`, `QueueEstimationService`, `RideRankingService`,
`UserSession`, `AppFacade`

### ViewModels
`ActiveRideViewModel`, `AvailableRidesViewModel`, `ChatbotViewModel`, `CreateRideViewModel`,
`DriverRequestsViewModel`, `DriverRidesViewModel`, `MyRequestsViewModel`,
`PassengerRidesViewModel`, `RecommendationsViewModel`, `RideDetailViewModel`,
`RideInProgressViewModel`

### Views
`HomeView`, `RidesView`, `CreateRideView`, `RideDetailView`, `RideInProgressView`,
`ActiveRideView`, `DriverRequestsView`, `ProfileView`, `ChatView`, `LoginView`,
`RegisterDetailsView`, `RecommendationsView`, `CompleteRideView`, `RateRideView`,
`CommunityView`, `TabViewmain`

### Key Concepts
`MVVM`, `Firebase`, `SwiftUI`, `Firestore`, `CloudFunctions`, `GeminiAI`,
`WeatherForecasting`, `RideMatching`, `RealtimeListeners`, `SingletonPattern`

---

## Coding Conventions (for code snippets in wiki)
- Swift code blocks: ` ```swift `
- Firestore collection paths in backticks: `` `users/{userId}` ``
- Cloud Function names in bold: **`createRideRequest`**

---

## Index maintenance rules
- Every page in `wiki/` must have an entry in `index.md`.
- Entries format: `| [Title](path) | type | one-line description | YYYY-MM-DD |`
- Remove entries when pages are deleted.
- The index is the first file the LLM reads on any query.
