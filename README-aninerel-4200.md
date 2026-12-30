# Aninerel / SMG II 4200 (4.2 кВт) — прошивка ESPHome и пакет Home Assistant

Устройство: инвертор серии SMG/Aninerel 4200 Вт, 24 В (LiFePO4), ESP32-C3,
связь с инвертором — Modbus RTU по UART (9600 бод, пины GPIO20 RX / GPIO21 TX).

## Состав проекта

| Файл | Назначение |
|---|---|
| `aninerel-4200-invertor-v6.yaml` | Прошивка ESPHome, версия 31.12.2026-r6 |
| `ha_package_smg4200.yaml` | Пакет HA: накопители энергии, уведомления |
| `README-aninerel-4200.md` | Этот файл |

Обязательные ключи в `secrets.yaml`: `wifi_ssid`, `wifi_password`,
`api_encryption_key`, `ota_password`, `ap_fallback_password`,
`web_server_user`, `web_server_password`.

Адрес устройства: статический IP `192.168.0.114`, web-интерфейс — порт 80
с basic-аутентификацией (совместим с `curl -u`; для перехода на digest
см. комментарий в секции `web_server` прошивки).

## Первое включение (чек-лист)

1. Прошить aninerel-4200-invertor.yaml через ESPHome Dashboard (USB или OTA).
2. Убедиться, что `binary_sensor.aninerel4200_status` — on (ESP32 в HA).
3. Проверить `Inverter online` = on: инвертор отвечает по Modbus.
4. Проверить свежесть телеметрии: все сенсоры обновились не позже 10 с назад
   (телеметрия) и 60 с (настройки).
5. Дождаться полуночи или нажать Restart на стыке суток: проверить,
   что суточные счётчики обнулились, а `energy_day` зафиксировался в NVS.
6. Включить `Service Mode (Unlock Settings)` → убедиться, что запись
   `number.low_dc_cut_off_soc` проходит и сенсор `Service mode active` = on.
7. Проверить гейты: с выключенным Service Mode запись заблокированных
   number должна писаться в лог тегом `modbus_lock` (WARN), а кнопка
   `Exit fault state` и `Remote switch` не выполняться.
8. Через сутки посмотреть `Min free heap` — уровень должен быть стабилен
   (нет утечек при работающем web-сервере и API).

## Service Mode (изменение настроек)

1. Перевести `Service Mode (Unlock Settings)` в ON.
2. Таймер прошивки выключит его автоматически через 5 минут; повторное
   включение перезапускает таймер.
3. Критические параметры (выходное напряжение/частота, зарядные напряжения,
   пороги OP1/OP2, максимальный ток разряда) блокируются `write_lambda`:
   при выключенном режиме запись отклоняется с WARN-сообщением в лог.
4. Всегда доступные `number` без блокировки: интервалы опроса, коррекция
   PV total, Maximum charging current / Maximum mains charging current,
   Equalization time / timeout / interval, SOC-пороги (защищены взаимной
   логикой 341/342), Low DC cut-off SOC, OP2 overload warning percent.

## Кнопки повышенного риска

- `Remote switch` — физически обесточивает выход 220 В (регистр 420).
  Изменяем только через Service Mode; фактическое состояние инвертора
  отражает `Remote switch state` (обновление через 1 с после переключения).
- `Exit fault state` — выход из аварийного состояния (регистр 426).
  Работает только при включенном Service Mode.

## Восстановление после неудачной прошивки

1. Кнопка `aninerel4200 Safe mode boot` переводит ESP32 в защищённый режим
   ДО прошивки сомнительной версии.
2. Если прошивка сломала Wi-Fi: после 5 неудачных загрузок safe mode
   поднимется сам и поднимет точку доступа `aninerel4200 Fallback`
   (пароль из `ap_fallback_password`).
3. Подключиться к fallback-сети, открыть веб-интерфейс или ESPHome
   Dashboard в том же сегменте сети и прошить рабочую версию по OTA.
4. Плата не отвечает вовсе: прошивка по USB-C (важно: на клонах
   DevKitM-1/SuperMini USB часто разведён через CH340/CP2102 на GPIO20/21).

## Причины перезагрузки (Reset reason)

| Значение | Что означает |
|---|---|
| Power-on reset | Включение питания |
| Software reset | Плановая перезагрузка (Restart, OTA, таймеры) |
| Software reset CPU | Сброс ядра (редкий внутренний сброс ESP-IDF) |
| Interrupt WDT / Task WDT | Зависание задачи — повод разбираться в логе |
| Brownout | Просадка питания — проверять блок питания ESP32 |
| RTC WDT | Зависание всей системы |
| Deep-sleep wake | Выход из сна (в этом проекте сон не используется) |

## Диагностика прошивки 

