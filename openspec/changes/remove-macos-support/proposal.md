# Proposal: Удаление поддержки macOS и фиксация Windows x64 как единственной платформы

## Why

Поддержка macOS в GigaAM Desktop создаёт лишнюю нагрузку на CI/CD, сборку и сопровождение (отдельные раннеры `macos-26`, зависимость от `screencapturekit` и Xcode 26+, проблема с запуском unit-тестов из-за `libswift_Concurrency`, необходимость Apple-сертификатов и нотаризации для релизов), при этом целевой и фактически проверяемой платформой проекта является Windows x64. Удаление кода, зависимостей, конфигураций и пайплайнов macOS приведёт кодовую базу и инфраструктуру в соответствие с фактической стратегией поддержки «только Windows x64».

## What Changes

- **BREAKING**: Удаление поддержки macOS (Apple Silicon / `aarch64-apple-darwin`) из бэкенда, конфигурации сборки и CI/CD-пайплайнов; приложение официально и технически поддерживает только Windows x64 (`x86_64-pc-windows-msvc`).
- Удаление macOS-реализации модуля захвата звука (`#[cfg(target_os = "macos")] pub mod platform` на базе `screencapturekit`) из `src-tauri/src/live.rs`; все не-Windows платформы будут попадать в fallback-модуль, возвращающий ошибку неподдерживаемой платформы.
- Удаление macOS-зависимостей и фич из `src-tauri/Cargo.toml` (`[target.'cfg(target_os = "macos")'.dependencies]` со `screencapturekit`, фича `apple-native` у `keyring`, а также неиспользуемая для Windows-only `sync-secret-service` при необходимости — оставить `windows-native`) и обновление `src-tauri/Cargo.lock`.
- Удаление macOS-конфигурации бандлинга из `src-tauri/tauri.conf.json` (`"dmg"`, `"app"` в `bundle.targets`, секция `bundle.macOS`, `icons/icon.icns` в `bundle.icon`), а также удаление файлов `src-tauri/Entitlements.plist`, `src-tauri/Info.plist` и `src-tauri/icons/icon.icns`.
- Удаление джоб `check-macos` из `.github/workflows/build.yml` и `publish-macos` (включая упоминания macOS в комментариях) из `.github/workflows/release.yml`.
- Актуализация документации (`README.md`, `docs/DEVELOPMENT.md`, `docs/MODEL.md`, `docs/ARCHITECTURE.md`, `docs/ARCHITECTURE.ru.md`, `docs/THIRD_PARTY_NOTICES.md`) с удалением инструкций по сборке, запуску и настройке macOS (исторические release notes в `docs/releases/` сохраняются без изменений).

## Capabilities

### New Capabilities
- `platform-support`: Требования к поддерживаемым целевым платформам приложения, захвату аудио, хранилищу секретов и конфигурации сборки/релиза (исключительно Windows x64).

### Modified Capabilities
<!-- В openspec/specs/ ещё нет существующих спецификаций. -->

## Impact

- **Rust-бэкенд и зависимости**: `src-tauri/src/live.rs`, `src-tauri/src/streaming.rs` (комментарий модуля), `src-tauri/Cargo.toml`, `src-tauri/Cargo.lock`.
- **Конфигурация Tauri и ресурсы**: `src-tauri/tauri.conf.json`, `src-tauri/Entitlements.plist`, `src-tauri/Info.plist`, `src-tauri/icons/icon.icns`.
- **CI/CD**: `.github/workflows/build.yml`, `.github/workflows/release.yml`.
- **Документация**: `README.md`, `docs/DEVELOPMENT.md`, `docs/MODEL.md`, `docs/ARCHITECTURE.md`, `docs/ARCHITECTURE.ru.md`, `docs/THIRD_PARTY_NOTICES.md`.
