# SQLite 1.2s Loading Optimization Report

Implemented changes:

- Home dashboard SQLite reads are capped to a 1.2 second total budget.
- Active vehicle, active trip preview, and recent trip previews load in parallel.
- Recent trip history uses lightweight preview parsing so large route geometry does not block Home.
- SQLite database opening is de-duplicated with a shared pending open future to prevent multiple simultaneous opens.
- SQLite performance PRAGMAs are applied best-effort: WAL, synchronous NORMAL, temp_store MEMORY.
- Indexes were added for station and route history timestamp reads.
- Lifecycle cleanup no longer performs a full active trip decode during startup; it uses a 1.2s preview timeout.

Important: No app can guarantee every SQLite operation finishes under 1.2 seconds on every phone and every data size. This build guarantees the Home/dashboard UI will not wait more than 1.2 seconds for SQLite-backed data. Heavy SQLite work continues as best-effort background loading.

Gradle files were not modified.
