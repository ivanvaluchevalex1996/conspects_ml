# Pipeline — prep и model (`fit`)

**Урок 4** · [§1 fit на train](<Урок 4. EDA. Препроцессинг.md>) · [урок 5. Валидация](../Урок%205.%20Валидация/Урок%205.%20Валидация.md) · [Лики и fit](../Урок%205.%20Валидация/Лики%20и%20fit.md) · [k-fold — срез и эпохи](../Урок%205.%20Валидация/k-fold%20—%20срез,%20эпохи%20и%20early%20stopping.md) · [урок 6](../Урок%206.%20Research%20и%20Baseline/Урок%206.%20Research%20и%20Baseline.md) §5 baseline · [урок 7](../Урок%207.%20Моделирование/Урок%207.%20Моделирование.md) §7 (смена `model`) · [d.3.25](../../../d.3%20Classic%20ML/d.3.25%20Кросс-валидация/d.3.25%20Кросс-валидация.md) — **25.6** · [d.3.25.6](../../../d.3%20Classic%20ML/d.3.25%20%D0%9A%D1%80%D0%BE%D1%81%D1%81-%D0%B2%D0%B0%D0%BB%D0%B8%D0%B4%D0%B0%D1%86%D0%B8%D1%8F/%D0%BF%D1%80%D0%B8%D0%BC%D0%B5%D1%80%D1%8B/d.3.25.6%20Pipeline%20%D0%B2%20%D0%BA%D1%80%D0%BE%D1%81%D1%81-%D0%B2%D0%B0%D0%BB%D0%B8%D0%B4%D0%B0%D1%86%D0%B8%D0%B8.md)

**Курс Practical ML:** [1](../Урок%201.%20Интро.%20Пайплайн.md) · [2](../Урок%202.%20Задача%20и%20таргет.%20Метрики%20и%20функции%20потерь.md) · [3](../Урок%203.%20Продвинутые%20задачи%20в%20ML&DL.md) · **4** ([главный](<Урок 4. EDA. Препроцессинг.md>)) · [5](../Урок%205.%20Валидация/Урок%205.%20Валидация.md) · [6](../Урок%206.%20Research%20и%20Baseline/Урок%206.%20Research%20и%20Baseline.md) · [7](../Урок%207.%20Моделирование/Урок%207.%20Моделирование.md)

**Назад:** [Урок 4](<Урок 4. EDA. Препроцессинг.md>) · [Пропуски (NaN)](<Пропуски (NaN).md>) · [урок 1](../Урок%201.%20Интро.%20Пайплайн.md)

<a id="шпаргалка"></a><a id="cheatsheet"></a>

## Шпаргалка

**Смысл:** `fit` = **запомнить** · `transform` = **применить** (prep — на **train и val**).

**`prep.fit` vs `prep.transform`:** в `prep` сидят **imputer** и **scaler**. На **`prep.fit(X_train)`** sklearn **по очереди** считает по train (медиана, μ/σ) и **кладёт числа внутрь** этих объектов — **как заполнять и в каком масштабе**, но **ячейки в `X_train` снаружи ещё не меняются**. На **`prep.transform(X)`** уже **подставляются** NaN и масштаб → **новая** готовая таблица (`X_tr` / `X_va`).

**Почему `prep.fit` только train:** если в `fit` попадёт **val**, его значения войдут в медиану/μ/σ → на проверке фичи уже **«знают» val** (механика **B**, [лик](../Урок%205.%20Валидация/Лики%20и%20fit.md); метрика **завышена**, хотя **`model.fit` на val** ты и не делал. Честно: `fit(train)` → `transform(val)`.

**Итог:** `prep.fit` — **только train** (правила). `prep.transform` — **train и val** (одни и те же правила). На val **нет** `prep.fit` и **нет** `model.fit` — только **`transform`** + **`predict`**.

| Имя | Что запоминает / делает |
| --- | --- |
| `prep` | imputer + scaler (вложенный `Pipeline`), не модель |
| `prep.fit(X_train)` | правила для **X** (медиана, μ/σ) — **без `y`**, **без val в аргументе** |
| `prep.transform` | готовая таблица |
| `model.fit(X_tr, y_train)` | веса для **y** |
| `pipe` | `prep` + `model`; `pipe.fit` = оба `fit` на train внутри |

**Train → val**

```python
prep.fit(X_train)
X_tr = prep.transform(X_train)
X_va = prep.transform(X_val)
model.fit(X_tr, y_train)
y_pred = model.predict(X_va)
```

То же: `pipe.fit(X_train, y_train)` · `pipe.predict(X_val)`.

**Val в `fit` нет** — не флаг в sklearn, а **ты** в `fit` передаёшь только train. Лик: `fit` на train+val · [урок 5](../Урок%205.%20Валидация/Лики%20и%20fit.md).

**k-fold:** на каждом фолде снова `prep.fit(только train фолда)` · `cross_val_score(pipe, …)` или [k-fold — срез, эпохи и early stopping](../Урок%205.%20Валидация/k-fold%20—%20срез,%20эпохи%20и%20early%20stopping.md). **Плохо:** `prep.fit(X_all)` до CV.

**Перед ноутбуком:** в `fit` только train? статистики **без** val?

**Аналогия:** train — пишешь **шпаргалку** (prep) и **учишься** (model); val — только **transform** + predict, без переписывания шпаргалки.

---

<a id="prep-fit-razhevka"></a>

## Что делает `prep.fit(X_train)`

См. абзац **над таблицей** в [шпаргалке](#шпаргалка). **Пример:** train `20, 30, NaN, 40` → после `fit`: «пустое → **35**»; после `transform` — NaN стали **35** (на train и val, без нового `fit` на val).

| | `prep.fit` | `model.fit` |
| --- | --- | --- |
| Вход | `X_train` | `X_tr` + `y_train` |
| Запоминает | правила фич | предсказание **y** |

```
X_train ──► prep.fit ──► transform ──► model.fit
                         transform(val) ──► predict
```

---

## Пример кода: собрать `pipe`

```python
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.pipeline import Pipeline

prep = Pipeline([
    ("imputer", SimpleImputer(strategy="median")),
    ("scaler", StandardScaler()),
])
model = LogisticRegression(max_iter=1000)
pipe = Pipeline([("prep", prep), ("model", model)])
```

`prep` — имя переменной, не отдельный класс sklearn.

---

## Внутри `pipe.fit` / `pipe.predict` (один проход)

**`pipe.fit(X_train, y_train)`:** imputer.fit → transform(train) → scaler.fit → transform → **model.fit**.

**`pipe.predict(X_val)`:** только **transform** imputer/scaler на val → **predict**. Новых `fit` на val **нет**.

---

## Путаницы

| Миф | Факт |
| --- | --- |
| `transform` только val | **train и val**; без `fit` на val |
| `prep.fit` = model | prep = **X**, model = **y** |
| только `model.fit` в туториалах | в `pipe.fit` уже есть **prep.fit** |
| CatBoost без prep в коде | своя обработка; sklearn — явный `Pipeline` |

Правило [§1](Урок 4. EDA. Препроцессинг.md): всё, что учится на данных — `fit` train; val — `transform`. Один и тот же `prep` + смена `model` — честное сравнение семейств на val ([урок 7](../Урок%207.%20Моделирование/Урок%207.%20Моделирование.md) §7).

**Дальше по курсу:** [6 — baseline](../Урок%206.%20Research%20и%20Baseline/Урок%206.%20Research%20и%20Baseline.md) → [7 — моделирование](../Урок%207.%20Моделирование/Урок%207.%20Моделирование.md).