# Лабораторная работа № 6. CSS Grid Layout

**Дисциплина:** Информационные технологии и программирование
**Студент:** Трушинский Степан Андреевич, группа ПИЖ-б-о-26-2
**Вариант:** 10, продвинутый уровень

## Цель работы

Освоить построение двумерных макетов веб-страниц средствами CSS Grid Layout, изучить синтаксис и свойства грид-контейнера (display: grid, grid-template-columns, grid-template-rows, grid-template-areas, gap, justify-content, align-content) и грид-элементов (grid-column, grid-row, grid-area, justify-self, align-self), научиться применять функции repeat(), minmax(), fit-content() и параметры auto-fill/auto-fit для создания адаптивных сеток, а также реализовать область именованных линий и именованных областей (grid-template-areas). Научиться сочетать Grid с изученным ранее Flexbox для вложенной разметки. Закрепить навыки оформления кода в соответствии со стилевыми стандартами, работы с инструментами разработчика (Grid Inspector) и размещения проекта в удалённом репозитории.

## Задание

Создать интерфейс «Дашборд серверной инфраструктуры» (стойки, серверы, инциденты) на CSS Grid: каркас из 8 именованных областей через `grid-template-areas` (плюс вложенная карта из 3 областей внутри `<main>`, всего 11), собственные именованные линии, `grid-auto-flow: dense` для виджетов разного размера, `grid-column: span n`, сочетание Grid и Flexbox во всех компонентах, `minmax(160px, 1fr)` и `minmax(min-content, max-content)`, `fit-content()`, `auto-fit` и `auto-fill`.

## Архитектура сетки

### Треки и единицы

| Сетка | Столбцы | Строки | Почему так |
|---|---|---|---|
| `.dash` (каркас) | `220px minmax(0, 1fr) 280px` (3) | `auto auto auto auto 1fr auto` (6) | Боковая панель и правая колонка фиксированы, чтобы навигация и журнал не «плавали»; центр гибкий, `minmax(0, 1fr)` не даёт ему выталкивать содержимое; строка 5 (`1fr`) растягивает журнал инцидентов |
| `.dash__content` | `minmax(0, 1fr)` (1) | неявные, `auto` | Три блока друг под другом |
| `.kpi-grid` | `repeat(auto-fit, minmax(160px, 1fr))` | `minmax(96px, auto)` | Плитки сводки растягиваются на всю ширину |
| `.rack-grid` | `repeat(auto-fit, minmax(260px, 1fr))` | неявные | Число стоек в строке подбирается автоматически |
| `.widgets` | `[widgets-start] repeat(auto-fill, minmax(200px, 1fr)) [widgets-end]` | `minmax(96px, auto)` | Виджеты фиксированной минимальной ширины, плотная упаковка `dense` |
| `.server` | `minmax(0, 1fr) minmax(min-content, max-content) auto` (3) | 1 | Имя гибкое и обрезается многоточием, нагрузка и статус по содержимому |
| `.meter-row` | `fit-content(7.5rem) minmax(0, 1fr) auto` (3) | 1 | Подпись по содержимому, но не шире 7,5rem; шкала занимает остаток |
| `.incident` | `[incident-time] auto [incident-text] minmax(0, 1fr)` (2) | неявные | Время слева, текст и статус справа |

**Как масштабируется:** все размеры вынесены в CSS-переменные в `:root` (`--gap`, `--sidebar-width`, `--aside-width`, `--card-min`, `--widget-min`, `--rack-min`, `--row-min`, `--label-max`). Число столбцов внутренних сеток подбирается автоматически функциями `auto-fit` и `auto-fill`. Для узких экранов меняется только «карта областей» в медиазапросах, разметка HTML не трогается.

### Карта областей и схема линий

Каркас `.dash` (линии нумеруются с 1; столбцы: 1–4, строки: 1–7):

```
  линия столбца:   1                   2                   3                4
  линия строки 1 ┌──────────────────────────────────────────────────────────┐
                 │ header                                                    │
  линия строки 2 ├──────────────────────────────────────────────────────────┤
                 │ alert                                                     │
  линия строки 3 ├─────────────┬────────────────────────────────────────────┤
                 │             │ toolbar                                    │
  линия строки 4 │             ├──────────────────────────┬─────────────────┤
                 │   sidebar   │                          │ telemetry       │
  линия строки 5 │             │         content          ├─────────────────┤
                 │             │                          │ incidents       │
  линия строки 6 ├─────────────┴──────────────────────────┴─────────────────┤
                 │ footer                                                    │
  линия строки 7 └──────────────────────────────────────────────────────────┘
                   220px         minmax(0, 1fr)             280px
```

