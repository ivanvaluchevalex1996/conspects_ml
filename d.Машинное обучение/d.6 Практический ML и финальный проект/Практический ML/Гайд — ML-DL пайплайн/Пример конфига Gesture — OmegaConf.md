# Пример конфига Gesture — OmegaConf

**📎 Родитель:** [Гайд — хороший ML-DL пайплайн](./Гайд%20—%20хороший%20ML-DL%20пайплайн.md) §3 · ролик [pD9_EMUBcpo](https://www.youtube.com/watch?v=pD9_EMUBcpo) · 🎬 разбор конфига [8:42](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=522)–[35:37](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2137)

**Код как у ментора в репо:** [`config_gesture_example.py`](./config_gesture_example.py) · локально: `python config_gesture_example.py` → YAML с подставленными `${…}`.

В репозитории Gesture блок обучения называется **`training`** (в гайде для краткости часто пишут `train` — тот же смысл).

---

## Зачем этот файл

Чтобы сверять **таблицы §3 гайда** с **реальным dict**, который показывает Тимакин: пути, warmup, cosine, фолды, custom optimizer/loss.

---

## Интерполяции OmegaConf

| Строка в конфиге | После `OmegaConf.resolve` |
| --- | --- |
| `paths.path_to_checkpoints` = `./checkpoints/${general.experiment_name}` | `./checkpoints/200e` |
| `model.params.num_class` = `${general.num_classes}` | `250` |
| `optimizer.params.lr` = `${training.lr}` | `1e-6` (= `1e-4 / 100`) |

---

## Почему в конфиге нет `name: WarmupScheduler`

В ролике «warmup scheduler» звучит как **одна кривая**: сначала lr **растёт**, потом **падает** · 🎬 [17:51](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1071)–[18:06](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1086). В YAML это **разнесено на две части** + код:

| Фаза кривой | Где в конфиге | Где в репозитории |
| --- | --- | --- |
| **Рост** lr (warmup) | `training.warmup_scheduler`, `warmup_epochs`, `warmup_multiplier` и урезанный `training.lr` | `utils` / `train_functions`: по эпохам **поднимает** lr у optimizer (часто до `lr × warmup_multiplier`) |
| **Спад** lr (cosine) | `scheduler.name: CosineAnnealingLR`, `T_max`, `eta_min` | тот же `utils`: создаётся **отдельный** планировщик; `T_max` = эпохи **минус** warmup · 🎬 [35:20](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2120) |

В блоке **`scheduler`** намеренно только **CosineAnnealingLR** — это «классический» планировщик, который **только снижает** lr. Warmup **не дублируют** второй строкой `name: Warmup…`, чтобы не плодить два несогласованных scheduler в одном dict.

Итог: поведение из видео **есть**, но смотреть нужно **`training` + `scheduler` + Python** (`get_scheduler`, вызов `scheduler.step()` и ветка warmup в цикле эпох), а не только ключ `scheduler`.

```text
lr
 │      ╱╲
 │     ╱  ╲___          ← warmup: training.*
 │    ╱       ╲        ← cosine: scheduler.*
 └──────────────────► epoch
      5 ep    195 ep (T_max)
```

---

## Warmup на этом примере · 🎬 [17:40](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1060) · [17:50](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1070)

| Поле | Значение | Смысл |
| --- | --- | --- |
| `training.lr` | `1e-4 / 100` = **1e-6** | Стартовый lr в **optimizer** (до разогрева) |
| `warmup_multiplier` | **100** | За warmup lr **в 100 раз** вырастает → плато **1e-4** |
| `warmup_epochs` | **5** | Рост lr — первые 5 эпох |
| `warmup_scheduler` | `True` | Включить разогрев в коде `utils` / train loop |

**Плато после warmup:** \(10^{-4}\). **Старт:** \(10^{-6}\).

**Cosine после warmup:**

| Поле | Значение | Смысл |
| --- | --- | --- |
| `num_epochs` | 200 | Потолок эпох |
| `scheduler.params.T_max` | **195** | Cosine на **остальные** эпохи: \(200 - 5\) |
| `eta_min` | `1e-8` | Минимальный lr в хвосте cosine |

Связь с [урок 8](../Урок%208.%20Процесс%20тренировки/Урок%208.%20Процесс%20тренировки.md) §4 · [d.4.36](../../../d.4%20Deep%20Learning/d.4.36%20Оптимизация%20и%20обучение%20в%20DL/d.4.36%20Оптимизация%20и%20обучение%20в%20DL.md) §2.6.

---

## Карта секций → гайд

| Секция в `.py` | Гайд | 🎬 |
| --- | --- | --- |
| `general` | §3.1 | [12:22](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=742) |
| `paths` | §3.2 | [16:04](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=964) |
| `training` | §3.3 | [17:16](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1036) |
| `dataloader_params` | §3.4 | [26:13](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1573) |
| `split` | §3.5 | [30:56](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1856) |
| `model` | §3.6 | [31:50](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1910) |
| `augmentations` | §3.6 | [33:05](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1985) |
| `optimizer` | §3.6 | [33:55](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2035) |
| `scheduler` | §3.6 | [34:35](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2075) |
| `loss` / `metric` | §3.6 | [35:37](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2137) |
| `logging` | §3.7 | [26:00](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1560) |

---

## Поля, на которые смотреть при эксперименте

| Поле | В примере | Заметка |
| --- | --- | --- |
| `general.seed` | `0xFACED` (642061) | Детерминизм · §4 гайда |
| `split.folds_to_train` | `[2,3,4,0,1]` | Порядок фолдов (нестабильные раньше) · [31:07](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1867) |
| `training.early_stopping_epochs` | 100 | Терпение на val без улучшения · [урок 5](../Урок%205.%20Валидация/Урок%205.%20Валидация.md) |
| `training.gradient_accumulation` | `False` | `gradient_accumulation_steps: 8` — заготовка, если включишь · [20:43](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1243) |
| `optimizer.name` | `/custom/Ranger` | Класс в `objects/`, не `torch.optim.Adam` |
| `loss.name` | `/custom/ArcFaceLoss` | Метрический loss соревнования; метрика в конфиге — `accuracy_score` |
| `paths.*` | пути Kaggle автора | На своей машине меняешь только **paths** (и при необходимости `device`) |

---

## Навигация

| | |
| --- | --- |
| **Гайд целиком** | [Гайд — хороший ML-DL пайплайн](./Гайд%20—%20хороший%20ML-DL%20пайплайн.md) |
| **Урок 1, п. 1** | [Урок 1. Интро. Пайплайн](../Урок%201.%20Интро.%20Пайплайн.md) |