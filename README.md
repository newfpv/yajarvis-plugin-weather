<p align="center">
  <a href="https://github.com/newfpv/yajarvis-plugin-weather/releases/latest"><img src="assets/hero.png" alt="Погода — официальный плагин YaJarvis. Сейчас, завтра и послезавтра по Open-Meteo. Без ключей, без регистрации и без нейросети." width="100%"></a>
</p>

<p align="center">
  <a href="#установка"><img src="assets/btn-install.png" height="44" alt="Установить из панели"></a>&nbsp;&nbsp;
  <a href="https://github.com/newfpv/yajarvis-plugin-weather/releases/latest"><img src="assets/btn-release.png" height="44" alt="Последний релиз"></a>&nbsp;&nbsp;
  <a href="https://docs.neewfpv.com/yajarvis/"><img src="assets/btn-wiki.png" height="44" alt="Открыть Вики"></a>
</p>

<p align="center">
  <a href="https://github.com/newfpv/yajarvis-plugin-weather/releases/latest"><img src="https://img.shields.io/github/v/release/newfpv/yajarvis-plugin-weather?style=flat-square&amp;label=release&amp;color=23232e&amp;labelColor=14141b" alt="Последний релиз"></a>
  <a href="https://github.com/newfpv/yajarvis-plugin-weather/actions/workflows/release.yml"><img src="https://img.shields.io/github/actions/workflow/status/newfpv/yajarvis-plugin-weather/release.yml?style=flat-square&amp;label=build&amp;color=23232e&amp;labelColor=14141b" alt="Сборка"></a>
  <a href="https://github.com/newfpv/yajarvis-plugin-weather/stargazers"><img src="https://img.shields.io/github/stars/newfpv/yajarvis-plugin-weather?style=flat-square&amp;color=23232e&amp;labelColor=14141b" alt="Звёзды"></a>
  <img src="https://img.shields.io/badge/Lua_5.4-23232e?style=flat-square&amp;labelColor=14141b" alt="Lua">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-23232e?style=flat-square&amp;labelColor=14141b" alt="Лицензия MIT"></a>
</p>

<br>

<p align="center">
  <img src="assets/features.png" alt="Возможности плагина «Погода»" width="100%">
</p>

## Возможности

- Погода сейчас, на завтра и послезавтра: температура, осадки, совет про зонт.
- «Какая погода», «погода завтра», «сколько градусов», «нужен ли зонт» — ответ без нейросети.
- Город из настроек ассистента, свой город с областью или координаты.
- Ассистент вызывает плагин сам, если погода нужна в разговоре о любом городе.

## Установка

1. Откройте панель колонки с [YaJarvis](https://github.com/newfpv/YaJarvis).
2. «Плагины» → «Каталог» → «Погода» → «Установить».

Колонка сама скачает архив из [последнего релиза](https://github.com/newfpv/yajarvis-plugin-weather/releases/latest), сверит контрольную сумму
и будет обновлять плагин, когда выйдет новая версия.

## Настройки

| Настройка | Что делает | По умолчанию |
|---|---|---|
| **Город** | Пусто — город из настроек ассистента. Можно с областью: «Заречный, Пензенская область», или координатами: 53.2, 45.0 | — |
| **Отвечать сразу, без нейросети** | «Какая погода» и «погода завтра» разбирает сам плагин: быстрее и бесплатно | вкл. |

## Для разработчиков

```sh
luac -p main.lua                  # проверка синтаксиса (Lua 5.4)
```

Выпуск версии: поднимите `version` в `plugin.json`, поставьте тег `v<версия>` и отправьте его —
GitHub Actions соберёт архив, `SHA256SUMS` и опубликует релиз. Каталог плагинов берёт версию из
[`plugins/index.json`](https://github.com/newfpv/YaJarvis/blob/main/plugins/index.json) ядра — обновите её там же.

<p align="center"><sub>Официальный плагин <a href="https://github.com/newfpv/YaJarvis">YaJarvis</a> · MIT</sub></p>
