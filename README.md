# Материалы по базам данных

Памятки и презентации для практических занятий по базам данных. Материалы написаны на [Typst](https://typst.app/).

## Памятки и разборы

- [Как оформлять модели базы данных и SQL-код](https://vodobryshkin.github.io/db-guides/reports/chart-formatting-and-styleguide.pdf)

  Памятка про то, как читать и оформлять схемы в нотациях Чена и Crow’s Foot, оформлять модели БД и поддерживать единый стиль SQL-кода.

- [Множества, JOIN и NULL в PostgreSQL](https://vodobryshkin.github.io/db-guides/reports/sets-joins-nulls.pdf)

  Пояснение ко всем видам соединений таблиц и операций над множествами. Дополнительно описывается NULL и трёхзначная логика.

- [Шпаргалка по нормализации](https://vodobryshkin.github.io/db-guides/reports/normalization-cheatsheet.pdf)

  Пошаговые примеры вычисления замыканий, поиска ключей и приведения схемы к нормальным формам от 1НФ до НФБК.

## Презентации к докладам

- [Как выбирать типы данных в PostgreSQL](https://vodobryshkin.github.io/db-guides/slides/data-types-and-patterns.pdf)

  Доклад, посвящённый типам данных в PostgreSQL. Рассказывается о том, когда использовать ENUM, DOMAIN и составные типы. На примерах показаны паттерны использования встроенных типов.

- [Предметная область и нормализация](https://vodobryshkin.github.io/db-guides/slides/understanding-normalization.pdf)

  Доклад, главная цель которого — это показать, как правила предметной области определяют процесс нормализации с начала и до конца.

## Сборка

Для сборки нужны `make`, `curl`, `tar` и поддержка распаковки XZ. Поддерживаются Linux и macOS на x86_64 и ARM64, а также Windows через MSYS2.

На macOS `make` можно установить вместе с Command Line Tools:

```sh
xcode-select --install
```

На Windows установите [MSYS2](https://www.msys2.org/) и выполните в его терминале:

```sh
pacman -S --needed make curl tar unzip xz
```

Все команды сборки на Windows выполняйте в терминале MSYS2.

Для сборки перейдите в корень репозитория и выполните:

```sh
make setup
make
```

Typst, шрифты и пакеты скачиваются автоматически. Готовые PDF сохраняются в `dist/reports/` и `dist/slides/`.

Основные команды:

```sh
make reports # собрать все доклады
make slides  # собрать все презентации
```

Также можно собрать одну презентацию/доклад с помощью команд:

```sh
make report-<title>  # собрать конкретный доклад с названием файла <title>.typ
make slides-<title>  # собрать конкретную презентацию с названием файла <title>.typ
```

Например:

```sh
make report-chart-formatting-and-styleguide
make slides-data-types-and-patterns
```