| Сущность | Что показывает | Как использовать |
|---|---|---|
| `Reboot count` | Число перезагрузок с момента прошивки r7, живёт в NVS | Рост без объяснения в `Reset reason` — признак скрытых сбоев (watchdog, crash-loop). После планового обслуживания обнуляется кнопкой `Reset reboot counter` |
| `Modbus silence` | Секунды с последнего успешного ответа инвертора (0 с = отвечает исправно; до первого ответа — «недоступно») | Стабильные ненулевые всплески на графике — деградация связи или polling-паузы; сторож `Inverter online` сработает только при 60 с тишины, этот сенсор видит проблему раньше |

## Карта регистров Modbus (используется прошивкой)

### Телеметрия (контроллер smg0, опрос 10 с)

| Адрес | Тип | Сенсор | Примечание |
|---|---|---|---|
| 100 | U_DWORD | Fault code / текст "Fault" | Числовой скрыт (`disabled_by_default`) |
| 108 | U_DWORD | Warning code / текст "Warning" | Числовой скрыт |
| 201 | U_WORD | Operation mode id / текст "Operation mode" | |
| 202 | S_WORD | AC voltage | Сеть, 0.1 В |
| 203 | S_WORD | AC frequency | Сеть, 0.01 Гц |
| 204 | S_WORD | Average mains power | Сеть: +импорт / −экспорт |
| 205 | S_WORD | Effective inverter voltage | |
| 206 | S_WORD | Effective inverter current | |
| 207 | S_WORD | Inverter frequency | |
| 208 | S_WORD | Average inverter power | |
| 209 | S_WORD | Inverter charging power | |
| 210 | S_WORD | Output effective voltage | |
| 211 | S_WORD | Output effective Current | |
| 212 | S_WORD | Output frequency | |
| 213 | S_WORD | Output active power | Нагрузка |
| 214 | S_WORD | Output apparent power | |
| 215 | S_WORD | Battery average voltage | 0.1 В |
| 216 | S_WORD | Battery average current | |
| 217 | S_WORD | Battery average power | +заряд / −разряд |
| 219 | S_WORD | PV average voltage | 0.1 В |
| 220 | S_WORD | PV average current | |
| 223 | S_WORD | PV average power | Основной PV-поток |
| 224 | S_WORD | PV charging average power | |
| 225 | S_WORD | Load percentage | |
| 226 | S_WORD | DCDC temperature | °C |
| 227 | S_WORD | Inverter temperature | °C |
| 228 | S_WORD | PV module temperature | °C |
| 229 | U_WORD | Battery state of charge | % |
| 233 | S_WORD | Inverter charging average current | |
| 234 | S_WORD | PV charging average current | |
| 344 | U_WORD | Register 344 (Export limit / SOC raw) | Скрыт |
| 643 | U_WORD | Rated power | Опрос 60 с (константа) |
| 235 | U_WORD | Output 1 current | |
| 236 | U_WORD | Output 2 current | |
| 237 | S_WORD | Output 1 power | |
| 238 | U_WORD | Output 1 apparent power | VA — беззнаковое |
| 239 | S_WORD | Output 2 power | |
| 240 | U_WORD | Output 2 apparent power | VA — беззнаковое |
| 242 | U_WORD | Output 1 load percent | |
| 243 | U_WORD | Output 2 load percent | |
| 244 | U_WORD | Output 2 voltage | |

### Настройки и управление (контроллер smg_settings, опрос 60 с)

