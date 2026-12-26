# Лицензии

Проект полностью открытый. Для разных частей действуют разные лицензии.

## Аппаратная часть и модели для 3D-печати

- SPDX: `CERN-OHL-S-2.0`
- Файл: [LICENSES/CERN-OHL-S-2.0.txt](LICENSES/CERN-OHL-S-2.0.txt)
- Официальный текст: https://ohwr.org/cern_ohl_s_v2.txt
- Страница лицензии: https://cern-ohl.web.cern.ch/

Каталоги: `hardware/` и будущие модели для 3D-печати.

## Код и прошивка

- SPDX: `Apache-2.0`
- Файл: [LICENSES/Apache-2.0.txt](LICENSES/Apache-2.0.txt)
- Официальный текст: https://www.apache.org/licenses/LICENSE-2.0.txt

Каталог: `firmware/` и любой код в репозитории.

## Документация

- SPDX: `CC-BY-SA-4.0`
- Файл: [LICENSES/CC-BY-SA-4.0.txt](LICENSES/CC-BY-SA-4.0.txt)
- Официальный текст: https://creativecommons.org/licenses/by-sa/4.0/legalcode.txt
- Кратко: https://creativecommons.org/licenses/by-sa/4.0/

Документы: `README.md`, `PROJECT.md`, `CONTRIBUTING.md`, `AGENTS.md`, `docs/`, `bom/`, `guides/` и прочие текстовые материалы проекта.

## Как выбрать лицензию для нового файла

1. Схема, плата, чертёж, модель для печати — `CERN-OHL-S-2.0`.
2. Исходный код и прошивка — `Apache-2.0`.
3. Текст, таблица, руководство — `CC-BY-SA-4.0`.

Если файл смешанный, укажите лицензию в самом файле.

Решение и причина: [docs/decisions/0002-open-licenses.md](docs/decisions/0002-open-licenses.md).
