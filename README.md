# Голодный Медведь — релизы

Здесь лежат только готовые сборки игры и `manifest.json` для лаунчера. Исходного кода тут нет.

## Как играть
1. Скачай `HungryBearLauncher.zip`, распакуй в любую папку.
2. Запусти `HungryBearLauncher.exe`. Он сам скачает последнюю версию игры, проверит SHA-256 и установит её в папку `game` рядом с собой.
3. Жми **«ИГРАТЬ»**.

## Для лаунчера
- Манифест: `https://raw.githubusercontent.com/fogelwolpos-stack/hungry-bear-releases/main/manifest.json`
- Сборки лежат в [Releases](https://github.com/fogelwolpos-stack/hungry-bear-releases/releases).

Чтобы выпустить обновление: создай новый релиз с zip-архивом и поменяй в `manifest.json` поля `version`, `url`, `sha256` и `notes`. Лаунчер у игроков сам скачает новую версию.