| Область | Столбцы (линии) | Строки (линии) |
|---|---|---|
| header | 1 / 4 | 1 / 2 |
| alert | 1 / 4 | 2 / 3 |
| sidebar | 1 / 2 | 3 / 6 |
| toolbar | 2 / 4 | 3 / 4 |
| content | 2 / 3 | 4 / 6 |
| telemetry | 3 / 4 | 4 / 5 |
| incidents | 3 / 4 | 5 / 6 |
| footer | 1 / 4 | 6 / 7 |

Внутри `<main>` вторая карта: `summary`, `racks`, `widgets` (один столбец, три строки). Всего 11 именованных областей.

**Именованные линии.** Неявные линии создаются самими областями (`header-start`, `header-end`, `sidebar-start`, `content-end` и др.). Собственные именованные линии заданы явно:

| Линии | Где заданы | Где использованы |
|---|---|---|
| `widgets-start`, `widgets-end` | `.widgets` | `.widget--full { grid-column: widgets-start / widgets-end; }` |
| `incident-time`, `incident-text` | `.incident` | `.incident__status { grid-column: incident-text; }` |

### Grid и Flexbox: обоснование выбора для каждого блока

| Блок | Что применено | Обоснование |
|---|---|---|
| Каркас страницы `.dash` | Grid | Двумерная структура: шапка, три колонки, подвал |
| Содержимое `.dash__content` | Grid | Вложенная карта областей |
| Шапка, подвал, уведомление, легенда | Flexbox | Один ряд: элементы по краям, перенос при нехватке места |
| Боковая панель и навигация | Flexbox | Вертикальная колонка, версия прижата `margin-top: auto` |
| Сводка `.kpi-grid` | Grid | Адаптивная сетка плиток без медиазапросов |
| Плитка `.kpi` | Flexbox | Подпись сверху, значение внизу (Grid → Flexbox) |
| Стойки `.rack-grid` | Grid | Карточки подбирают число столбцов автоматически |
| Стойка `.rack` | Flexbox | Колонка: заголовок, расположение, список (Grid → Flexbox) |
| Строка сервера `.server` | Grid | Три колонки с разными правилами размера (Flexbox → Grid) |
| Виджеты `.widgets` | Grid | Плотная упаковка блоков разного размера |
| Виджет `.widget` | Flexbox | Колонка: заголовок, значение, пояснение (Grid → Flexbox) |
| Строка шкалы `.meter-row` | Grid | Подпись, шкала и значение выровнены по колонкам |
| Журнал `.incident` | Grid | Время и текст в двух колонках, статус под текстом |

## Реализация

### Каркас: карта областей

```css
.dash {
    display: grid;
    grid-template-columns: var(--sidebar-width) minmax(0, 1fr) var(--aside-width);
    grid-template-rows: auto auto auto auto 1fr auto;
    grid-template-areas:
        "header  header  header"
        "alert   alert   alert"
        "sidebar toolbar toolbar"
        "sidebar content telemetry"
        "sidebar content incidents"
        "footer  footer  footer";
    gap: var(--gap);
    min-height: 100vh;
}

.dash__header { grid-area: header; }
.dash__sidebar { grid-area: sidebar; }
```

### Виджеты: auto-fill, dense, span и именованные линии

```css
.widgets {
    display: grid;
    grid-template-columns: [widgets-start] repeat(auto-fill, minmax(var(--widget-min), 1fr)) [widgets-end];
    grid-auto-rows: minmax(var(--row-min), auto);
    grid-auto-flow: dense;
    gap: var(--gap);
}

.widget--wide { grid-column: span 2; }
.widget--full { grid-column: widgets-start / widgets-end; }
```

### Строка сервера: minmax(min-content, max-content)

```css
.server {
    display: grid;
    grid-template-columns: minmax(0, 1fr) minmax(min-content, max-content) auto;
    align-items: center;
    column-gap: var(--gap);
}
```

### Строка шкалы: fit-content()

