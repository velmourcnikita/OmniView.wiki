# Быстрый старт

## Выбрать комплект

Основная версия: Windows 10 x86/x64 или Windows 11 x64. Для интерфейса нужен [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/).

Открой [релизы](https://github.com/velmourcnikita/OmniView/releases). Для самой свежей тестовой сборки используй [preview](https://github.com/velmourcnikita/OmniView/releases/tag/preview).

| Система | Какие файлы скачать |
| --- | --- |
| Windows x64 | `win64-OmniView.exe`, `win64-OmniView-Student.exe`, `win64-WebView2Loader.dll` |
| Windows x86 | `win32-OmniView.exe`, `win32-OmniView-Student.exe`, `win32-WebView2Loader.dll` |

Убери префикс `win64-` или `win32-`. В одной папке должны оказаться `OmniView.exe`, `OmniView-Student.exe` и `WebView2Loader.dll` одной архитектуры. Если у тебя локальный ZIP, распакуй его целиком.

Для старых Windows, Linux и macOS открой [Платформы и Legacy](https://github.com/velmourcnikita/OmniView/wiki/Platforms).

## На компьютере учителя

1. Запусти `OmniView.exe`.
2. В настройках проверь IPv4-адрес адаптера локальной сети.
3. Задай пароль класса длиной от восьми символов.
4. Нажми **«Открыть класс»**.
5. Передай ученикам код и пароль раздельно.

## На компьютере ученика

1. Запусти `OmniView-Student.exe`.
2. Введи имя, код класса и пароль.
3. Нажми **«Подключиться»**.
4. Включи **«Показывать мой экран учителю»**, когда требуется показ.

Компьютеры должны находиться в одной локальной сети. При запросе Windows разреши программе доступ в используемой частной сети. Если есть гостевой Wi-Fi или изоляция клиентов, компьютеры могут не видеть друг друга.

## После урока

Учитель нажимает **«Завершить класс»**. Старое приглашение перестаёт работать. При новом подключении ученик заново включает показ и подтверждает необходимые разрешения.

[Если подключение не получилось](https://github.com/velmourcnikita/OmniView/wiki/Troubleshooting)
