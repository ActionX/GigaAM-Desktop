# Design: Удаление поддержки macOS

## Context

См. [proposal.md](proposal.md) для мотивации и перечня изменений. В текущей кодовой базе поддержка macOS присутствует точечно в Rust-бэкенде (`src-tauri/src/live.rs`, `src-tauri/Cargo.toml`), конфигурации Tauri (`src-tauri/tauri.conf.json`, `Entitlements.plist`, `Info.plist`, `icons/icon.icns`), CI/CD (`.github/workflows/build.yml`, `.github/workflows/release.yml`) и документации (`README.md`, `docs/`). Во фронтенде (`src/`) платформозависимого кода под macOS нет.

## Goals / Non-Goals

**Goals:**
- Полностью удалить код, зависимости, ресурсы, конфигурацию бандлинга и CI/CD-пайплайны для macOS.
- Зафиксировать Windows x64 как единственную поддерживаемую десктопную платформу в коде, конфигах и актуальной документации.
- Сохранить работоспособность всех сборок и тестов на Windows x64.

**Non-Goals:**
- Изменение логики Windows WASAPI-захвата, очереди распознавания или UI.
- Изменение исторических заметок о прошлых релизах в `docs/releases/v0.*.md`.
- Ограничение экспериментального браузерного режима (`npm run dev`), который работает в браузере.

## Decisions

1. **Упрощение условной компиляции в `src-tauri/src/live.rs`**
   - **Решение:** Удалить весь блок `#[cfg(target_os = "macos")] pub mod platform` (строки 1248–1374) и изменить условие fallback-модуля с `#[cfg(not(any(target_os = "windows", target_os = "macos")))]` на `#[cfg(not(target_os = "windows"))]`. Также обновить комментарий в `src-tauri/src/streaming.rs`, убрав упоминание macOS ScreenCaptureKit.
   - **Альтернатива:** Полностью удалить fallback-модуль и добавить `compile_error!` для не-Windows. Отклонено, так как fallback-модуль сохраняет единый контракт API и не мешает статическому анализу вне Windows.

2. **Очистка `src-tauri/Cargo.toml` и обновление `src-tauri/Cargo.lock`**
   - **Решение:** Удалить секцию `[target.'cfg(target_os = "macos")'.dependencies]` (зависимость `screencapturekit`), а у `keyring` оставить только `features = ["windows-native"]` (убрав `apple-native` и `sync-secret-service`). После этого обновить `src-tauri/Cargo.lock` так, чтобы `cargo check --locked` и `cargo test --locked` проходили.
   - **Альтернатива:** Оставить `apple-native` в `keyring` как неиспользуемую на Windows фичу. Отклонено по требованию полного удаления macOS-зависимостей.

3. **Очистка конфигурации и ресурсов Tauri**
   - **Решение:** В `src-tauri/tauri.conf.json` оставить в `bundle.targets` только `["nsis"]`, удалить `icons/icon.icns` из `bundle.icon` и удалить секцию `bundle.macOS`. Удалить файлы `src-tauri/Entitlements.plist`, `src-tauri/Info.plist` и `src-tauri/icons/icon.icns`.

4. **Удаление macOS из CI/CD и документации**
   - **Решение:** Удалить джобу `check-macos` из `.github/workflows/build.yml` и джобу `publish-macos` (вместе с комментариями про Apple-секреты) из `.github/workflows/release.yml`. Обновить `README.md`, `docs/DEVELOPMENT.md`, `docs/MODEL.md`, `docs/ARCHITECTURE.md`, `docs/ARCHITECTURE.ru.md` и `docs/THIRD_PARTY_NOTICES.md`. Исторические файлы `docs/releases/*.md` и `docs/ROADMAP_RESULT.md` не изменять.

## Risks / Trade-offs

- **Обновление `Cargo.lock` без сети или с устаревшим кешем** → При реализации выполнить `cargo check` / `cargo update` для перегенерации `Cargo.lock` и обязательно проверить команды с `--locked`.
- **Поломка YAML-синтаксиса в `.github/workflows/`** → После удаления джоб проверить структуру workflow и убедиться, что `check-windows` и `publish-windows` остались валидными и не зависели от удалённых джоб.
