# Design

## Context

Мотивация и состав обновления описаны в `proposal.md`. Проект представляет собой Tauri 2 + SvelteKit 5 + Rust-приложение (только Windows x64), с жёстко закреплёнными версиями тулчейна в `rust-toolchain.toml`, `.github/workflows/build.yml` и `.github/workflows/release.yml`, а также с локальной проверкой типов (`npm run check`), unit-тестами (`npm test`, `cargo test --lib`, `cargo test --test signal_fixtures`) и E2E-тестами Playwright (`npm run test:web`).

## Goals / Non-Goals

**Goals:**
- Перевести инструменты (Rust `1.100.0`, Node.js `26.13.1` LTS) и все зависимости фронтенда и бэкенда на актуальные стабильные версии (плюс `ort 2.0.0-rc.15` в текущей `2.0.0-rc` ветке).
- Выполнить обновление поэтапно (тулчейны → фронтенд → бэкенд), чтобы изолировать и быстро диагностировать возможные breaking changes.
- Сохранить прохождение всех проверок (`npm run check`, `npm test`, `npm run test:web`, `npm run build`, `cargo check`, `cargo test --lib`, `cargo test --test signal_fixtures`, `cargo test --features inference-spike --bin inference-spike`).

**Non-Goals:**
- Переход на `alpha`/экспериментальные ветки (`tauri 3.0.0-alpha.*`, `Node.js 27 alpha`).
- Изменение функционального поведения, форматов SQLite/экспорта или добавление новых фич.
- Обновление вендорного `vendor/wasapi` или моделей ONNX/GGUF.

## Decisions

### 1. Стабильная ветка Tauri 2.x и LTS Node.js без alpha-релизов
- **Решение:** оставить Tauri на ветке `2.x` (`2.12.7` / `@tauri-apps/* 2.12.x`) и использовать Node.js `26.13.1` LTS вместо `tauri 3.0.0-alpha.*` и `Node 27 alpha`.
- **Обоснование:** `alpha`-версии несут нестабильные API и риск блокирующих регрессий в релизной сборке NSIS.
- **Альтернатива:** переход на `3.0.0-alpha` отклонён пользователем на этапе уточнения требований.

### 2. Поэтапное обновление: Тулчейны → Фронтенд → Бэкенд
- **Решение:**
  1. Сначала обновить версии Rust (`1.100.0`) и Node.js (`26.13.1`) в `rust-toolchain.toml`, `.github/workflows/build.yml`, `.github/workflows/release.yml` и документации (в локальном окружении активен Rust `1.100.0`; локальная проверка фронтенда допускает установленный LTS Node.js `24.x`/`26.x`).
  2. Затем обновить npm-зависимости: сначала минорные/патч-релизы и `@tauri-apps/*`, затем мажорные (`jsdom 31`, `@testing-library/jest-dom 8`, оставив `typescript ^6.0.3` из-за требования JS compiler API в `@sveltejs/kit` и `svelte-check`) с проверкой `npm run check`, `npm test`, `npm run test:web`, `npm run build`.
  3. Далее обновить Rust-зависимости в `src-tauri/Cargo.toml`: сначала `cargo update` для совместимых версий, затем поочерёдно мажорные/RC-крейты (`sha2 0.11`, `rand 0.10`, `sysinfo 0.40`, `keyring 4.2`, `rusqlite 0.43`, `rubato 5.1`, `ort 2.0.0-rc.15`) с адаптацией затронутых модулей (`storage.rs`, `drive_outbox.rs`, `pipeline.rs`, `streaming.rs`, `summarization.rs`, `diarization.rs`, `gguf_runtime.rs`).
- **Обоснование:** при одновременном подъёме всех мажорных версий сложно отделить ошибки компиляции/тестов одного пакета от другого.
- **Альтернатива:** единовременный `npm update` + обновление всего `Cargo.toml` за один шаг — отклонено из-за высокой стоимости отладки.

### 3. Совместимость `ort` и `rusqlite` без изменения схемы БД и форматов моделей
- **Решение:** при обновлении `ort` (`2.0.0-rc.13` → `2.0.0-rc.15`) и `rusqlite` (`0.37` → `0.43`, с `bundled` SQLite) сохранить текущие модели ONNX и схему `gigaam.sqlite3` без миграций формата.
- **Обоснование:** пользовательские данные и уже скачанные модели должны продолжать работать без повторной загрузки или миграции.

## Risks / Trade-offs

- **[Breaking changes в jsdom 31 / jest-dom 8]** → Поэтапная проверка `npm run check` и `npm test` сразу выявит несовместимые типы или DOM-полифиллы в `src/test/setup.ts`.
- **[Изменения API в `rubato 5.1`, `rusqlite 0.43`, `keyring 4.2`, `rand 0.10`, `sysinfo 0.40`, `sha2 0.11`, `ort 2.0.0-rc.15`]** → Обновление крейтов группами с немедленным запуском `cargo check` и `cargo test --lib`; при критической несовместимости конкретного крейта (например, неподдерживаемый target в `ort-sys`) зафиксировать точную причину и откатить только проблемный крейт, если блокер внешний.
- **[Недоступность сети при сборке `ort-sys` в изолированном окружении]** → На этапе `apply` запускать `cargo check` / `cargo test` с доступом к сети (или предварительно закэшированными артефактами `ort-sys`) и проверять итоговую сборку `npm run tauri build -- --bundles nsis -- --locked`.
- **[Playwright и новые браузеры при обновлении `@playwright/test`]** → После обновления `@playwright/test` обязательно выполнить `npx playwright install chromium` перед `npm run test:web`.
