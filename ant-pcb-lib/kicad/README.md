# Библиотека KiCad для камеры «Спутник»

Пилотный набор по [структурной схеме Э1](../../sputnik-fw/docs/Спутник-Э1.yml). Файл `ant-sputnik.kicad_sym` содержит символы с обозначениями из Э1. Посадочные места берутся из штатных библиотек KiCad.

| Компонент | Посадочное место | Источник для сверки |
|---|---|---|
| `STM32H7A3VGT6` | `Package_QFP:LQFP-100_14x14mm_P0.5mm` | Пакет `LQFP100` в [настройках CubeMX](../../sputnik-fw/platform/cubemx/sputnik.ioc), номера выводов в базе CubeMX, [даташит ST](https://www.st.com/resource/en/datasheet/stm32h7a3vg.pdf) |
| `APS6404L-3SQR-SN` | `Package_SO:SOIC-8_3.9x4.9mm_P1.27mm` | Распиновка и корпус SOP-8L, код `SN`, в [даташите AP Memory](https://www.apmemory.com/wp-content/uploads/APS6404L-3SQR.pdf) |
| `MAX-M10S-00B` | `RF_GPS:ublox_MAX` | Распиновка и код заказа в [даташите u-blox](https://content.u-blox.com/sites/default/files/MAX-M10S_DataSheet_UBX-20035208.pdf), геометрия контактных площадок в [руководстве по интеграции](https://content.u-blox.com/sites/default/files/MAX-M10S_IntegrationManual_UBX-20053088.pdf#page=74) |

У штатного `ublox_MAX` апертуры пасты повторяют медные площадки. u-blox рекомендует Т-образные апертуры или конструкцию с эквивалентным распределением пасты. Трафарет нужно согласовать перед производством.

## Подключение

В редакторе схем KiCad 10 откройте **Preferences → Manage Symbol Libraries** и добавьте `ant-sputnik.kicad_sym` с именем `ant-sputnik` во вкладке **Project Specific Libraries**. Для проекта в корне `sputnik-pcb` используйте путь `${KIPRJMOD}/ant-pcb-lib/kicad/ant-sputnik.kicad_sym`. Для назначенных посадочных мест нужны штатные библиотеки `Package_QFP`, `Package_SO` и `RF_GPS`.

## Открытые вопросы по остальным узлам

- Для модуля `OV5640` нужна подтверждённая распиновка именно выбранного шлейфа DVP. Для `GDEM0097T61` нужны распиновка шлейфа и артикул ответного разъёма.
- Для `BQ24073` схема Э1 указывает тип, а [описание прошивки](../../sputnik-fw/README.md) оставляет выбор зарядника открытым.
- Для USB-C и зуммера в Э1 пока нет артикулов. Кнопка спуска и разъёмы из состава изделия остаются за рамками пилотного набора.

## Происхождение символов

Символы адаптированы из [официальной библиотеки KiCad Symbols](https://gitlab.com/kicad/libraries/kicad-symbols), установленной с KiCad 10.0.9. Исходные имена — `MCU_ST_STM32H7:STM32H7A3VGTx`, `Memory_RAM:APS6404L-3SQRx-SN` и `RF_GPS:MAX-M10S`. Указаны обозначения из Э1, раскрыто наследование символов STM32 и PSRAM, уточнены описания PSRAM и GNSS, ссылка на даташит PSRAM и имя вывода `V_IO`.

Авторство исходных символов принадлежит сообществу KiCad. Адаптированные символы распространяются по [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/legalcode) на условиях [лицензии библиотек KiCad](LICENSE.md).
