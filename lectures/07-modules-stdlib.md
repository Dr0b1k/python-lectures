# Лекция 7. Модули и стандартная библиотека

[← Лекция 6](06-dicts-functions-recursion.md) · [Содержание](../README.md) · [Лекция 8 →](08-pandas-fms.md)

Модуль — файл с готовым кодом, который подключают командой `import`. В Python «батарейки в комплекте»: чтение CSV, даты, работа с папками и статистика уже есть в стандартной библиотеке. Прежде чем писать своё, поищите там.

## Как подключать

```python
import math                     # весь модуль: math.sqrt(2)
import statistics as st         # короткое имя: st.mean(x)
from pathlib import Path        # одно имя: Path("data")
```

Импорты пишут в начале файла. Свой модуль — это просто файл, например `geo_utils.py`, рядом с программой: `import geo_utils`. Что внутри модуля, покажут `dir(math)` и `help(math.sqrt)`.

## Самое полезное из стандартной библиотеки

| Модуль | Для чего | Пример |
| --- | --- | --- |
| `pathlib` | пути и папки | `Path("data").glob("*.csv")` |
| `os`, `os.path` | папки и файлы по-старому | `os.listdir(".")` |
| `sys` | сведения о Python | `sys.version` |
| `collections` | счётчики и удобные коллекции | `Counter(minerals).most_common(3)` |
| `statistics` | среднее, медиана, стандартное отклонение | `statistics.median(x)` |
| `datetime` | даты и сроки работ | `date(2026, 6, 1) - date.today()` |
| `csv` | таблицы журналов | `csv.DictReader(f, delimiter=";")` |
| `json` | структуры из словарей и списков | `json.dump(d, f, ensure_ascii=False, indent=2)` |
| `re` | поиск по шаблону | найти все номера скважин в тексте |
| `random` | случайные выборки | `random.sample(samples, 5)` |
| `sqlite3` | база данных в одном файле | — |

## Работа с файлами и папками

```python
from pathlib import Path
import csv

folder = Path("logs")
for path in folder.glob("*.csv"):              # все CSV в папке
    with open(path, encoding="utf-8") as f:
        for row in csv.DictReader(f, delimiter=";"):
            depth = float(row["depth"])         # из CSV всё читается строками
            print(path.name, depth)
```

`with open(...) as f:` сам закроет файл после работы. `Path` удобнее строки: части пути склеиваются через `/`, а `.name`, `.stem`, `.suffix` дают имя, имя без расширения и расширение.

## Сторонние пакеты

Чего нет в стандартной библиотеке, ставят из каталога PyPI командой `python -m pip install имя` в терминале или `!pip install имя` в Colab. Геологу пригодятся `pandas` (таблицы, [лекция 8](08-pandas-fms.md)), `lasio` (каротаж LAS), `rasterio` (растры), `mplstereonet` (стереосетки).

## Типичные ошибки

- Свой файл назвали `random.py` или `csv.py` — он заслоняет настоящий модуль.
- Числа из CSV — это строки: нужен `float(...)`.
- CSV из русского Excel читается «кракозябрами» или одним столбцом — нужны `encoding="cp1251"` и `delimiter=";"`.
- `ModuleNotFoundError` после `pip` — пакет поставлен в другой Python. Имя для `pip` не всегда совпадает с именем для `import`.

## Проверьте себя

1. С помощью `Counter` найдите три самые частые породы в списке.
2. Выведите имена всех CSV-файлов в папке через `Path.glob`.
3. Посчитайте, сколько дней осталось до начала полевого сезона, через `datetime`.
