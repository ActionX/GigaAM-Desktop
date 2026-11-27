# AGENTS.md

Руководство для ИИ-агентов, работающих с репозиторием **GigaAM Desktop**.

## Язык общения и документов

- **Все сообщения пользователю, пояснения, планы, отчёты, спецификации и создаваемые документы необходимо писать на русском языке.**
- При работе с `openspec/` (предложения, спецификации, дизайны, задачи) и `docs/` все новые и обновляемые документы также оформляются на русском языке, если пользователь явно не попросил иное.
- Технические идентификаторы, имена файлов, символы кода, команды CLI и существующие англоязычные документы (например, `README.md`) сохраняются в оригинальном виде, если не ставится отдельная задача на их перевод.

## Назначение и стек проекта

**GigaAM Desktop** (`v0.2.2`, идентификатор `ru.gigaam.desktop`) — десктопное приложение для локальной транскрибации русской речи (импорт аудио/видео и live-запись микрофона и системного звука). Распознавание выполняется на устройстве через GigaAM v3 (int8 ONNX), Silero VAD и ONNX Runtime без Python и Electron.

- **Фронтенд:** SvelteKit (`@sveltejs/adapter-static`), Svelte 5 (строго в режиме **runes** — принудительно включён в `vite.config.ts` для всего кода вне `node_modules`), TypeScript (`strict: true`), Vite 8.
- **Десктоп-оболочка и бэкенд:** Tauri 2 + Rust (`edition = "2024"`, версия тулчейна закреплена в `rust-toolchain.toml` как `1.100.0`, `rust-version = "1.95"` в `src-tauri/Cargo.toml`).
- **Хранилище:** встроенный SQLite (`rusqlite`, файл `gigaam.sqlite3` в каталоге данных приложения).
- **Секреты:** системное хранилище учётных данных через `keyring` (не хранить ключи в репозитории или browser storage).
- **Поддерживаемая платформа:**
  - **Windows x64** (`x86_64-pc-windows-msvc`, захват через вендорный `vendor/wasapi`).
  - Прочие ОС и архитектуры (включая Linux, Windows arm64 и macOS) **не поддерживаются** (модуль захвата для них намеренно возвращает ошибку неподдерживаемой платформы).
- **Дополнительные режимы:** экспериментальный браузерный режим (`npm run dev`, OPFS + IndexedDB) и опциональный Rust-сервер (`src-tauri/src/bin/gigaam_server.rs`).

## Структура репозитория

- `src/routes/` — страницы SvelteKit (`+page.svelte`, `+layout.svelte`, `+layout.ts`) и тесты маршрута (`page.test.ts`). Основной UI, вызовы Tauri-команд и встроенный переключатель языка RU/EN (без внешнего i18n-фреймворка).
- `src/lib/` — клиентская логика и компоненты:
  - контракты и среда выполнения: `contracts.ts`, `ports.ts`, `runtime.ts`, `runtime-capabilities.ts`;
  - браузерный режим и удалённый движок: `browser-asr.ts`, `browser-recorder.ts`, `browser-mix.ts`, `browser-storage.ts`, `asr-upload.ts`, `live-asr.ts`, `remote-engine.ts`, `web-session.ts`;
  - работа с текстом, суммаризацией и организацией: `sentence-groups.ts`, `organization.ts`, `organization-tree.ts`, `MarkdownEditor.svelte`, `SummaryView.svelte`, `Dropdown.svelte`;
  - аудио, форматы и синхронизация: `recording-format.ts`, `archive-replay.ts`, `cloud-auth.ts`, `drive-folders.ts`, `drive-presence.ts`, `sync.ts`, `update-check.ts`.