```css
.meter-row {
    display: grid;
    grid-template-columns: fit-content(var(--label-max)) minmax(0, 1fr) auto;
    column-gap: var(--gap);
}
```

### Перестройка каркаса на планшете

```css
@media (max-width: 1100px) {
    .dash {
        grid-template-columns: var(--sidebar-width) minmax(0, 1fr);
        grid-template-areas:
            "header  header"
            "alert   alert"
            "sidebar toolbar"
            "sidebar content"
            "sidebar telemetry"
            "sidebar incidents"
            "footer  footer";
    }
}
```

### Использованные свойства и функции Grid

| Свойство / функция | Где использовано |
|---|---|
| `display: grid` | `.dash`, `.dash__content`, `.kpi-grid`, `.rack-grid`, `.widgets`, `.server`, `.meter-row`, `.incident` |
| `grid-template-columns` / `grid-template-rows` | все грид-контейнеры |
| `grid-template-areas`, `grid-area` | `.dash`, `.dash__content` |
| `gap` | все грид-контейнеры |
| `repeat()` | `.kpi-grid`, `.rack-grid`, `.widgets` |
| `minmax()` | `.dash`, `.kpi-grid`, `.rack-grid`, `.widgets`, `.server`, `.meter-row`, `.incident` |
| `minmax(160px, 1fr)` | `.kpi-grid` (через `--card-min`) |
| `minmax(min-content, max-content)` | `.server` |
| `fit-content()` | `.meter-row` |
| `auto-fit` | `.kpi-grid`, `.rack-grid` |
| `auto-fill` | `.widgets` |
| `grid-auto-rows` | `.kpi-grid`, `.widgets` |
| `grid-auto-flow: dense` | `.widgets` |
| `grid-column: span 2` | `.widget--wide` |
| `grid-column` по именованным линиям | `.widget--full`, `.incident__status` |
| `justify-self` | `.incident__status` |

## Результаты проверки при разной ширине окна

| Ширина | Каркас | Сводка (4 плитки) | Стойки | Виджеты |
|---|---|---|---|---|
| 1920 px | 220 / 1372 / 280 px | 4 × 327,5 px | 3 в строке (по 440,7 px) | 6 столбцов по ≈ 214 px |
| 1366 px | 220 / 818 / 280 px | 4 × 189 px | 2 в строке (по 390 px), третья на второй строке | 3 столбца по 256 px |
| 1024 px | 2 столбца: 220 / 768 px, телеметрия и журнал под контентом | 4 × 176,5 px | 2 в строке (по 365 px) | 3 столбца по ≈ 239 px |
| 600 px | 1 столбец (576 px), все области друг под другом | 3 в строке по 175,3 px, четвёртая ниже | 2 в строке (по 269 px) | 1 столбец (550 px), `span 2` сброшен |

Значения измерены в браузере без учёта полосы прокрутки. Горизонтальной прокрутки при всех ширинах нет.

### Эксперимент: grid-auto-flow: dense

При ширине 1366 px (3 столбца) виджеты «Температура» и «Диски» в DOM идут после двух широких виджетов. С `dense` они встают в третий столбец рядом с широкими (позиции 793, 933 и 793, 1065), а дыр нет. Если заменить `dense` на `row`, «Температура» уходит на вторую строку, в первой остаётся пустая ячейка, а нижний край сетки опускается примерно на 121 px (виджет «Резервное копирование» оказывается на 1456 px вместо 1335 px).

## Эксперимент auto-fit / auto-fill

Сетка `.kpi-grid` (`repeat(..., minmax(160px, 1fr))`), контейнер шириной 1346 px при окне 1920 px (при окне 1366 px контейнер 792 px):

| Окно | Число карточек | auto-fit | auto-fill |
|---|---|---|---|
| 1920 px | 4 | 7 треков, 3 схлопнуты (0 px), карточки по 327,5 px на всю ширину | 7 треков по 182 px, карточки по 182 px, справа 3 пустых трека |
| 1920 px | 2 | карточки по 667 px на всю ширину | карточки по 182 px, справа 5 пустых треков |
| 1366 px | 4 | 4 трека, карточки по 189 px | 4 трека, карточки по 189 px (различия нет: карточек ровно столько, сколько треков) |
| 1366 px | 2 | карточки по 390 px | карточки по 189 px, справа 2 пустых трека |

