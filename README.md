# Netac NV7000 2 ТБ: восстановление после режима MN-5236

Отчёт об одном восстановленном экземпляре Netac NV7000 2 ТБ, который определялся как `MN-5236 / SSD-5236` с объёмом около 2 ГБ. Накопитель удалось вернуть к работе через MPUtility и неофициальный пакет `5236+TAS_3.F.F.R2_2LUN_K3`.

> **Это не официальная инструкция Netac.** Процедура уничтожает все данные на накопителе и может окончательно вывести SSD из строя. При ошибке выбора устройства можно стереть другой диск. Совместимость пакета с вашим экземпляром заранее не гарантирована: одинаковые симптомы и название модели не означают одинаковую память или прошивку.

## Документы

| Язык | Файл |
| --- | --- |
| Русский | [NV7000-recovery-case-ru.md](NV7000-recovery-case-ru.md) |
| English | [NV7000-recovery-case-en.md](NV7000-recovery-case-en.md) |

## Кратко

- **Накопитель:** Netac NV7000 2 ТБ, модель `NT01NV7000-2T0-E4X`, дата на наклейке 11/2022, плата `IGPCB0536_0101`.
- **Контроллер:** Innogrit `IG5236CAA`.
- **Память:** четыре чипа с маркировкой `NTEF04TY3EL1G9`, по два с каждой стороны.
- **Симптомы:** BIOS и Windows обычно показывают `MN-5236 / SSD-5236`, прошивку `2.0.0.3` и около 2,1 ГБ; MPUtility показывает Recovery Disk; Flash Info пуста, NAND ID и топология не читаются.
- **Действие:** MPUtility 1.0.0.85, режим `FT2-FTK Open Card`, конфигурация `Config_New_K3_2LUN.ini`, один запуск Start → Download Programmer → Download FW → `PASS`, 100 %. Затем полное выключение и отключение питания.
- **Результат:** диск определяется как `K3`, прошивка `3.F.F.R2`, объём `2 000 398 934 016` байт; созданы GPT и раздел NTFS, Windows сообщает Healthy.
- **Скорость:** около 3270 МБ/с на чтение и 3160 МБ/с на запись (CrystalDiskMark, файл 1 GiB, PCIe 3.0 x4).

## Ограничения результата

- Чтение и сравнение всего объёма в H2testw не завершено, сохранность данных после отключения питания и длительная стабильность **не проверялись**.
- `PASS` и возврат объёма не доказывают исправность NAND и совместимость прошивки.
- Заводские имя и серийный номер не восстановлены: отображаемые значения заданы конфигурацией.
- Исходная версия прошивки, NAND ID и топология до записи не были прочитаны, поэтому выбор пакета был экспериментальным.
- Во время прошивки в системе оставались подключены другие рабочие диски. Это дополнительный риск, а не рекомендуемая практика.

## Проверка свободного пространства (H2testw)

8 декабря 2026 запись H2testw на свободную часть тома `D:` завершилась без ошибок: 1 486 687 МиБ (1 558 904 307 712 байт, 1 452 файла) — около 78 % тома. Затем началось чтение и сравнение (около 903 МБ/с), но проверка была прервана по просьбе владельца, поэтому целостность записанных данных **не подтверждена**. Занятые ~334 ГБ не тестировались. Тестовые файлы удалены, свободное место восстановлено.

Подробный журнал: [H2testw-partial-test-log.md](H2testw-partial-test-log.md).

## Похожие случаи

- [Форумный кейс на Windows (Clube do Hardware)](https://www.clubedohardware.com.br/forums/topic/1668039-erro-de-firmware-do-ssd-s70-blade-mn-5236/page/2/#findComment-8921890) — тот же пакет, но образы подбирались методом проб и ошибок; данные того SSD не относятся к этому экземпляру.
- [Восстановление NV7000 на Linux (Egorich-print)](https://github.com/Egorich-print/netac-nv7000-recovery) — другой пакет (`3.S.J.11`) и другой метод.

## English summary

This repository documents one recovery of a Netac NV7000 2 TB SSD that appeared as `MN-5236 / SSD-5236` with roughly 2 GB capacity. MPUtility 1.0.0.85 with the unofficial `5236+TAS_3.F.F.R2_2LUN_K3` package (configuration `Config_New_K3_2LUN.ini`) completed with PASS, and after a full power cycle the drive reported 2,000,398,934,016 bytes.

**It is not official Netac guidance.** The procedure destroys all data and can permanently brick the SSD; choosing the wrong device can erase another drive. Full-capacity verification and long-term stability have not been tested.

Read the full report: [English](NV7000-recovery-case-en.md) · [Русский](NV7000-recovery-case-ru.md)

## Использование материалов

Материалы можно свободно распространять со ссылкой на этот репозиторий. Автор не несёт ответственности за последствия применения описанных действий.


## Иллюстрации / Images

До восстановления BIOS показывал MN-5236 и 2,1 ГБ / Before recovery, BIOS showed MN-5236 and 2.1 GB:

![BIOS: MN-5236, 2.1 GB](nv7000-bios-before.jpg)

Secure Erase+ показывал Not Support / Secure Erase+ reported Not Support:

![Secure Erase+: MN-5236, Not Support](nv7000-secure-erase-before.jpg)

[CrystalDiskInfo после восстановления / after recovery](image.png): K3, 2000.3 GB, PCIe 3.0 x4 current / PCIe 4.0 x4 supported.
