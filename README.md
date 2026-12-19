# Daniel Reyes

Software engineer and computer science graduate from UC Santa Cruz who enjoys solving hard problems. Kotlin is my main language and Android is where I have the most experience. I'm drawn to the parts of a system that are easy to get subtly wrong, like data correctness, sync behavior, and architecture that holds up as a project grows.

Currently looking for a full-time software engineering role. I'm open to Android, Kotlin backend, and general software engineering, and open to relocation.

---

### Tracker for Minifigures Series

An offline-first Android app for browsing and tracking LEGO® Collectible Minifigures. Shipped on Google Play, now open-sourced.

The interesting problems weren't in the UI. They were in keeping local and remote state consistent.

- **Incremental sync** against a persisted last-fetched timestamp, so the client pulls only what changed
- **Single-transaction upserts** using partial entity models, updating server-owned catalog data while preserving user state like collected, favorited, and wishlisted
- **SQLite triggers** enforcing invariants at the schema level, so the rules hold no matter which code path writes
- **Migration tests** with Room's `MigrationTestHelper`, verifying data survives every schema version

Kotlin · Jetpack Compose · Room · Coroutines & Flow · Hilt · WorkManager · Retrofit · Material 3

→ [TrackerForMinifiguresSeriesPublic](https://github.com/danielcoderman/TrackerForMinifiguresSeriesPublic)

### Series & Minifigure Catalog REST API

The backend the app talked to, which meant designing the sync contract from both sides. Normalized PostgreSQL schema with database-level triggers, per-IP rate limiting, and a transactional seeder with rollback support.

Node.js · Express · PostgreSQL · Sequelize

→ [SeriesMinifigCatalogRestApiPublic](https://github.com/danielcoderman/SeriesMinifigCatalogRestApiPublic)

### Open Source

My first open-source contribution was merged into [Thunderbird for Android](https://github.com/thunderbird/thunderbird-android), Mozilla's open-source email client with 1M+ downloads on Google Play.

- **[Sender identity fix (#11432)](https://github.com/thunderbird/thunderbird-android/pull/11432)** fixed a bug where an email edited as a new message silently used the account's default identity instead of the original sender identity. I root-caused the fallback in the message compose flow, extended identity matching to consider display name as well as email, and covered the new behavior with unit tests. Shipped in the Thunderbird 24 release.

---

### Reach me

[LinkedIn](https://linkedin.com/in/danielreyesp)