| Адрес | Тип | Сущность | Единицы / масштаб | Блокировка |
|---|---|---|---|---|
| 300 | U_WORD | Output mode (select) | Single/Parallel/P1..P3 | — |
| 301 | U_WORD | Output priority (select) | UTI/SOL/SBU/SUB | — |
| 302 | U_WORD | Input voltage range (select) | Wide/Narrow | — |
| 303 | U_WORD | Buzzer mode (select) | Silent..Faults | — |
| 305 | U_WORD | LCD backlight (select) | Timed off/Always on | — |
| 306 | бит | LCD automatically returns to homepage | switch | — |
| 307 | бит | Energy-saving mode | switch | — |
| 308 | бит | Overload automatic restart | switch | — |
| 309 | бит | Over temperature automatic restart | switch | — |
| 310 | бит | Overload transfer to bypass enabled | switch | — |
| 313 | бит | Battery Eq mode is enabled | switch | — |
| 320 | U_WORD | Output voltage | 0.1 В | Service Mode |
| 321 | U_WORD | Output frequency setting | 0.01 Гц | Service Mode |
| 322 | U_WORD | Battery type (select) | AGM/FLD/USER/Li1..4/Lib | — |
| 323 | U_WORD | Battery overvoltage protection point | 0.1 В | Service Mode |
| 324 | U_WORD | Max charging voltage | 0.1 В | Service Mode |
| 325 | U_WORD | Floating charging voltage | 0.1 В | Service Mode |
| 326 | U_WORD | Battery discharge recovery point (mains) | 0.1 В | Service Mode |
| 327 | U_WORD | Battery low voltage protection (mains) | 0.1 В | Service Mode |
| 329 | U_WORD | Battery low voltage protection (off-grid) | 0.1 В | Service Mode |
| 330 | U_WORD | Float charge wait time | мин | — |
| 331 | U_WORD | Battery charging priority (select) | UTI/PV/равный/PV-only | — |
| 332 | U_WORD | Maximum charging current | 0.1 А | — |
| 333 | U_WORD | Maximum mains charging current | 0.1 А | — |
| 334 | U_WORD | Eq Charging voltage | 0.1 В | Service Mode |
| 335 | U_WORD | Battery equalization time | мин | — |
| 336 | U_WORD | Equalization Timeout exit | мин | — |
| 337 | U_WORD | Two equalization charging intervals | день | — |
| 338 | U_WORD | Automatic mains output (select) | Manual/Auto | — |
| 339 | бит | Lithium auto activation | switch | — |
| 341 | U_WORD | SOC point back to utility | % | логика 341≤342 |
| 342 | U_WORD | SOC point back to battery | % | логика 341≤342 |
| 343 | U_WORD | Low DC cut-off SOC | % | — |
| 351 | U_WORD | Max discharge current protection | А | Service Mode |
| 352 | U_WORD | OP1 off-grid battery low voltage | 0.1 В | Service Mode |
| 353 | U_WORD | OP2 overload warning percent | % | — |
| 354 | бит | OP2 output enabled | switch | — |
| 406 | U_WORD | Turn on mode (select) | Local/Remote | — |
| 420 | бит | Remote switch state (bin) + Remote switch (switch) | | Service Mode |
| 426 | U_WORD | Exit fault state (кнопка) | | Service Mode |

## Энергетика: как считаются счётчики

- Единый интегратор в `interval` раз в 5 с начисляет: PV, импорт сети,
  экспорт сети, нагрузку, заряд и разряд батареи.
- Защита от мусора: PV ограничен 6500 Вт (массив может быть больше
  номинала), остальные потоки — 6000 Вт (модель на 4.2 кВт).
- При пропадании связи с инвертором (>30 с) интегратор пропускает такт:
  энергия не начисляется по «залипшим» значениям.
- Энергия не начисляется, пока SNTP не синхронизирован (после загрузки).
- Смена суток: при смене дня суточные счётчики обнуляются и мгновенно
  пишутся в NVS (`global_preferences->sync()` — 1 раз в сутки).
- Полный счётчик PV корректируется вручную: `PV total energy correction`
  (number) + кнопка `Set PV total energy`.
- Данные живут во флеш с интервалом записи 10 минут (NVS с wear leveling);
  при Restart и OTA — принудительное сохранение (`on_shutdown`).

## Пакет Home Assistant

1. Подключить пакет (см. шапку `ha_package_smg4200.yaml`).
2. Заменить `notify.notify` на свой сервис уведомлений.
3. Порог SOC — `input_number.battery_low_soc_threshold`.

### Панель «Энергия» HA

Источники для карточки Energy Dashboard:
- Solar: `sensor.pv_energy_today`
- Grid consumption: `sensor.grid_import_energy_today`
- Grid return: `sensor.grid_export_energy_today`
- Home consumption: `sensor.inverter_total_consumption_today`
- Battery in / out: `sensor.battery_charge_energy_today` /
  `sensor.battery_discharge_energy_today`

### Карточка энергопотока (HACS: power-flow-card-plus)

```yaml
type: custom:power-flow-card-plus
entities:
  battery:
    entity: sensor.battery_average_power
    state_of_charge: sensor.battery_state_of_charge
  grid:
    entity: sensor.average_mains_power   # +импорт, -экспорт (карта поймет)
  solar:
    entity: sensor.pv_average_power
  home:
    entity: sensor.output_active_power
clickable_entities:
  - entity: binary_sensor.inverter_online
clickable_entities_title: Modbus
```

Мощности в карточке совпадают с потоками интегратора (медианный фильтр
в прошивке сглаживает только индикацию self-consumption, не потоки).

## Обслуживание

- Логи — только по сети: `logger: baud_rate: 0` отключает UART-вывод,
  чтобы логи не шли в Modbus-шину. Смотреть в ESPHome Dashboard (Wireless).
- Смена интервалов опроса: `number.telemetry_poll_interval` и
  `number.settings_interval` (скрыты по умолчанию, включаются вручную).
- Счётчик перезагрузок и время тишины Modbus — опциональные сенсоры,
  см. историю обсуждения; в v6 не включены намеренно.
- При изменении прошивки поднимайте `version` в substitutions — так проще
  сопоставлять Reset reason и поведение в HA с конкретной сборкой.
