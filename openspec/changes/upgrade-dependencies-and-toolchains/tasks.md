# Tasks

## 1. Тулчейны и конфигурация CI

- [x] 1.1 Обновить версию Rust до `1.100.0` в `rust-toolchain.toml`, `.github/workflows/build.yml` и `.github/workflows/release.yml` и проверить через `rustc --version`, что активен `1.100.0`
- [x] 1.2 Обновить версию Node.js до `26.13.1` в `.github/workflows/build.yml` и `.github/workflows/release.yml`, актуализировать требования окружения в `AGENTS.md` и проверить синтаксис YAML

## 2. Зависимости фронтенда

- [x] 2.1 Обновить минорные и патч-версии в `package.json` (`svelte`, `@sveltejs/*`, `svelte-check`, `vite`, `vitest`, `@playwright/test`, `@tauri-apps/*`, `@toast-ui/editor`, `@types/node`), перегенерировать `package-lock.json` и проверить прохождение `npm run check` и `npm test`
- [x] 2.2 Обновить мажорные dev-зависимости `jsdom` (`^31.0.1`) и `@testing-library/jest-dom` (`^8.0.0`) (оставив `typescript` на `^6.0.3` для совместимости с `@sveltejs/kit` и `svelte-check`), при необходимости адаптировать `tsconfig.json`, `src/test/setup.ts` и исходники/тесты и убедиться в прохождении `npm run check`, `npm test` и `npm run build`
- [x] 2.3 Обновить браузер Playwright (`npx playwright install chromium`) и убедиться в прохождении E2E-тестов `npm run test:web`

## 3. Зависимости бэкенда (Rust)

- [x] 3.1 Выполнить `cargo update --manifest-path src-tauri/Cargo.toml` для обновления совместимых версий (`tauri 2.12.7`, `tauri-build 2.7.6`, `tauri-plugin-*`, `tokio 1.54.1`, `opus-pure 0.2.5`, `shine-rs 0.1.6` и др.) и убедиться в прохождении `cargo check --locked --manifest-path src-tauri/Cargo.toml --bin gigaam-desktop` и `cargo test --locked --manifest-path src-tauri/Cargo.toml --lib`
- [x] 3.2 Обновить в `src-tauri/Cargo.toml` крейты `sha2` (`0.11`), `rand` (`0.10`), `sysinfo` (`0.40`) и `keyring` (`4.2`), адаптировать вызовы в `diarization.rs`, `drive_outbox.rs`, `gguf_runtime.rs`, `streaming.rs`, `summarization.rs` и смежных модулях и убедиться в прохождении `cargo test --locked --manifest-path src-tauri/Cargo.toml --lib`
- [x] 3.3 Обновить в `src-tauri/Cargo.toml` крейты `rusqlite` (`0.43`), `rubato` (`5.1`) и `ort` (`2.0.0-rc.15`), адаптировать вызовы в `storage.rs`, `drive_outbox.rs`, `pipeline.rs`, `streaming.rs`, `diarization.rs` и тестах и убедиться в прохождении `cargo test --locked --manifest-path src-tauri/Cargo.toml --lib`, `cargo test --locked --manifest-path src-tauri/Cargo.toml --test signal_fixtures` и `cargo test --locked --manifest-path src-tauri/Cargo.toml --features inference-spike --bin inference-spike`

## 4. Итоговая верификация

- [x] 4.1 Выполнить полный локальный набор проверок (`npm run check`, `npm test`, `npm run build`, `cargo check --locked`, `cargo test --locked --lib`, `cargo test --locked --test signal_fixtures`, `npm run tauri build -- --bundles nsis -- --locked`) и убедиться в успешной сборке NSIS-установщика и отсутствии новых предупреждений
