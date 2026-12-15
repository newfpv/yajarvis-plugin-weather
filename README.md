# Погода

**Официальный плагин [YaJarvis](https://github.com/newfpv/YaJarvis)** · Lua · v1.2.0

Сейчас, завтра и послезавтра по Open-Meteo. Без ключей, без регистрации и без нейросети.

[![release](https://img.shields.io/github/v/release/newfpv/yajarvis-plugin-weather?color=23232e&labelColor=14141b&style=flat-square)](https://github.com/newfpv/yajarvis-plugin-weather/releases/latest)
[![build](https://img.shields.io/github/actions/workflow/status/newfpv/yajarvis-plugin-weather/release.yml?label=build&color=23232e&labelColor=14141b&style=flat-square)](https://github.com/newfpv/yajarvis-plugin-weather/actions)
[![license](https://img.shields.io/badge/license-MIT-23232e?color=23232e&labelColor=14141b&style=flat-square)](LICENSE)

## Что умеет

- Погода сейчас, на завтра и послезавтра: температура, осадки, совет про зонт.
- «Какая погода», «погода завтра», «сколько градусов», «нужен ли зонт» — ответ без нейросети.
- Город из настроек ассистента, свой город с областью или координаты.
- Ассистент вызывает плагин сам, если погода нужна в разговоре о любом городе.

## Примеры

| Скажите | Что будет |
|---|---|
| «Джарвис, какая погода?» | Сейчас −3°, облачно |
| «Погода завтра» | От −6° до −1°, снег |
| «Нужен ли зонт?» | Осадки 60%, пригодится |

## Установка

1. Откройте панель колонки с YaJarvis.
2. **Плагины → Каталог → Погода → Установить.**

Колонка скачает архив из [последнего релиза](https://github.com/newfpv/yajarvis-plugin-weather/releases/latest), сверит `SHA256SUMS` и дальше будет обновлять плагин сама.

## Настройки

| Настройка | Что делает | По умолчанию |
|---|---|---|
| Город | Пусто — город из настроек ассистента. Можно с областью: «Заречный, Пензенская область», или координатами: 53.2, 45.0 | — |
| Отвечать сразу, без нейросети | «Какая погода» и «погода завтра» разбирает сам плагин: быстрее и бесплатно | вкл. |

## Доступ

- Права: `tools` — инструменты для ИИ, `commands` — быстрые фразы без ИИ, `network` — доступ в интернет, `storage` — своё хранилище.
- Сеть только к: `geocoding-api.open-meteo.com`, `api.open-meteo.com`.

## Как устроен

```
plugin.json      манифест: id, версия, права, настройки
main.lua         код плагина (Lua 5.4)
.github/         сборка и релиз по тегу
```

## Разработка

```sh
luac -p main.lua   # проверить синтаксис (Lua 5.4)
```

**Выпуск версии.** Поднимите `version` в `plugin.json` и отправьте тег:

```sh
git tag v1.2.3 && git push origin v1.2.3
```

GitHub Actions соберёт архив и `SHA256SUMS` и опубликует релиз. Версию в каталоге обновите в
[`plugins/index.json`](https://github.com/newfpv/YaJarvis/blob/main/plugins/index.json) ядра.

Свой плагин можно начать с этого репозитория — как писать плагины, рассказано в [PLUGIN-AGENT.md](https://github.com/newfpv/YaJarvis/blob/main/docs/PLUGIN-AGENT.md).

## Лицензия

MIT
