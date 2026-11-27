# Tasks

## 1. Rust-бэкенд и зависимости

- [ ] 1.1 Удалить блок `#[cfg(target_os = "macos")] pub mod platform` из `src-tauri/src/live.rs`, заменить условие fallback-модуля на `#[cfg(not(target_os = "windows"))]` и обновить комментарий в `src-tauri/src/streaming.rs` (убрать упоминание macOS ScreenCaptureKit); проверить компиляцию `cargo check --manifest-path src-tauri/Cargo.toml --bin gigaam-desktop`.
- [ ] 1.2 Удалить секцию `[target.'cfg(target_os = "macos")'.dependencies]` (`screencapturekit`) и фичи `"apple-native"`, `"sync-secret-service"` у `keyring` в `src-tauri/Cargo.toml`, обновить `src-tauri/Cargo.lock` и проверить `cargo test --locked --manifest-path src-tauri/Cargo.toml --lib`.

## 2. Конфигурация Tauri и ресурсы macOS

- [ ] 2.1 В `src-tauri/tauri.conf.json` оставить в `bundle.targets` только `["nsis"]`, удалить `icons/icon.icns` из `bundle.icon` и удалить секцию `bundle.macOS`; проверить валидность JSON и конфигурацию сборкой `cargo check --locked --manifest-path src-tauri/Cargo.toml --bin gigaam-desktop`.
- [ ] 2.2 Удалить файлы `src-tauri/Entitlements.plist`, `src-tauri/Info.plist` и `src-tauri/icons/icon.icns`; убедиться, что в `src-tauri/` не осталось macOS-манифестов и иконок.

## 3. CI/CD-пайплайны

- [ ] 3.1 Удалить джобу `check-macos` из `.github/workflows/build.yml` и проверить, что `check-windows` остаётся единственной джобой проверки.
- [ ] 3.2 Удалить джобу `publish-macos` и упоминания macOS/Apple-секретов из `.github/workflows/release.yml`, сохранив `publish-windows`.

## 4. Актуализация документации и итоговая проверка

- [ ] 4.1 Обновить `README.md`, `docs/DEVELOPMENT.md`, `docs/MODEL.md`, `docs/ARCHITECTURE.md`, `docs/ARCHITECTURE.ru.md` и `docs/THIRD_PARTY_NOTICES.md`, удалив инструкции, требования и зависимости для macOS (оставив исторические файлы в `docs/releases/` без изменений); проверить поиском `rg`, что в актуальных документах и коде не осталось активных ссылок на macOS/ScreenCaptureKit.
- [ ] 4.2 Выполнить полную проверку Windows x64: `npm run check`, `npm test`, `npm run build`, `cargo test --locked --manifest-path src-tauri/Cargo.toml --lib`, `cargo test --locked --manifest-path src-tauri/Cargo.toml --test signal_fixtures`, `cargo test --locked --manifest-path src-tauri/Cargo.toml --features inference-spike --bin inference-spike` и `cargo check --locked --manifest-path src-tauri/Cargo.toml --bin gigaam-desktop`.
