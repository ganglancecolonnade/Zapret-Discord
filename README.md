<div align="center">

# ⚡ zapret-discord-youtube

</div>

## 🔥 Что это

Сборка **zapret** для обхода блокировок. В комплекте есть разные стратегии для Discord, YouTube и других сервисов.

**NEW:** ускорение Telegram Desktop — <a href="https://github.com/Flowseal/tg-ws-proxy">tg-ws-proxy</a>  
Альтернатива — <a href="https://github.com/bol-van/zapret-win-bundle">zapret-win-bundle</a>

> ⚠️ **Важно:** я не веду никаких сторонних Telegram/YouTube-каналов. Всё, что выдаёт себя за автора проекта вне этого GitHub, — фейк.

## 🛡️ Антивирус ругается на WinDivert

Это нормально: WinDivert перехватывает и фильтрует трафик, поэтому некоторые антивирусы могут считать его RiskTool. Сам по себе WinDivert не является вирусом.

## ⚙️ Быстрый старт

1. Включи **Secure DNS** в браузере/Windows. Для Firefox можно указать, например, `https://dns.google/dns-query`.
2. Скачай архив с [последнего релиза](https://github.com/Flowseal/zapret-discord-youtube/releases/latest).
3. В свойствах архива нажми **«Разблокировать»**, если такая кнопка есть.
4. Распакуй архив в путь **без кириллицы и спецсимволов**.
5. Запусти нужный `general*.bat`.
6. Если одна стратегия не работает — пробуй **ALT / FAKE / другие**.

## 🔧 `service.bat`

Через него можно:

- **Install Service** — добавить рабочую стратегию в автозапуск.
- **Remove Services** — удалить службы.
- **Check Status** — проверить состояние.
- **Game Filter** — включить обход для игр.
- **IPSet Filter** — настроить фильтрацию по IP.
- **Auto-Update Check** — включить/выключить проверку обновлений.
- **Update IPSet List** — обновить список IP.
- **Update Hosts File** — помочь с веб-версией Telegram и голосовым чатом Discord.
- **Run Diagnostics** — найти частые проблемы.
- **Run Tests** — проверить стратегии.

## ❓ Если не работает

### Ничего не происходит после `general*.bat`
Должен запуститься `winws.exe`. Если его нет — смотри [issue #522](https://github.com/Flowseal/zapret-discord-youtube/issues/522).

### Ни одна стратегия не работает
Открой CMD **от администратора** и выполни:

```cmd
netsh winsock reset
netsh int ip reset all
netsh winhttp reset proxy
ipconfig /flushdns
```

После этого перезагрузи ПК.

### Telegram Web / голосовой Discord не подключается
`service.bat` → **Update Hosts File**, затем следуй инструкции из открывшегося файла.

### Обход перестал работать
Такое бывает: стратегии могут со временем переставать работать. Запусти **Run Diagnostics**, попробуй другую стратегию или сделай полную переустановку.

### Игра/приложение ломается при включённом zapret
Проверь в `service.bat`:
- `Game Filter` → **disabled**
- `IPSet Filter` → **none**

## 🎮 YouTube / Discord / Telegram

**YouTube:** проверь Secure DNS, отключи блокировщик рекламы и попробуй другие стратегии.

**Discord:** очисти кэш через `service.bat` → `Run Diagnostics`; при необходимости проверь веб-версию и другие стратегии.

**Telegram:** попробуй [tg-ws-proxy](https://github.com/Flowseal/tg-ws-proxy) или MTProto-прокси.

**Игры:** обнови IPSet и включи `Game Filter`. `ipset any` лучше не держать включённым постоянно — он может ломать доступ к сайтам.

## ➕ Добавление своих адресов

- `list-general-user.txt` — домены.
- `list-exclude-user.txt` — домены-исключения.
- `ipset-all.txt` — IP и подсети.
- `ipset-exclude-user.txt` — IP и подсети-исключения.

`*-user.txt` создаются автоматически при первом запуске.

## 🔄 Полная переустановка

Если всё совсем сломалось:

1. Сохрани свои добавленные данные.
2. Перезагрузи ПК.
3. `service.bat` → **Remove Services**.
4. `Run Diagnostics` → исправь ошибки.
5. Удали старую папку.
6. Скачай свежий релиз.
7. Разблокируй архив и распакуй его в новую папку без пробелов/спецсимволов.
8. Перебери стратегии `general*.bat`.
9. Нашёл рабочую? `service.bat` → **Install Service** → выбери её.

## ⭐ Поддержка

Если проект оказался полезен — поставь ⭐ репозиторию. Оригинального разработчика **zapret** можно поддержать [здесь](https://github.com/bol-van/zapret?tab=readme-ov-file#%D0%BF%D0%BE%D0%B4%D0%B4%D0%B5%D1%80%D0%B6%D0%B0%D1%82%D1%8C-%D1%80%D0%B0%D0%B7%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D1%87%D0%B8%D0%BA%D0%B0).

## ⚖️ Лицензия

Проект распространяется по лицензии **MIT**.
