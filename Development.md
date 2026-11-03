# Разработчикам

Основной репозиторий: [velmourcnikita/OmniView](https://github.com/velmourcnikita/OmniView). Лицензия [MIT](https://github.com/velmourcnikita/OmniView/blob/main/LICENSE).

## Структура

| Часть | Файл или папка |
| --- | --- |
| Участники, TLS и протокол | `src/classroom.rs` |
| Захват и JPEG | `src/capture.rs` |
| Подбор качества и измерения | `src/video_quality.rs` |
| Задания и ответы | `src/lesson.rs` |
| Проверка процессов | `src/assessment.rs` |
| Приглашения OV3 | `src/invitation.rs` |
| Согласие и ввод | `src/control.rs` |
| Уведомления | `src/notifications.rs` |
| Обновления | `src/updates.rs` |
| Состояние и команды | `src/app.rs` |
| Интерфейс | `web/` |
| Документация сайта | `site/` |

Основная Windows-программа использует Rust и системный WebView2. Интерфейс поставляется локально. Кадры загружаются отдельно от состояния, хранится последнее изображение. Legacy имеет отдельный интерфейс и репозиторий.

## Сборка Windows

Нужны Rust, соответствующий linker и LLVM-MinGW с `windres` для ресурсов Windows. Для MSVC также нужны Build Tools и Windows SDK. Закреплённое окружение сборки описано в [workflow](https://github.com/velmourcnikita/OmniView/blob/main/.github/workflows/verify.yml).

```powershell
cargo fmt --check
cargo test --locked
./scripts/package.ps1 -Architecture x64
```

Скрипт x64 без `-RustTarget` использует текущую платформу toolchain. Для x86 скрипт по умолчанию выбирает `i686-pc-windows-gnullvm`:

```powershell
rustup target add i686-pc-windows-gnullvm
cargo test --locked --target i686-pc-windows-gnullvm
./scripts/package.ps1 -Architecture x86
```

Чтобы собрать MSVC явно, передай `-RustTarget x86_64-pc-windows-msvc` или `-RustTarget i686-pc-windows-msvc` при соответствующем окружении.

## Проверки

```powershell
./scripts/verify-release.ps1 -Directory dist
./scripts/verify-release.ps1 -Directory dist/win32
./scripts/verify-local.ps1
```

`--self-test` запускает учителя и ученика на одном ПК и проверяет рабочие потоки. `--ui-smoke` проверяет WebView и обмен с интерфейсом. Проверка настоящего ввода `--control-test` действует в собственном тестовом окне и запускается отдельно.

В 0.6.1 проходят 27 модульных тестов для каждой Windows-архитектуры, включая семь тестов адаптивного качества. [Запуск CI](https://github.com/velmourcnikita/OmniView/actions/runs/41682579917).

Локальный сетевой тест и x86 под WoW64 не заменяют длительное испытание класса или запуск на настоящей 32-битной Windows.

## Сайт

```powershell
cd site
npm ci
npm run dev
npm run build
```

Результат находится в `site/.vitepress/dist/`. Для размещения в подпапке используется `SITE_BASE=/OmniView/`.

GitHub проверяет обе Windows-сборки, сайт и интерфейс. `preview` публикуется после успешной проверки основной ветки. Презентации, речь, конкурсные документы и полные ZIP в основной репозиторий не входят.
