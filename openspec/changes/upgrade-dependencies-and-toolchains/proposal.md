# Предложение: обновление библиотек и инструментов до актуальных стабильных версий

## Why

В проекте накопилось отставание по ряду зависимостей и инструментов сборки: в CI и `rust-toolchain.toml` закреплены предыдущие версии Rust (`1.99.0`) и Node.js (`24.11.1`), во фронтенде доступны минорные и мажорные обновления ключевых пакетов (включая `jsdom`, `@testing-library/jest-dom`, `svelte`, `vite`, `vitest`, `@tauri-apps/*`), а в Rust-бэкенде — как патч-обновления в рамках `Cargo.lock` (`tauri 2.12.7`, `tokio 1.54.1` и др.), так и новые мажорные версии/кандидаты в релиз (`rusqlite 0.43`, `rubato 5.1`, `keyring 4.2`, `rand 0.10`, `sysinfo 0.40`, `sha2 0.11`, `ort 2.0.0-rc.15`). Плановое обновление до актуальных стабильных релизов (без перехода на экспериментальные `alpha`-ветки вроде Tauri `3.0.0-alpha` и Node `27 alpha`, а также с сохранением `typescript ^6.0.3`, требуемого для `@sveltejs/kit` и `svelte-check`) снижает технический долг, подтягивает исправления безопасности и совместимости и удерживает окружение разработки и CI в актуальном состоянии.

## What Changes

- **Инструменты и CI:**
  - Обновить закреплённый тулчейн Rust с `1.99.0` до `1.100.0` в `rust-toolchain.toml`, `.github/workflows/build.yml` и `.github/workflows/release.yml` (при необходимости актуализировать `rust-version` в `src-tauri/Cargo.toml` и документацию в `AGENTS.md`).
  - Обновить версию Node.js в CI (`.github/workflows/build.yml`, `.github/workflows/release.yml`) и документации (`AGENTS.md`) с `24.11.1` до актуального LTS `26.13.1`.
- **Фронтенд (`package.json`, `package-lock.json`):**
  - **BREAKING**: обновить мажорные версии dev-зависимостей `jsdom` (`^29.1.1` → `^31.0.1`) и `@testing-library/jest-dom` (`^7.0.1` → `^8.0.0`) с адаптацией конфигурации/типов/тестов при необходимости (`typescript` остаётся на `^6.0.3`, так как `@sveltejs/kit 3.4.1` и `svelte-check 4.7.8` требуют JS compiler API из `typescript@^6.0.0`).
  - Обновить минорные и патч-версии всех остальных зависимостей и dev-зависимостей: `svelte` (`5.59.2`), `@sveltejs/kit` (`3.4.1`), `@sveltejs/adapter-static` (`4.0.1`), `@sveltejs/vite-plugin-svelte` (`7.3.2`), `svelte-check` (`4.7.8`), `vite` (`8.4.0`), `vitest` (`5.1.2`), `@playwright/test` (`1.65.1`), `@tauri-apps/api` (`2.12.5`), `@tauri-apps/cli` (`2.12.6`), `@tauri-apps/plugin-dialog` (`2.8.4`), `@tauri-apps/plugin-fs` (`2.7.1`), `@tauri-apps/plugin-opener` (`2.7.3`), `@toast-ui/editor` (`3.2.3`), `@types/node` (`26.6.11`).
- **Бэкенд (`src-tauri/Cargo.toml`, `src-tauri/Cargo.lock`):**
  - **BREAKING**: обновить мажорные версии и `rc`-релизы крейтов с адаптацией кода под изменения API: `rusqlite` (`0.37` → `0.43`), `rubato` (`0.16` → `5.1`), `keyring` (`3` → `4.2`), `rand` (`0.9` → `0.10`), `sysinfo` (`0.37` → `0.40`), `sha2` (`0.10` → `0.11`), `ort` (`2.0.0-rc.13` → `2.0.0-rc.15`).
  - Обновить все остальные зависимости до актуальных совместимых версий в `Cargo.lock` (`tauri 2.12.7`, `tauri-build 2.7.6`, `tauri-plugin-*`, `tokio 1.54.1`, `anyhow`, `serde_json`, `opus-pure 0.2.5`, `shine-rs 0.1.6` и транзитивные крейты).
  - Сохранить Tauri на стабильной ветке `2.x` (без перехода на `3.0.0-alpha.*`).

## Capabilities

### New Capabilities

<!-- Новые возможности системы не добавляются: обновление касается зависимостей и инструментов сборки. -->

### Modified Capabilities

<!-- Существующие требования спецификаций (`platform-support`) не меняются; в `.openspec.yaml` указано `skip_specs: true`. -->

## Impact

- Конфигурация и манифесты: `package.json`, `package-lock.json`, `src-tauri/Cargo.toml`, `src-tauri/Cargo.lock`, `rust-toolchain.toml`, `.github/workflows/build.yml`, `.github/workflows/release.yml`, `AGENTS.md`.
- Код фронтенда и тесты (`tsconfig.json`, `src/`, `tests/web/`): возможные правки совместимости с `jsdom 31` и `jest-dom 8`.
- Код бэкенда (`src-tauri/src/`, `src-tauri/tests/`): адаптация вызовов `rusqlite` (`storage.rs`, `drive_outbox.rs`), `rubato` (`pipeline.rs`, `streaming.rs`), `keyring` (`summarization.rs`), `rand`, `sysinfo` (`streaming.rs`), `sha2` (`diarization.rs`, `drive_outbox.rs`, `gguf_runtime.rs`), `ort` (`diarization.rs`, `pipeline.rs`).
- Внешнее поведение приложения и форматы данных пользователя не изменяются.
