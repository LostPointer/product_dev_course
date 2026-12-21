# rc_vehicle

Проект управления радиоуправляемой машиной для дрифта и обычной езды.
[Прошивка ESP32-S3](firmware/esp32_s3/README.md) объединяет управление газом и рулём по PWM, опрос IMU, стабилизацию, Wi-Fi и телеметрию.

## Текущая конфигурация

База — **HSP Flying Fish 1 (94123), 1:10, 4WD** со штатным коллекторным мотором.
Для перехода на бесколлекторный привод уже есть Mini FSESC4.20 50 A и заказан Hobbywing QuicRun 3650 G2 17.5T.

[Комплектация, подбор аккумулятора и проверки перед запуском](docs/hsp_94123.md).
Himoto SCT-16 (HI4192) — предыдущая база проекта.

## Telemetry agent
CLI/агент для отправки телеметрии в Experiment Service вынесен в отдельный проект:
- `projects/telemetry_cli`

## Область ответственности
- управление (RC‑пульт и Wi‑Fi), приоритет RC > Wi‑Fi
- failsafe при потере источника управления
- IMU чтение и выдача телеметрии в web‑пульт (и/или наружу в будущем)

## Документация
- `docs/ts.md` — краткое ТЗ и критерии приёмки (MVP).
- `docs/interfaces_protocols.md` — WebSocket для веб-пульта и UART для варианта с RP2040.
- `docs/wiring_diagram.md` — **схема подключения компонентов** (ESP32, RP2040, IMU, ESC, Servo, RC приёмник).
- `docs/wiring_diagram.drawio` — визуальная схема для редактирования в draw.io.
- `docs/ai_schematic_tools.md` — инструменты и AI для генерации схем.
- `docs/glossary_ru.md` — глоссарий терминов и сокращений (ESC, BEC, PWM, IMU и т.д.).
- `docs/cpp_coding_style.md` — стиль кода для прошивок (C++): Google Style Guide, расширения `.hpp`, правила форматирования.
- `docs/firmware_timing.md` — тайминги и частоты для прошивок.
- `docs/stabilization/` — документация системы стабилизации (роудмап разработки).
- (вне проекта) `docs/telemetry-rc-stm32.md` — рекомендации по формату телеметрии для Experiment Service, если будем экспортировать данные в ingest.

## Структура проекта
- `firmware/esp32_s3/` — прошивка ESP32-S3 (AP + web UI + WebSocket + PWM/RC/IMU/failsafe + стабилизация)
- `firmware/common/` — общий код (протокол, калибровка IMU, Madgwick, control loop)
- `firmware/esp32_common/` — общий код для ESP32 (Wi‑Fi, HTTP, WebSocket, NVS)
- `docs/` — спецификации и схемы
  - `firmware_timing.md` — тайминги и частоты для прошивок

## Сборка прошивки

Сборка выполняется из корня проекта или из `firmware/`:

```bash
# Показать команды
make help

# Собрать прошивку (требуется активированный ESP-IDF)
make build

# Очистить сборку
make clean

# Залить и открыть монитор
make flash-monitor
```

Подробнее: `firmware/README.md` и `firmware/esp32_s3/README.md`.