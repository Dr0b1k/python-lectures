# Шпаргалка по курсу

[← Содержание](README.md)

| Задача | Команда | Лекция |
| --- | --- | --- |
| вывести на экран | `print(a, b)` | [1](lectures/01-algorithm-types-conditions.md) |
| ввести число | `x = float(input("x: "))` | [1](lectures/01-algorithm-types-conditions.md) |
| узнать тип | `type(x)` | [1](lectures/01-algorithm-types-conditions.md) |
| целая часть и остаток | `a // b`, `a % b` | [1](lectures/01-algorithm-types-conditions.md) |
| корень, синус | `import math`, `math.sqrt(x)`, `math.sin(math.radians(30))` | [2](lectures/02-arithmetic-math-logic.md) |
| выбор варианта | `if …: elif …: else:` | [1–2](lectures/02-arithmetic-math-logic.md) |
| повторять, пока условие верно | `while условие:` | [3–4](lectures/03-04-loops.md) |
| перебрать элементы | `for x in список:` | [3–4](lectures/03-04-loops.md) |
| числа от 1 до n | `range(1, n + 1)` | [3–4](lectures/03-04-loops.md) |
| выйти из цикла / пропустить шаг | `break` / `continue` | [3–4](lectures/03-04-loops.md) |
| часть строки | `s[2:5]`, `s[::-1]` | [5](lectures/05-strings-lists.md) |
| разобрать строку файла | `line.strip().split(";")` | [5](lectures/05-strings-lists.md) |
| число с запятой | `float(s.replace(",", "."))` | [5](lectures/05-strings-lists.md) |
| текст с числом | `f"Au = {au:.2f} г/т"` | [5](lectures/05-strings-lists.md) |
| добавить в список | `x.append(v)` | [5](lectures/05-strings-lists.md) |
| новый список по правилу | `[v * 2 for v in x if v > 0]` | [5](lectures/05-strings-lists.md) |
| значение по ключу | `d.get("au", 0)` | [6](lectures/06-dicts-functions-recursion.md) |
| пары словаря | `for k, v in d.items():` | [6](lectures/06-dicts-functions-recursion.md) |
| своя функция | `def f(x): return x * 2` | [6](lectures/06-dicts-functions-recursion.md) |
| подсчёт частот | `Counter(x).most_common(3)` | [7](lectures/07-modules-stdlib.md) |
| файлы в папке | `Path("data").glob("*.csv")` | [7](lectures/07-modules-stdlib.md) |
| прочитать таблицу | `pd.read_csv(url, encoding="utf-8-sig")` | [8](lectures/08-pandas-fms.md) |
| первый взгляд | `df.head()`, `df.shape`, `df.describe()` | [8](lectures/08-pandas-fms.md) |
| отбор строк | `df[(df["a"] > 1) & (df["b"] < 5)]` | [8](lectures/08-pandas-fms.md) |
| среднее по группам | `df.groupby("g")["a"].mean()` | [8](lectures/08-pandas-fms.md) |
| убрать пропуски в нужных столбцах | `df.dropna(subset=["a", "b"])` | [8](lectures/08-pandas-fms.md) |
| график | `df["a"].plot(kind="hist")` | [8](lectures/08-pandas-fms.md) |