**Вывод:** `auto-fit` схлопывает пустые треки, поэтому оставшиеся элементы растягиваются на всю ширину. `auto-fill` сохраняет пустые треки, поэтому элементы остаются шириной не меньше минимума и прижаты влево. Для сводки выбран `auto-fit` (плитки должны занимать всю ширину), для виджетов `auto-fill` (одинаковая ширина «кирпичей» независимо от их числа).

## Скриншоты

- Общий вид (1920 px): <img width="1334" height="872" alt="image" src="https://github.com/user-attachments/assets/f225119c-ca4e-4306-a822-4530c743b2ad" />
- Ширина 1366 px: <img width="1322" height="878" alt="image" src="https://github.com/user-attachments/assets/b4249f6d-61a4-4473-9b1b-9aab1ab4ea19" />
- Ширина 1024 px: <img width="1033" height="879" alt="image" src="https://github.com/user-attachments/assets/6852abea-b07e-4288-8e04-b8a680d126b8" />
- Grid Inspector каркаса `.dash` с номерами линий и именами областей: <img width="1315" height="852" alt="image" src="https://github.com/user-attachments/assets/aba2dd53-11f8-42e8-b7f1-ad4e20b621d8" />
- Grid Inspector сетки `.widgets` с именованными линиями: <img width="1315" height="861" alt="image" src="https://github.com/user-attachments/assets/deca62bd-eac8-4048-b4a9-c3853de58d3e" />
- Эксперимент `auto-fit` / `auto-fill`: <img width="1334" height="876" alt="image" src="https://github.com/user-attachments/assets/d6b79d94-f490-4ab7-9f72-d89956c40156" />, <img width="1321" height="867" alt="image" src="https://github.com/user-attachments/assets/ab8586b4-cdd4-4192-980e-f0402ed1c67e" />
## Соблюдение стилевых стандартов
- **Файлы:** `index.html`, один внешний файл `css/styles.css` с оглавлением и комментариями-заголовками блоков (`/* ===== 3. Каркас ===== */`), `README.md`.
- **CSS-переменные:** размеры сеток, отступы, шрифты и цвета вынесены в `:root` (`--gap`, `--sidebar-width`, `--card-min`, `--color-alarm` и др.).
- **Без магических чисел:** размеры выражены через `fr`, `minmax()`, `clamp()` и переменные.
- **БЭМ:** блок `dash`, элементы `dash__header`, `dash__sidebar`, модификаторы `rack--alarm`, `widget--wide`, `incident--warn`.
- **Порядок свойств:** позиционирование → сетка и блочная модель → типографика → цвета и декор.
- **Оформление:** отступ 4 пробела, каждое объявление на отдельной строке, сброс `box-sizing: border-box` один раз в начале файла.
- **Доступность:** семантические теги, `aria-label` у навигации и шкал, статус передаётся текстом, а не только цветом.
- **Подсветка кода в отчёте:** блоки кода указаны с языком (`html`, `css`, `bash`), в единой схеме GitHub/GitVerse.
## Как проверить
Откройте `index.html` в браузере. Нажмите F12, на вкладке Elements у `.dash` включите значок `grid`, а в панели Layout включите отображение номеров линий и имён областей. Измените ширину окна и убедитесь, что карта областей перестраивается на 1100 и 720 px. Валидность проверяется на https://validator.w3.org/ и https://jigsaw.w3.org/css-validator/.

## Вывод

В ходе работы я освоил построение двумерных макетов на CSS Grid: явную сетку с `grid-template-areas`, именованные линии, функции `repeat()`, `minmax()`, `fit-content()`, режимы `auto-fit` и `auto-fill`, плотную упаковку `dense` и размещение `span`. Наибольшие сложности вызвали две вещи: если элемент с `grid-column` по именованным линиям растянуть на всю сетку, `auto-fit` перестаёт схлопывать пустые треки (из-за этого пришлось убрать такой элемент из сводки), и без `minmax(0, 1fr)` колонки выталкивали длинное содержимое. Самыми полезными оказались `grid-template-areas` (макет читается как схема, а для адаптивности достаточно поменять карту в медиазапросе), `repeat(auto-fit, minmax())` и вложенность Grid и Flexbox. Раскладка проверена при ширине 1920, 1366, 1024 и 600 px, различие `auto-fit` и `auto-fill` подтверждено измерениями.