- `src/test/setup.ts` — настройка тестового окружения Vitest/jsdom.
- `src-tauri/src/` — Rust-бэкенд:
  - `lib.rs` — регистрация Tauri-команд и связывание состояния приложения;
  - `domain.rs` — доменные модели (`Transcription`, `TranscriptSegment`), переходы состояний (`queued → preparing → transcribing → completed`, а также `cancelled`, `failed`, `interrupted`), подавление эха микрофона;
  - `storage.rs` — схема SQLite и запросы;
  - `queue.rs` — персистентная однопоточная очередь транскрибации;
  - `pipeline.rs` — декодирование (`symphonia`), ресемплинг к 16 кГц (`rubato`), Silero VAD, нарезка чанков, ONNX/CTC-инференс (`ort`) и `LiveScanner`;
  - `live.rs` — платформенный захват (WASAPI для Windows), синхронизация дорожек `Me` / `System`, усиление, пауза/возобновление, архивирование (Ogg/Opus, FLAC, WAV, MP3);
  - `streaming.rs`, `finalization.rs`, `capture_recovery.rs` — потоковая обработка, финализация и восстановление после сбоев/перезапуска;
  - `diarization.rs`, `speaker_features.rs` — экспериментальная диаризация спикеров (WeSpeaker ResNet34 ONNX);
  - `summarization.rs`, `gguf_runtime.rs` — суммаризация (Ollama, GGUF, OpenAI-совместимый API);
  - `google_drive.rs`, `drive_outbox.rs` — снимки Google Drive и очередь синхронизации;
  - `export.rs` — экспорт в TXT, SRT, WebVTT, JSON;
  - `model_manager.rs` — скачивание пинованных моделей, проверка размера и SHA-256, атомарное переключение поколений;
  - `server.rs`, `bin/gigaam_server.rs`, `bin/inference_spike.rs` — HTTP/WS-сервер и диагностический бинарник (под фичей `inference-spike`).
- `src-tauri/tests/` — интеграционные тесты Rust (`signal_fixtures.rs`, `live_lifecycle.rs`, `live_model.rs`, `long_archive.rs`, `streaming_model.rs`, `streaming_long_model.rs`).
- `tests/web/` — E2E-тесты Playwright (`playwright.config.ts`).
- `tests/fixtures/` — тестовые аудиофайлы и манифесты.
- `scripts/` — PowerShell- и Node.js-скрипты для проверки моделей, генерации фикстур и замеров кодеков.
- `docs/` — проектная документация (`ARCHITECTURE.md`, `DEVELOPMENT.md`, `MODEL.md`, `WEB_CURRENT_SUPPORT.md`, `THIRD_PARTY_NOTICES.md` и др.).
- `openspec/` — спецификации и изменения OpenSpec (`config.yaml` со схемой `spec-driven`).
- `vendor/wasapi/` — локально вендорная библиотека WASAPI для Windows.

## Команды разработки, проверки и сборки

Требуемые версии окружения (как в CI `.github/workflows/build.yml`): Node.js `26.13.1` (npm 11) и Rust `1.100.0` (`rust-toolchain.toml`).

- **Запуск в режиме разработки:**
  - `npm run tauri dev` — десктопное приложение (Vite HMR + сборка Rust).
  - `npm run dev` — экспериментальный веб-режим.
- **Проверки и тесты (выполняются в CI на Windows):**
  - `npm run check` — проверка типов Svelte/TypeScript (`svelte-kit sync && svelte-check`).
  - `npm test` — unit-тесты фронтенда (`vitest run`, файлы `src/**/*.test.ts`).
  - `npm run test:web` — E2E-тесты Playwright (`tests/web/`, требуют установленный Chromium: `npx playwright install chromium`; запускать **вне песочницы**).
  - `npm run build` — production-сборка статического фронтенда.
  - `cargo test --locked --manifest-path src-tauri/Cargo.toml --lib` — библиотечные тесты Rust (не требуют скачанных моделей).
  - `cargo test --locked --manifest-path src-tauri/Cargo.toml --test signal_fixtures` — тесты на сигнальных фикстурах.
  - `cargo test --locked --manifest-path src-tauri/Cargo.toml --features inference-spike --bin inference-spike` — проверка диагностического бинарника.
  - `cargo check --locked --manifest-path src-tauri/Cargo.toml --bin gigaam-desktop` — проверка компиляции основного бинарника.
  - `npm run test:model` (`scripts/test-model.ps1`) — локальная проверка инференса при наличии установленных моделей.
- **Сборка релизных пакетов (Windows x64):**
  - `npm run tauri build -- --bundles nsis -- --locked`

## Архитектурные ограничения и соглашения

- **Однопоточная очередь:** одновременно активна только одна задача распознавания из очереди, что удерживает предсказуемое потребление памяти и CPU.
- **Потоки и async в Rust:** в горячих путях обработки аудио и инференса используются стандартные потоки и `mpsc`; число потоков инференса в live-режиме ограничено; `LiveScanner` пересканирует только незафиксированный хвост (`discard_before`).
- **Целостность моделей:** скачанные модели принимаются только после проверки размера, SHA-256 и маркера готовности, с атомарным переключением поколения.
- **Восстановление состояния:** незавершённые при закрытии приложения задачи при следующем запуске переводятся в состояние `interrupted` для повторного запуска.
- **Подпись бинарников:** Windows-сборки в текущих workflow намеренно не подписаны; нельзя описывать их как подписанные.
