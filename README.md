# Mouse Meadow — публичный релиз-фид автообновления

В этом репозитории находятся только релизные артефакты и фид обновлений Android-игры Mouse Meadow. Исходный код остаётся в приватном репозитории AlexanderB527/Mouse-Meadow.

- `latest.json` (ветка `main`) — манифест последней версии, schema 1: `schema`, `version`, `version_code`, `apk_url`, `sha256`, `size`, `published_at`, `notes`.
- `Releases` — APK-файлы (`mouse-meadow-debug.apk`, debug-подпись) и заметки к версиям.

Игра (начиная с 0.2.0) читает `https://raw.githubusercontent.com/AlexanderB527/Mouse-Meadow-releases/main/latest.json`, скачивает APK по `apk_url` и перед установкой сверяет `sha256` и `size`. Обновление 0.1.1 → 0.2.0 ставится вручную.
