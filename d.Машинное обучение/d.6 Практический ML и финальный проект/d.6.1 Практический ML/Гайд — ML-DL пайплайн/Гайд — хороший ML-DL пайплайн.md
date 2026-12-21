# Гайд. Что должно быть в хорошем ML/DL пайплайне

**📎 Гайд:** [Что должно быть в хорошем ML/DL пайплайне?](https://www.youtube.com/watch?v=pD9_EMUBcpo) · Вадим Тимакин · **вне** плейлиста Practical ML 1–12 · ~1 ч 34 мин

Развёртка **п. 1** роадмапа из [урока 1](../Урок%201.%20Интро.%20Пайплайн.md): как собрать **свой** воспроизводимый код (classic + DL), а не MLOps. Таймкоды сверены по **русским субтитрам** YouTube.

### О чём ролик

| | |
| --- | --- |
| **В двух словах** | Walkthrough **двух реальных репозиториев** (DL — жесты Kaggle, classic — MCTC Gold): конфиг → данные → train/val → чекпоинты → [**OOF**](../Урок%205.%20Валидация/OOF%20—%20out-of-fold.md) → inference; плюс **draft.ipynb** для хаоса и **main.py** для порядка. |
| **Проходим** | Граница «пайплайн vs инфраструктура»; **OmegaConf**; детерминизм; структура `main` → `run` → `train_functions`; DataLoader; CV-фолды; логи; train локально / submit на Kaggle; classic **Dataset**-пайплайн и **Solver**. |
| **Полезно унести** | Каркас, который **переживает** смену задачи; правило «всё, что меняешь в экспериментах — в конфиг»; **data checkpoint** для parity train/inference; не копировать чужой репо «вслепую». |
| **Место в курсе** | П. **1** · углубление после [урока 1](../Урок%201.%20Интро.%20Пайплайн.md) §2 · осмысленнее после [уроков 5–6](../Урок%205.%20Валидация/Урок%205.%20Валидация.md) · capstone после [урока 12](../Урок%2012.%20Ансамбли.%20Оптимизация%20инференса/Урок%2012.%20Ансамбли.%20Оптимизация%20инференса.md). |
| **Не про это** | Airflow, Docker, деплой, A/B — это ML System Design и политика компании. |

**Курс Practical ML:** [1](../Урок%201.%20Интро.%20Пайплайн.md) · … · [12](../Урок%2012.%20Ансамбли.%20Оптимизация%20инференса/Урок%2012.%20Ансамбли.%20Оптимизация%20инференса.md) · **этот гайд** (п. 1 в коде) · [📎 Kaggle — алгоритм](../Гайд%20—%20Kaggle/Гайд%20—%20алгоритм%20решения%20соревнования.md) (процесс сорева).

**С чего читать:** **«Простыми словами»** → **[конспекты по темам](#ссылки-на-конспекты-по-темам-гайда)** → таблица таймкодов → §0–§2 (идея) → §3–§8 (DL) → §9–§12 (classic) → §13–§14 (связи и вывод).

**Иконки:** **📎** этот гайд · **🟣** урок плейлиста · **📚** твой конспект (Practical ML, d.3/d.4, 🔥) · **🔥** PyTorch Дубинин · **🎬** таймкод в ролике.

В тексте: **🎬 [MM:SS](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=…)** — перейти к месту в ролике.

### Словарь

| Термин | По-простому | 📚 |
| --- | --- | --- |
| **Pipeline** | Связный Python-код: данные → препроцессинг → обучение → валидация → предсказание → артефакты; один запуск с разными гипотезами. | [урок 1](../Урок%201.%20Интро.%20Пайплайн.md) |
| **MLOps / инфра** | Оркестрация, контейнеры, мониторинг в проде — **не** тема ролика. | — |
| **OmegaConf** | Библиотека конфигов (YAML → объект в Python); гипотезы без правок кода. | [пример конфига](./Пример%20конфига%20Gesture%20—%20OmegaConf.md) |
| **OOF** (out-of-fold) | Val-pred всех фолдов на train → [конспект](../Урок%205.%20Валидация/OOF%20—%20out-of-fold.md); в репо — папка `checkpoints/OOF/` | [урок 5 §6](../Урок%205.%20Валидация/Урок%205.%20Валидация.md) · [урок 12](../Урок%2012.%20Ансамбли.%20Оптимизация%20инференса/Урок%2012.%20Ансамбли.%20Оптимизация%20инференса.md) |
| **data checkpoint** | Сохранённые правила препроцессинга (дропы колонок, cat mapping, encodings) — **то же** на inference. | [Pipeline — prep и model](../Урок%204.%20EDA.%20Препроцессинг/Pipeline%20—%20prep%20и%20model%20(fit).md) · [урок 4](../Урок%204.%20EDA.%20Препроцессинг/Урок%204.%20EDA.%20Препроцессинг.md) |
| **Solver** | Модуль, где крутятся LGB/Cat/XGB/DNN по фолдам из одного конфига. | [урок 7](../Урок%207.%20Моделирование/Урок%207.%20Моделирование.md) |
| **draft.ipynb** | Черновик для EDA и гипотез; «бардак» специально **не** в `main.py`. | [урок 4](../Урок%204.%20EDA.%20Препроцессинг/Урок%204.%20EDA.%20Препроцессинг.md) · [урок 6](../Урок%206.%20Research%20и%20Baseline/Урок%206.%20Research%20и%20Baseline.md) |

### Ссылки на конспекты (по темам гайда)

| Тема в ролике | Куда в твоих конспектах |
| --- | --- |
| Конфиг, experiment name, пути | [урок 1](../Урок%201.%20Интро.%20Пайплайн.md) · [Пример конфига Gesture](./Пример%20конфига%20Gesture%20—%20OmegaConf.md) |
| Seed, детерминизм | [урок 8](../Урок%208.%20Процесс%20тренировки/Урок%208.%20Процесс%20тренировки.md) (воспроизводимость в экспериментах) |
| Early stopping, epochs | [урок 5 §4](../Урок%205.%20Валидация/Урок%205.%20Валидация.md) · [k-fold и early stopping](../Урок%205.%20Валидация/k-fold%20—%20срез,%20эпохи%20и%20early%20stopping.md) · 🔥 [14_early_stopping](../../../../../pytorch/pytorch%20дубинин/14/14_early_stopping.ipynb) |
| lr, warmup, cosine, `T_max` | [урок 8 §4–§5](../Урок%208.%20Процесс%20тренировки/Урок%208.%20Процесс%20тренировки.md) · [d.4.36 §2.6](../../../d.4%20Deep%20Learning/d.4.36%20Оптимизация%20и%20обучение%20в%20DL/d.4.36%20Оптимизация%20и%20обучение%20в%20DL.md) · [warmup в примере конфига](./Пример%20конфига%20Gesture%20—%20OmegaConf.md) |
| **Mixed precision (AMP)** | [урок 8 §6](../Урок%208.%20Процесс%20тренировки/Урок%208.%20Процесс%20тренировки.md) · [d.4.36.2 AMP](../../../d.4%20Deep%20Learning/d.4.36%20Оптимизация%20и%20обучение%20в%20DL/d.4.36.2%20Пример%20—%20automatic%20mixed%20precision.md) · 🔥 [24_amp](../../../../../pytorch/pytorch%20дубинин/24_amp/24_amp.ipynb) |
| Gradient accumulation / clipping | [урок 8 §6](../Урок%208.%20Процесс%20тренировки/Урок%208.%20Процесс%20тренировки.md) · [d.4.35](../../../d.4%20Deep%20Learning/d.4.35%20Backpropagation/d.4.35%20Backpropagation.md) · 🔥 [24_amp](../../../../../pytorch/pytorch%20дубинин/24_amp/24_amp.ipynb) |
| DataLoader, `num_workers` | 🔥 [05–06 DataLoader](../../../../../pytorch/pytorch%20дубинин/06/06_dataset_dataloader_3.ipynb) · [урок 8 §6](../Урок%208.%20Процесс%20тренировки/Урок%208.%20Процесс%20тренировки.md) |
| CV, фолды, `Fold` | [урок 5](../Урок%205.%20Валидация/Урок%205.%20Валидация.md) · [d.3.25 CV](../../../d.3%20Classic%20ML/d.3.25%20Кросс-валидация/d.3.25%20Кросс-валидация.md) |
| Аугментации (DL) | [урок 10 §6](../Урок%2010.%20Расширение%20и%20чистка%20датасета/Урок%2010.%20Расширение%20и%20чистка%20датасета.md) |
| Optimizer (Adam, custom) | [урок 8 §2–§3](../Урок%208.%20Процесс%20тренировки/Урок%208.%20Процесс%20тренировки.md) · [d.4.36 §2](../../../d.4%20Deep%20Learning/d.4.36%20Оптимизация%20и%20обучение%20в%20DL/d.4.36%20Оптимизация%20и%20обучение%20в%20DL.md) · 🔥 [08](../../../../../pytorch/pytorch%20дубинин/08/08_активации_потери_оптимизатор.ipynb) |
| Loss / metric (ArcFace, accuracy) | [урок 2](../Урок%202.%20Задача%20и%20таргет.%20Метрики%20и%20функции%20потерь.md) · [d.1.12 §5](../../../d.1%20Введение%20в%20мл/d.1.12%20Введение%20в%20ML.md) |
| Train / val loop, checkpoint | 🔥 [11 цикл](../../../../../pytorch/pytorch%20дубинин/11/11_цикл_обучения.ipynb) · [13 save/load](../../../../../pytorch/pytorch%20дубинин/13/13_save_load.ipynb) · [урок 12 §6](../Урок%2012.%20Ансамбли.%20Оптимизация%20инференса/Урок%2012.%20Ансамбли.%20Оптимизация%20инференса.md) |
| Classic FE, CV-фичи, лики | [урок 9](../Урок%209.%20Feature%20engineering/Урок%209.%20Feature%20engineering.md) · [Лики и fit](../Урок%205.%20Валидация/Лики%20и%20fit.md) |
| Псевдолейблинг, cleaning | [урок 10](../Урок%2010.%20Расширение%20и%20чистка%20датасета/Урок%2010.%20Расширение%20и%20чистка%20датасета.md) |
| [OOF](../Урок%205.%20Валидация/OOF%20—%20out-of-fold.md), ансамбль, inference | [урок 12](../Урок%2012.%20Ансамбли.%20Оптимизация%20инференса/Урок%2012.%20Ансамбли.%20Оптимизация%20инференса.md) · [d.3.25](../../../d.3%20Classic%20ML/d.3.25%20Кросс-валидация/d.3.25%20Кросс-валидация.md) |
| TFLite / conversion (Gesture) | [урок 12 §7](../Урок%2012.%20Ансамбли.%20Оптимизация%20инференса/Урок%2012.%20Ансамбли.%20Оптимизация%20инференса.md) · [d.5.44](../../../d.5%20advanced%20Deep%20Learning/d.5.44%20Оптимизация%20нейросетей%20сжатие/d.5.44%20Оптимизация%20нейросетей%20—%20дистилляция%20квантование%20прунинг.md) |

| Время | Тема | Лектор имеет в виду |
| --- | --- | --- |
| [0:00](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=0) | зачем ролик | ML/DL pipeline = часть, которая **от вас**, до Docker/Airflow. |
| [0:35](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=35) | определение | Фокус: эффективные эксперименты, не деплой. |
| [2:02](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=122) | два примера | DL + tabular classic, как в intro про Kaggle. |
| [2:52](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=172) | Gesture repo | Серебро Kaggle, репо на GitHub «как было». |
| [6:24](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=384) | без «супер-W&B» | Базовые инструменты + принцип; W&B опционален. |
| [7:47](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=467) | старт DL | Обзор файлов репозитория. |
| [8:42](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=522) | конфиг | С чего начинать любой пайплайн. |
| [9:33](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=573) | OmegaConf | Выбор автора для YAML-конфигов. |
| [12:16](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=736) | содержимое config | general → paths → train → … |
| [13:43](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=823) | seed | Детерминизм и сравнение гипотез. |
| [17:31](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1051) | train в config | epochs, early stopping, lr, warmup. |
| [31:07](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1867) | CV / folds | splits, порядок фолдов, колонка Fold. |
| [37:23](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2243) | main.py | Точка входа `python main.py`. |
| [38:41](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2321) | папка OOF | [OOF — out-of-fold](../Урок%205.%20Валидация/OOF%20—%20out-of-fold.md) |
| [41:47](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2507) | train_functions | train/val step, AMP, accumulation. |
| [57:50](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=3470) | run() | Связка data + train loop. |
| [1:06:22](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=3982) | draft.ipynb | EDA отдельно от чистого кода. |
| [1:10:02](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4202) | classic MCTC | Второй репозиторий, tabular. |
| [1:10:27](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4227) | флаги local/train | Train локально, inference на Kaggle. |
| [1:19:35](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4775) | data checkpoint | Артефакт препроцессинга для predict. |
| [1:29:48](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=5388) | reduce_mem | Ужать RAM на больших таблицах. |
| [1:34:13](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=5653) | итог | Воспроизводимость окупается временем. |

### Карта таймкодов по параметрам конфига (DL)

Секция `config` в ролике: **🎬 [8:42](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=522)** → **[31:00](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1860)** (далее `main.py`). Ниже — переход к **первому** упоминанию в рус. субтитрах.

| Секция | Параметр / тема | 🎬 | 📚 |
| --- | --- | --- | --- |
| **OmegaConf** | зачем конфиг, YAML → Python | [8:42](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=522) · [9:33](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=573) · [9:57](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=597) | [урок 1](../Урок%201.%20Интро.%20Пайплайн.md) · [пример](./Пример%20конфига%20Gesture%20—%20OmegaConf.md) |
| **general** | раздел `general` | [12:22](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=742) | [урок 6](../Урок%206.%20Research%20и%20Baseline/Урок%206.%20Research%20и%20Baseline.md) |
| | experiment name (имя run) | [12:49](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=769) | [урок 6](../Урок%206.%20Research%20и%20Baseline/Урок%206.%20Research%20и%20Baseline.md) |
| | seed / random seed | [13:29](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=809) · [13:43](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=823) | [урок 8](../Урок%208.%20Процесс%20тренировки/Урок%208.%20Процесс%20тренировки.md) |
| | num_classes | [15:19](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=919) | [урок 2](../Урок%202.%20Задача%20и%20таргет.%20Метрики%20и%20функции%20потерь.md) |
| **paths** | пути к данным и чекпоинтам | [16:04](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=964) · [16:54](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1014) | [урок 4](../Урок%204.%20EDA.%20Препроцессинг/Урок%204.%20EDA.%20Препроцессинг.md) |
| **train** | раздел training | [17:16](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1036) | [урок 8](../Урок%208.%20Процесс%20тренировки/Урок%208.%20Процесс%20тренировки.md) |
| | epochs | [17:16](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1036) | [урок 5 §4](../Урок%205.%20Валидация/Урок%205.%20Валидация.md) |
| | early stopping (epochs) | [17:31](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1051) | [урок 5 §4](../Урок%205.%20Валидация/Урок%205.%20Валидация.md) · [k-fold…](../Урок%205.%20Валидация/k-fold%20—%20срез,%20эпохи%20и%20early%20stopping.md) |
| | learning rate | [17:40](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1060) | [урок 8 §5](../Урок%208.%20Процесс%20тренировки/Урок%208.%20Процесс%20тренировки.md) · [d.4.36 §2.6](../../../d.4%20Deep%20Learning/d.4.36%20Оптимизация%20и%20обучение%20в%20DL/d.4.36%20Оптимизация%20и%20обучение%20в%20DL.md) |
| | warmup scheduler | [17:50](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1070) · [18:05](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1085) | [урок 8 §4](../Урок%208.%20Процесс%20тренировки/Урок%208.%20Процесс%20тренировки.md) · [пример warmup](./Пример%20конфига%20Gesture%20—%20OmegaConf.md) |
| | mixed precision (FP16) | [20:01](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1201) | [урок 8 §6](../Урок%208.%20Процесс%20тренировки/Урок%208.%20Процесс%20тренировки.md) · [d.4.36.2](../../../d.4%20Deep%20Learning/d.4.36%20Оптимизация%20и%20обучение%20в%20DL/d.4.36.2%20Пример%20—%20automatic%20mixed%20precision.md) · 🔥 [24_amp](../../../../../pytorch/pytorch%20дубинин/24_amp/24_amp.ipynb) |
| | gradient accumulation | [20:43](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1243) | [урок 8 §6](../Урок%208.%20Процесс%20тренировки/Урок%208.%20Процесс%20тренировки.md) · 🔥 [24_amp](../../../../../pytorch/pytorch%20дубинин/24_amp/24_amp.ipynb) |
| | gradient clipping | [21:40](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1300) | [урок 8 §6](../Урок%208.%20Процесс%20тренировки/Урок%208.%20Процесс%20тренировки.md) · [d.4.35](../../../d.4%20Deep%20Learning/d.4.35%20Backpropagation/d.4.35%20Backpropagation.md) |
| | debug (subset сэмплов) | [23:27](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1407) | [урок 6](../Урок%206.%20Research%20и%20Baseline/Урок%206.%20Research%20и%20Baseline.md) |
| | device (CUDA / CPU) | [23:42](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1422) | — |
| | save best model | [24:46](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1486) | 🔥 [13](../../../../../pytorch/pytorch%20дубинин/13/13_save_load.ipynb) · [урок 12 §6](../Урок%2012.%20Ансамбли.%20Оптимизация%20инференса/Урок%2012.%20Ансамбли.%20Оптимизация%20инференса.md) |
| | save last checkpoint | [25:22](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1522) | 🔥 [13](../../../../../pytorch/pytorch%20дубинин/13/13_save_load.ipynb) |
| | resume с крайнего чекпоинта | [26:21](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1581) | 🔥 [13](../../../../../pytorch/pytorch%20дубинин/13/13_save_load.ipynb) |
| | графики (matplotlib) | [26:00](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1560) · [57:07](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=3427) | [урок 6](../Урок%206.%20Research%20и%20Baseline/Урок%206.%20Research%20и%20Baseline.md) |
| **dataloader** | раздел DataLoader | [26:13](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1573) | 🔥 [06](../../../../../pytorch/pytorch%20дубинин/06/06_dataset_dataloader_3.ipynb) |
| | batch_size | [26:20](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1580) | [урок 8 §5](../Урок%208.%20Процесс%20тренировки/Урок%208.%20Процесс%20тренировки.md) |
| | num_workers | [27:39](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1659) | [урок 8 §6](../Урок%208.%20Процесс%20тренировки/Урок%208.%20Процесс%20тренировки.md) · 🔥 [06](../../../../../pytorch/pytorch%20дубинин/06/06_dataset_dataloader_3.ipynb) |
| | pin_memory / persistent_workers | [28:37](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1717) | 🔥 [06](../../../../../pytorch/pytorch%20дубинин/06/06_dataset_dataloader_3.ipynb) |
| | shuffle + детерминизм | [29:49](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1789) | §4 гайда · [урок 8](../Урок%208.%20Процесс%20тренировки/Урок%208.%20Процесс%20тренировки.md) |
| | drop_last | [30:03](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1803) | 🔥 [06](../../../../../pytorch/pytorch%20дубинин/06/06_dataset_dataloader_3.ipynb) |
| **split** | all_train (без val) | [30:43](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1843) | [урок 5](../Урок%205.%20Валидация/Урок%205.%20Валидация.md) |
| | кросс-валидация | [30:56](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1856) | [урок 5 **§6** (урок) · d.3.25 **25.6** · [d.3.25.6](../../../d.3%20Classic%20ML/d.3.25%20Кросс-валидация/примеры/d.3.25.6%20Pipeline%20в%20кросс-валидации.md)](../Урок%205.%20Валидация/Урок%205.%20Валидация.md) · [d.3.25](../../../d.3%20Classic%20ML/d.3.25%20Кросс-валидация/d.3.25%20Кросс-валидация.md) |
| | n_splits, порядок фолдов | [31:03](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1863) · [31:07](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1867) | [k-fold…](../Урок%205.%20Валидация/k-fold%20—%20срез,%20эпохи%20и%20early%20stopping.md) |
| | already_split (колонка Fold) | [31:33](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1893) | [урок 5](../Урок%205.%20Валидация/Урок%205.%20Валидация.md) |
| **model** | гиперпараметры модели, freeze BN | [31:50](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1910) · [32:02](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1922) | [урок 7](../Урок%207.%20Моделирование/Урок%207.%20Моделирование.md) · [d.4.37](../../../d.4%20Deep%20Learning/d.4.37%20Регуляризация%20в%20DL/d.4.37%20Регуляризация%20в%20DL.md) |
| **augmentations** | аугментации, Albumentations | [33:05](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1985) · [33:21](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2001) | [урок 10 §6](../Урок%2010.%20Расширение%20и%20чистка%20датасета/Урок%2010.%20Расширение%20и%20чистка%20датасета.md) |
| **optimizer** | Adam vs custom (Ranger) | [33:55](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2035) · [34:22](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2062) | [урок 8 §2–§3](../Урок%208.%20Процесс%20тренировки/Урок%208.%20Процесс%20тренировки.md) · [d.4.36 §2](../../../d.4%20Deep%20Learning/d.4.36%20Оптимизация%20и%20обучение%20в%20DL/d.4.36%20Оптимизация%20и%20обучение%20в%20DL.md) |
| **scheduler** | cosine / warmup в конфиге | [34:35](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2075) · [34:55](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2095) | [урок 8 §4](../Урок%208.%20Процесс%20тренировки/Урок%208.%20Процесс%20тренировки.md) · 🔥 [12](../../../../../pytorch/pytorch%20дубинин/12/12_lr_scheduler.ipynb) · [пример](./Пример%20конфига%20Gesture%20—%20OmegaConf.md) |
| **loss / metric** | ArcFace, метрика | [35:37](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2137) | [урок 2](../Урок%202.%20Задача%20и%20таргет.%20Метрики%20и%20функции%20потерь.md) · 🔥 [08](../../../../../pytorch/pytorch%20дубинин/08/08_активации_потери_оптимизатор.ipynb) |
| **logging** | W&B (user, project) | [7:17](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=437) · [31:00](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1860) | [урок 6](../Урок%206.%20Research%20и%20Baseline/Урок%206.%20Research%20и%20Baseline.md) |

### Карта таймкодов (classic / MCTC)

| Тема | 🎬 |
| --- | --- |
| Старт classic-репо, один `main.py` | [1:10:02](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4202) |
| Конфиг бустингов + флаги моделей | [1:09:08](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4148) |
| Флаги **local / train / inference** | [1:10:27](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4227) |
| DNN «в одном классе» (гипотеза) | [1:14:00](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4440) |
| Класс **Dataset / data pipeline** | [1:18:09](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4689) |
| `get_dataset`, подача в **Solver** | [1:19:18](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4758) · [1:19:33](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4773) |
| **data checkpoint** | [1:19:35](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4775) |
| Этапы Dataset (обзор порядка) | [1:21:03](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4863) |
| CV-фичи без лика (4 фолда → val) | [1:25:42](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=5142) |
| Псевдолейблинг / TTA / ауг в Dataset | [1:15:06](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4506) |
| После каждого этапа — **shape** | [1:27:22](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=5242) |
| **postprocess**, cat mapping | [1:27:47](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=5267) |
| **reduce_mem_usage** | [1:29:48](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=5388) |
| **Solver**, train one model, pickle | [1:28:00](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=5280) · [1:32:10](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=5530) |
| Многостадийный ансамбль, веса | [1:33:00](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=5580) |

### Карта таймкодов (`main.py` и обучение DL)

| Шаг                                   | 🎬                                                                                                                        |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Структура `main.py`, `python main.py` | [37:23](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2243)                                                               |
| Telegram-бот                          | [36:42](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2202)                                                               |
| Папка **checkpoints**                 | [38:32](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2312)                                                               |
| Подпапка [**OOF**](../Урок%205.%20Валидация/OOF%20—%20out-of-fold.md) | [38:41](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2321)                                                               |
| `n_splits` из конфига                 | [39:23](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2363)                                                               |
| Цикл по фолдам                        | [40:38](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2438) · [40:42](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2442) |
| Early stopping в epoch loop           | [45:10](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2710) · [46:53](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2813) |
| Вход в **train_functions**            | [41:47](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2507)                                                               |
| `train` / `eval`, AMP в step          | [42:34](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2554)                                                               |
| Сохранение полного checkpoint         | [52:48](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=3168)                                                               |
| `run()` связывает data + loop         | [57:50](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=3470)                                                               |

---

## Простыми словами (весь гайд)

| Часть ролика | Смысл | 🎬 с |
| --- | --- | --- |
| 0–8 мин | Что такое **pipeline**; два репо; не ждать «идеального W&B» — нужен **каркас**. | [0:00](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=0) |
| 8–37 мин | **Конфиг на всё** (пути, train, DataLoader, split, model, aug, optim, loss, логи). | [8:42](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=522) |
| 37–60 мин | **main → run → loops**; Dataset; чекпоинты (лучший + resume); [**OOF**](../Урок%205.%20Валидация/OOF%20—%20out-of-fold.md); objects. | [37:23](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2243) |
| 60–69 мин | **draft** vs аккуратный код (~1500 строк на всё); опционально FE-скрипты. | [1:05:12](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=3912) |
| 69–94 мин | **Classic**: один `main`, Dataset-этапы, Solver, pickle на Kaggle, data checkpoint. | [1:10:02](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4202) |

**Лектор имеет в виду:** пайплайн — это **инвестиция на 2–3 дня**, потом каждая гипотеза = смена конфига + `python main.py`, а не копипаста ячеек. Тот же скелет он использовал **и на работе** (код не показывает).

---

## 0. Что такое pipeline здесь · 🎬 [0:09](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=9) · [0:35](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=35)

Слово **pipeline** плавает по смыслу:

| Узкое | Широкое | 🎬 |
| --- | --- | --- |
| Один файл: fit / predict | Весь путь до выгрузки в Docker + Airflow | [0:22](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=22) · [0:51](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=51) |

В ролике — **узкое, но цельное**: код, которым **ты владеешь**, чтобы быстро крутить эксперименты (Kaggle, пет-проект, часто и рабочая задача).

Почему не инфраструктура: формат продакшена (Airflow / Docker / внутренний сервис) задаёт **компания**; инженер всё равно пишет **свою** модельную часть.

**Лектор имеет в виду:** это старт «ML system design» снизу — сначала научиться собирать **свой** ML/DL pipeline, потом уже стыковать с чужим деплоем.

---

## 1. Два репозитория и философия · 🎬 [2:02](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=122) · [6:24](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=384)

| Репозиторий | Задача | Зачем смотреть | 🎬 |
| --- | --- | --- | --- |
| **DL — жесты (Kaggle)** | Видео keypoints, 250 классов, silver | Модульная структура: config, data, train, objects | [2:52](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=172) |
| **Classic — MCTC Gold** | Табличка, бустинги + DNN | Класс `Dataset` с этапами + `Solver`; train local / infer Kaggle | [3:24](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=204) · [1:10:02](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4202) |

Общее между задачами (картинки / таблица / текст): **одни и те же паттерны** — конфиг, фолды, логи, чекпоинты. Автор эволюционировал один каркас с первого Kaggle (~4 года назад).

«Крутой пайплайн» ≠ обязательно стена графиков **Weights & Biases**. Цель автора в соревновании: **первый самостоятельный** pipeline на базовых либах (PyTorch, pandas, sklearn), без лишних абстракций. Сложные трекеры — **по желанию**; ручной трекинг из Practical ML ([урок 1](../Урок%201.%20Интро.%20Пайплайн.md), [урок 6](../Урок%206.%20Research%20и%20Baseline/Урок%206.%20Research%20и%20Baseline.md) можно дополнить автологами.

**Лектор имеет в виду:** показывает **принцип**, не «единственно верный репо». Для кого-то его код уже сложный; для кого-то — база.

| Правило | Пояснение | 🎬 |
| --- | --- | --- |
| Не клонировать слепо | Потрать время на **свой** каркас под руку | [4:41](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=281) |
| Копировать куски — норм | Optimizer с GitHub, loss из статьи — в `objects/` | [4:41](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=281) |
| Репо «как есть» | Даже с косяками — честный референс | [2:36](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=156) |

---

## 2. DL: карта файлов · 🎬 [7:47](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=467)

Обзор репозитория Gesture (порядок разбора в ролике):

| Файл / модуль | Роль | 🎬 |
| --- | --- | --- |
| **config** (YAML + OmegaConf) | Все гиперпараметры и пути | [8:42](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=522) |
| **data** (Dataset, DataLoader) | Чтение keypoints, `__getitem__`, аугментации | [8:04](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=484) · [50:54](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=3054) |
| **main.py** | Точка входа, Telegram, папки, цикл по фолдам | [37:23](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2243) |
| **train_functions** | `train_epoch`, `val_epoch`, главный цикл эпох | [41:47](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2507) · [49:04](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2944) |
| **utils** | `set_seed`, get optimizer/scheduler из конфига | [8:14](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=494) · [56:09](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=3369) |
| **objects** | model, loss, custom optimizer/scheduler | [58:17](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=3497) |
| Конвертация в TFLite | Специфика сабмита (PyTorch → TF) · 📚 [урок 12 §7](../Урок%2012.%20Ансамбли.%20Оптимизация%20инференса/Урок%2012.%20Ансамбли.%20Оптимизация%20инференса.md) | [8:21](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=501) · [8:27](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=507) |

Дальше в ролике: сначала **весь DL-блок**, затем **classic** · 🎬 [1:10:02](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4202).

---

## 3. Конфиг (OmegaConf) · 🎬 [8:42](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=522) · [9:33](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=573) · [9:57](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=597)

**Зачем конфиг:** много экспериментов на одном проекте; меняешь YAML — не ищешь «magic numbers» по коду · 🎬 [8:52](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=532).

**OmegaConf:** YAML на диске → загрузка в Python → доступ `cfg.train.lr` и т.д. Альтернативы (Hydra, plain dict) — **вкус**; смысл один.

**Лектор имеет в виду:** конфиг **толстый лучше тонкого** — лучше заранее завести флаг warmup / debug, чем потом лезть в train loop · 🎬 [9:16](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=556) (пример: epochs лезть в loop — плохо).

> Полная таблица параметров с таймкодами — в блоке **«Карта таймкодов по параметрам конфига»** выше.

**Живой пример с ролика (Gesture / ASL):** [`config_gesture_example.py`](./config_gesture_example.py) · разбор полей и warmup на числах — [Пример конфига Gesture — OmegaConf](./Пример%20конфига%20Gesture%20—%20OmegaConf.md).

### 3.1. `general` · 🎬 [12:22](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=742)

| Поле | Назначение | 🎬 |
| --- | --- | --- |
| **experiment name** | Имя run: папки логов, чекпоинтов (`baseline`, `pseudo_labels`, …) | [12:49](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=769) |
| **seed** | Фиксированный random seed (у автора в hex) | [13:29](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=809) |
| **num_classes** | Размер головы (250 жестов → 250 логитов) | [15:19](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=919) |

Имя эксперимента связывает **ручной трекинг** и **автологи** (папки на диске, опционально W&B) · 🎬 [12:56](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=776).

### 3.2. `paths` · 🎬 [16:04](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=964)

| Что кладут в paths | 🎬 |
| --- | --- |
| CSV с аннотациями, папка сырых данных, labels, JSON энкодинга | [16:04](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=964) |
| **path to checkpoints** | [16:54](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1014) |

Сценарий: тот же код на ноутбуке, домашнем ПК и Kaggle — меняешь **один** YAML.

**Лектор имеет в виду:** в `.py` **нет** захардкоженных `/content/...`.

### 3.3. `train` · 🎬 [17:16](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1036)

| Параметр | Смысл | 🎬 | 📚 |
| --- | --- | --- | --- |
| **epochs** | Верхняя граница эпох | [17:16](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1036) | [урок 5 §4](../Урок%205.%20Валидация/Урок%205.%20Валидация.md) · [урок 8 §5](../Урок%208.%20Процесс%20тренировки/Урок%208.%20Процесс%20тренировки.md) |
| **early stopping epochs** | Сколько эпох val не улучшается → стоп | [17:31](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1051) | [урок 5 §4](../Урок%205.%20Валидация/Урок%205.%20Валидация.md) · [k-fold…](../Урок%205.%20Валидация/k-fold%20—%20срез,%20эпохи%20и%20early%20stopping.md) · 🔥 [14](../../../../../pytorch/pytorch%20дубинин/14/14_early_stopping.ipynb) |
| **learning rate** | Базовый lr; при warmup lr в конфиге **делят** на множитель разогрева | [17:40](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1060) | [урок 8 §5](../Урок%208.%20Процесс%20тренировки/Урок%208.%20Процесс%20тренировки.md) · [d.4.36 §2.6](../../../d.4%20Deep%20Learning/d.4.36%20Оптимизация%20и%20обучение%20в%20DL/d.4.36%20Оптимизация%20и%20обучение%20в%20DL.md) |
| **warmup** | Флаги: включить, число эпох разогрева, во сколько раз поднять lr до плато | [17:50](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1070) · [18:05](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1085) | [урок 8 §4](../Урок%208.%20Процесс%20тренировки/Урок%208.%20Процесс%20тренировки.md) · [пример warmup](./Пример%20конфига%20Gesture%20—%20OmegaConf.md) |
| **mixed precision** | FP16 — почти всегда `true` | [20:01](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1201) | [урок 8 §6](../Урок%208.%20Процесс%20тренировки/Урок%208.%20Процесс%20тренировки.md) · [d.4.36.2](../../../d.4%20Deep%20Learning/d.4.36%20Оптимизация%20и%20обучение%20в%20DL/d.4.36.2%20Пример%20—%20automatic%20mixed%20precision.md) · 🔥 [24_amp](../../../../../pytorch/pytorch%20дубинин/24_amp/24_amp.ipynb) |
| **gradient accumulation** | Несколько forward/backward → один `step`; когда batch не влезает | [20:43](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1243) | [урок 8 §6](../Урок%208.%20Процесс%20тренировки/Урок%208.%20Процесс%20тренировки.md) · 🔥 [24_amp](../../../../../pytorch/pytorch%20дубинин/24_amp/24_amp.ipynb) |
| **gradient clipping** | Защита от взрыва градиентов; не дефолт `true`, но флаг в конфиге полезен | [21:40](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1300) | [урок 8 §6](../Урок%208.%20Процесс%20тренировки/Урок%208.%20Процесс%20тренировки.md) · [d.4.35](../../../d.4%20Deep%20Learning/d.4.35%20Backpropagation/d.4.35%20Backpropagation.md) |
| **debug** | Урезать число train/val сэмплов для быстрой проверки после фикса бага | [23:27](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1407) | [урок 6](../Урок%206.%20Research%20и%20Baseline/Урок%206.%20Research%20и%20Baseline.md) |
| **device** | `cuda` / `cpu` | [23:42](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1422) | — |
| **save best** | Чекпоинт по лучшей val-метрике | [24:46](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1486) | 🔥 [13](../../../../../pytorch/pytorch%20дубинин/13/13_save_load.ipynb) · [урок 12 §6](../Урок%2012.%20Ансамбли.%20Оптимизация%20инференса/Урок%2012.%20Ансамбли.%20Оптимизация%20инференса.md) |
| **save last** | Крайняя эпоха для **resume** (если обучение оборвалось) | [25:22](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1522) | 🔥 [13](../../../../../pytorch/pytorch%20дубинин/13/13_save_load.ipynb) |
| **resume** | Подхватить last checkpoint с тем же experiment name | [26:21](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1581) | 🔥 [13](../../../../../pytorch/pytorch%20дубинин/13/13_save_load.ipynb) |

### 3.4. DataLoader · 🎬 [26:13](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1573)

| Параметр | Смысл | 🎬 | 📚 |
| --- | --- | --- | --- |
| **batch_size** | Больше — быстрее, но VRAM и иногда хуже обобщение; lr часто масштабируют с batch | [26:20](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1580) · [26:45](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1605) | [урок 8 §5](../Урок%208.%20Процесс%20тренировки/Урок%208.%20Процесс%20тренировки.md) |
| **num_workers** | Потоки CPU для подгрузки; ≤ числа потоков CPU; автор ставит 8 из 16, чтобы ПК не лагал | [27:39](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1659) | [урок 8 §6](../Урок%208.%20Процесс%20тренировки/Урок%208.%20Процесс%20тренировки.md) · 🔥 [06](../../../../../pytorch/pytorch%20дубинин/06/06_dataset_dataloader_3.ipynb) |
| **pin_memory / persistent_workers** | Микро-оптимизации подгрузки; автор: `pin_memory=false`, `persistent_workers=true` | [28:37](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1717) | 🔥 [06](../../../../../pytorch/pytorch%20дубинин/06/06_dataset_dataloader_3.ipynb) |
| **shuffle** | `true`, но порядок **детерминирован** при правильном seed | [29:49](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1789) | §4 гайда |
| **drop_last** | Отбросить хвост batch, если ломает shapes | [30:03](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1803) | 🔥 [06](../../../../../pytorch/pytorch%20дубинин/06/06_dataset_dataloader_3.ipynb) |

### 3.5. `split` · 🎬 [30:56](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1856)

| Параметр | Смысл | 🎬 |
| --- | --- | --- |
| **n_splits** | Число фолдов (5) | [31:03](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1863) |
| **folds_order** | В каком порядке гонять фолды (нестабильные первыми — быстрее отсечь плохую идею) | [31:07](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1867) |
| **all_train** | Без val — только train loop (крайность) | [30:43](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1843) |
| **already_split** | В CSV уже есть колонка `Fold` — не пересчитывать split | [31:33](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1893) |

Связь: [урок 5](../Урок%205.%20Валидация/Урок%205.%20Валидация.md) · [d.3.25](../../../d.3%20Classic%20ML/d.3.25%20Кросс-валидация/d.3.25%20Кросс-валидация.md).

### 3.6. `model`, `augmentations`, `optimizer`, `scheduler`, `loss`, `metric` · 🎬 [31:50](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1910)

| Блок | Смысл | 🎬 | 📚 |
| --- | --- | --- | --- |
| **model** | input shapes, freeze BatchNorm, глубина/головы трансформера | [31:50](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1910) · [32:02](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1922) | [урок 7](../Урок%207.%20Моделирование/Урок%207.%20Моделирование.md) · [d.5.40](../../../d.5%20advanced%20Deep%20Learning/d.5.40%20Последовательности%20RNN%20LSTM%20GRU%20Transformer/d.5.40%20Последовательности%20RNN%20LSTM%20GRU%20Transformer.md) |
| **augmentations** | Albumentations или кастом (keypoints); вероятности в конфиге | [33:05](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1985) · [33:21](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2001) | [урок 10 §6](../Урок%2010.%20Расширение%20и%20чистка%20датасета/Урок%2010.%20Расширение%20и%20чистка%20датасета.md) |
| **optimizer** | `adam` из `torch.optim` или `custom_`* в `objects/` | [33:55](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2035) · [34:22](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2062) | [урок 8 §2–§3](../Урок%208.%20Процесс%20тренировки/Урок%208.%20Процесс%20тренировки.md) · [d.4.36 §2](../../../d.4%20Deep%20Learning/d.4.36%20Оптимизация%20и%20обучение%20в%20DL/d.4.36%20Оптимизация%20и%20обучение%20в%20DL.md) |
| **scheduler** | cosine + warmup; min lr, T_max | [34:35](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2075) · [34:55](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2095) | [урок 8 §4](../Урок%208.%20Процесс%20тренировки/Урок%208.%20Процесс%20тренировки.md) · 🔥 [12](../../../../../pytorch/pytorch%20дубинин/12/12_lr_scheduler.ipynb) · [пример](./Пример%20конфига%20Gesture%20—%20OmegaConf.md) |
| **loss / metric** | ArcFace в соревновании; заменяемо на CE + sklearn | [35:37](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2137) | [урок 2](../Урок%202.%20Задача%20и%20таргет.%20Метрики%20и%20функции%20потерь.md) · [d.3.24 метрики](../../../d.3%20Classic%20ML/d.3.24%20Метрики%20классификации%20и%20регрессии/d.3.24%20Метрики%20классификации%20и%20регрессии.md) |

### 3.7. Логирование · 🎬 [26:00](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1560) · [7:17](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=437)

| Что | 🎬 |
| --- | --- |
| Текстовый лог в файл | [57:12](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=3432) |
| **matplotlib**-графики каждые N эпох | [57:07](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=3427) |
| **W&B** (user, project) | [7:17](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=437) · [31:00](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1860) |

---

## 4. Детерминизм · 🎬 [13:43](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=823) · [29:43](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1783)

Без фиксированного seed один и тот же конфиг даёт **разные** val-скоры → гипотезы не сравнить.

| Шаг | Действие | 🎬 |
| --- | --- | --- |
| 1 | `seed` в конфиге | [13:29](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=809) |
| 2 | Функция `set_seed` (Python, NumPy, PyTorch, CUDA) **перед** обучением | [56:09](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=3369) · [1:16:31](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4591) |
| 3 | Учитывать shuffle в DataLoader: при seed порядок **повторяем** | [29:49](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1789) |

**Лектор имеет в виду:** особенно критично в соревнованиях и при тонком тюнинге; на проде иногда детерминизм ослабляют, но pipeline должен **уметь** фиксировать seed.

---

## 5. `main.py`: оркестрация · 🎬 [37:23](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2243)

Целевой UX: `python main.py` — и поехало.

Типичный порядок в `if __name__ == "__main__"`:

1. **Опционально Telegram** — бот шлёт статус обучения (секреты в gitignore) · 🎬 [36:42](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2202).
2. **Создать** `checkpoints/` · 🎬 [38:32](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2312); подпапку **OOF** · 🎬 [38:41](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2321) · [конспект](../Урок%205.%20Валидация/OOF%20—%20out-of-fold.md).
3. Читать из конфига `n_splits`, пути, завести списки скоров по фолдам, `start_time` · 🎬 [39:19](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2359) · [39:23](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2363).
4. Цикл по фолдам → вызов `run(fold, cfg, …)` · 🎬 [40:38](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2438) · [57:50](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=3470).

Внутри цикла по фолдам:

- Собрать train/val индексы (или взять готовую колонку Fold).
- `run`: dataset → DataLoader → model/optim/scheduler → epoch loop.
- Сохранить **лучшие веса**, [OOF](../Урок%205.%20Валидация/OOF%20—%20out-of-fold.md)-предикты на val-части фолда.
- В конце: среднее ± std по фолдам, время.

**[OOF](../Урок%205.%20Валидация/OOF%20—%20out-of-fold.md) зачем:** стекинг / подбор весов ансамбля **без** лика ([урок 12](../Урок%2012.%20Ансамбли.%20Оптимизация%20инференса/Урок%2012.%20Ансамбли.%20Оптимизация%20инференса.md) §14).

**Лектор имеет в виду:** main — **дирижёр**; тяжёлая математика в `train_functions` и `data`.

---

## 6. Train / val loop · 🎬 [41:47](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2507) · [40:25](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2425)

| Кусок | Содержание | 🎬 | 📚 |
| --- | --- | --- | --- |
| **train step** | `optimizer.zero_grad` → forward → loss → backward; AMP scaler; accumulation; clip; `model.train()` | [42:34](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2554) · [43:30](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2610) | [урок 8 §6](../Урок%208.%20Процесс%20тренировки/Урок%208.%20Процесс%20тренировки.md) · 🔥 [11](../../../../../pytorch/pytorch%20дубинин/11/11_цикл_обучения.ipynb) · [24_amp](../../../../../pytorch/pytorch%20дубинин/24_amp/24_amp.ipynb) |
| **val step** | `model.eval()`, `torch.no_grad()`, loss/метрика; иногда sigmoid/softmax сразу в val | [48:08](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2888) | [урок 5 §3](../Урок%205.%20Валидация/Урок%205.%20Валидация.md) · 🔥 [11](../../../../../pytorch/pytorch%20дубинин/11/11_цикл_обучения.ipynb) |
| **epoch loop** | train epoch → val epoch → early stopping counter → save best / last | [41:04](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2464) · [46:53](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2813) | [урок 5 §4](../Урок%205.%20Валидация/Урок%205.%20Валидация.md) · 🔥 [14](../../../../../pytorch/pytorch%20дубинин/14/14_early_stopping.ipynb) |
| **checkpoint (resume)** | `state_dict`, epoch, optimizer, scheduler, scaler, best metric — чтобы **дотренировать**, не для лёгкого прода | [52:48](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=3168) | [урок 12 §6](../Урок%2012.%20Ансамбли.%20Оптимизация%20инференса/Урок%2012.%20Ансамбли.%20Оптимизация%20инференса.md) · 🔥 [13](../../../../../pytorch/pytorch%20дубинин/13/13_save_load.ipynb) |

Утилиты: `print_report` (в консоль + txt) · 🎬 [57:12](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=3432); `draw_plots` (matplotlib) · 🎬 [57:07](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=3427) · 📚 [урок 6](../Урок%206.%20Research%20и%20Baseline/Урок%206.%20Research%20и%20Baseline.md).

**Связь:** 🔥 [0_как_учить_pytorch](../../../../../pytorch/pytorch%20дубинин/0_как_учить_pytorch.md) (цикл **11**, scheduler **12**, early stop **14**, AMP **24**) · [урок 8](../Урок%208.%20Процесс%20тренировки/Урок%208.%20Процесс%20тренировки.md).

---

## 7. Data и objects · 🎬 [50:54](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=3054) · [58:28](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=3508)

**Dataset:** наследник `torch.utils.data.Dataset`; `__getitem__` — специфика задачи (keypoints, кэши и т.д.).

**objects/:** всё, что удобно **подменять** без правки loop · 🎬 [58:17](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=3497):

- архитектура модели · 🎬 [58:28](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=3508);
- кастомные loss / optimizer / scheduler (часто скопированы из репозиториев статей) · 🎬 [58:40](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=3520) · [1:04:20](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=3860);
- `get_optimizer(cfg)` в utils: ветка `adam` vs `custom_*` · 🎬 [1:00:08](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=3608).

**Dataset /** `__getitem__`**:** · 🎬 [50:54](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=3054) · [51:30](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=3090).

**Лектор имеет в виду:** не обязательно выносить каждый слой в отдельный пакет; важно, чтобы **смена гипотезы** не ломала структуру.

---

## 8. Draft vs production-код · 🎬 [1:06:22](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=3982)

| draft.ipynb | main.py (+ модули) | 🎬 |
| --- | --- | --- |
| EDA, графики, стекинг в ноутбуке | Воспроизводимый запуск | [1:06:22](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=3982) |
| Куски кода «чтобы не потерять» | ~1500 строк **всего** (train + infer + логи) | [1:08:32](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4112) |
| Бардак — норма | Комментарии да, хаос нет | [1:07:10](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4030) |

Советы:

- Гипотезы гонять в **draft**; проверенное — переносить в модули · 🎬 [1:06:22](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=3982) · [1:07:10](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4030).
- Периодически **Restart & Clear Output** в Jupyter — иначе утечка RAM · 🎬 [1:07:14](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4034).
- Colab/Kaggle: можно начинать с ноутбука, но цель — **один main** локально · 🎬 [1:06:48](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4008) · [1:06:52](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4012).
- ~**1500 строк** на весь аккуратный main (DL classic) · 🎬 [1:08:32](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4112) · [1:08:43](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4123).

Отдельный скрипт **FE** (feature generation) — ок, если тяжёлый препроцессинг не в каждом train-run · 🎬 [1:06:14](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=3974) · [1:14:42](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4482).

---

## 9. Classic ML (MCTC Gold) · 🎬 [1:10:02](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4202)

Второй репозиторий — **табличный** pipeline в **одном большом** `main.py` (~1500 строк): импорты, config dict, `Dataset`, `Solver`, `train` / `predict`.

Отличия от DL-репо:

| DL Gesture | Classic MCTC | 🎬 |
| --- | --- | --- |
| Много файлов | Один main (для автора так быстрее на бустинге) | [7:47](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=467) · [1:10:02](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4202) |
| DNN — основа | LGB + Cat + XGB + **DNN как одна из гипотез** | [2:52](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=172) |
| DNN в отдельном трекере | Маленькая DNN иногда **в одном классе** `fit`+`predict` | [1:14:00](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4440) |

**DNN в одном классе** — не образец на все случаи; одна из гипотез, которую мало трогали. Основной выигрыш — бустинги через **Solver**.

### 9.1. Флаги запуска · 🎬 [1:10:27](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4227)

Три главных флага (имена в коде вроде **local**, **is_train**, inference-режим):

| Режим | Типичное use | 🎬 |
| --- | --- | --- |
| **Train локально** | Полный CV, тяжёлый FE, много моделей | [1:10:27](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4227) |
| **Inference на Kaggle** | Подтянуть pickle/чекпоинты, прогнать test | [1:10:27](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4227) · [1:32:40](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=5560) |
| **Debug / subset** | Быстрая проверка | [23:27](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1407) |

**Лектор имеет в виду:** соревнования часто **не** гоняют 5×4 модели на часах Kaggle GPU — учат дома, сабмитят скрипт predict.

### 9.2. Конфиг classic

Словарь/структура в начале main · 🎬 [1:09:00](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4140):

| Пункт конфига | 🎬 |
| --- | --- |
| пути к данным | [1:09:08](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4148) |
| параметры бустингов (iterations, threads) | [1:09:20](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4160) |
| флаги **какие модели train** (`lgb`, `cat`, …) | [1:09:40](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4180) |
| имена чекпоинтов для inference | [1:10:15](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4215) |

Меняешь конфиг — не лезешь в тело `train_one_model` · 🎬 [1:32:02](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=5522).

### 9.3. `train` / `predict` · 🎬 [1:18:20](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4700)

Общая схема:

1. Загрузить config, `set_seed` · 🎬 [1:16:31](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4591).
2. Построить **Dataset** (разный код для train vs predict) · 🎬 [1:19:18](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4758).
3. **Solver** — обучение или инференс · 🎬 [1:18:56](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4736).

`predict` повторяет загрузку данных, но без `fit`.

---

## 10. Dataset-пайплайн (classic) · 🎬 [1:18:09](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4689)

Класс **Dataset** — сердце tabular pipeline: не sklearn `Pipeline` в одну строку, а **явные этапы** с логом shape после каждого.

| Этап | Что делает | Риск без порядка | 🎬 | 📚 |
| --- | --- | --- | --- | --- |
| **preprocess** | Базовая чистка, типы | Мусор в модели | [1:21:05](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4865) · [1:23:39](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=5019) | [урок 4](../Урок%204.%20EDA.%20Препроцессинг/Урок%204.%20EDA.%20Препроцессинг.md) · [Pipeline prep](../Урок%204.%20EDA.%20Препроцессинг/Pipeline%20—%20prep%20и%20model%20(fit).md) |
| **feature engineering** | Новые колонки | | [1:21:06](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4866) · [1:22:02](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4922) | [урок 9](../Урок%209.%20Feature%20engineering/Урок%209.%20Feature%20engineering.md) |
| **CV features** | Агрегаты **внутри фолда** | **Лик**, если считать по всему train+val | [1:21:09](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4869) · [1:25:42](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=5142) | [Лики и fit](../Урок%205.%20Валидация/Лики%20и%20fit.md) · [урок 9](../Урок%209.%20Feature%20engineering/Урок%209.%20Feature%20engineering.md) |
| **drop** | Константы, low importance, колонки только для train | На test колонок нет — дроп только при train | [1:21:14](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4874) · [1:22:08](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4928) · [1:22:43](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4963) | [урок 11](../Урок%2011.%20Важность%20и%20отбор%20фичей.%20Интерпретация/Урок%2011.%20Важность%20и%20отбор%20фичей.%20Интерпретация.md) |
| **postprocess** | Cat mapping, float cast | | [1:21:17](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4877) · [1:27:47](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=5267) | [урок 4](../Урок%204.%20EDA.%20Препроцессинг/Урок%204.%20EDA.%20Препроцессинг.md) |
| **reduce_mem_usage** | Сжать dtypes | Память на больших CSV | [1:21:18](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4878) · [1:29:46](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=5386) | [урок 4](../Урок%204.%20EDA.%20Препроцессинг/Урок%204.%20EDA.%20Препроцессинг.md) |

После каждого этапа автор печатает **shape** — sanity check · 🎬 [1:27:22](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=5242).

**CV-фичи:** средние/группировки считают на **4 train-фолдах** и применяют к val 5-го, не на всём датасете.

Дополнительно в задаче были: псевдолейблинг · 🎬 [1:15:06](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4506) · 📚 [урок 10](../Урок%2010.%20Расширение%20и%20чистка%20датасета/Урок%2010.%20Расширение%20и%20чистка%20датасета.md), фильтры «сложных» сэмплов, дроп дубликатов после аугментации данных — всё внутри Dataset, не размазано по ноутбукам.

---

## 11. Solver и артефакты · 🎬 [1:28:00](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=5280)

**Solver:** цикл по `model_name` × фолды; для каждой модели — fit/predict; вложенная CV автор делал, в финале упростил.

| Артефакт | Зачем | 🎬 |
| --- | --- | --- |
| Модели по фолдам | [OOF](../Урок%205.%20Валидация/OOF%20—%20out-of-fold.md) + ensemble | [1:31:26](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=5486) · [1:32:13](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=5533) |
| **Один pickle на Kaggle** | Все веса в одном файле для submit | [1:32:40](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=5560) |
| **data checkpoint** | Словари cat mapping, списки dropped cols — **тот же** transform на test | [1:19:35](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4775) |
| Веса ансамбля | Вручную или scipy optimize по [OOF](../Урок%205.%20Валидация/OOF%20—%20out-of-fold.md) | [1:33:20](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=5600) |

**predict:** многостадийный стек (pred модели A → фичи модели B) + фиксированные веса blend; нулевой вес = модель выключена.

**Лектор имеет в виду:** classic pipeline «универсален» за счёт конфига и Solver, а не за счёт одной модели.

---

## 12. Связь с уроками Practical ML

Полная таблица по темам — в начале гайда: **[Ссылки на конспекты](#ссылки-на-конспекты-по-темам-гайда)**.

| Блок гайда | Урок / модуль |
| --- | --- |
| П. 1, трекинг + код | [урок 1](../Урок%201.%20Интро.%20Пайплайн.md) · [урок 6](../Урок%206.%20Research%20и%20Baseline/Урок%206.%20Research%20и%20Baseline.md) |
| Пути, EDA в draft | [урок 4](../Урок%204.%20EDA.%20Препроцессинг/Урок%204.%20EDA.%20Препроцессинг.md) |
| CV, фолды, лики в FE | [урок 5](../Урок%205.%20Валидация/Урок%205.%20Валидация.md) · [Лики и fit](../Урок%205.%20Валидация/Лики%20и%20fit.md) · [Pipeline — prep и model](../Урок%204.%20EDA.%20Препроцессинг/Pipeline%20—%20prep%20и%20model%20(fit).md) · [d.3.25](../../../d.3%20Classic%20ML/d.3.25%20Кросс-валидация/d.3.25%20Кросс-валидация.md) |
| Train, AMP, scheduler | [урок 8](../Урок%208.%20Процесс%20тренировки/Урок%208.%20Процесс%20тренировки.md) · [d.4.36](../../../d.4%20Deep%20Learning/d.4.36%20Оптимизация%20и%20обучение%20в%20DL/d.4.36%20Оптимизация%20и%20обучение%20в%20DL.md) · [d.4.36.2 AMP](../../../d.4%20Deep%20Learning/d.4.36%20Оптимизация%20и%20обучение%20в%20DL/d.4.36.2%20Пример%20—%20automatic%20mixed%20precision.md) · 🔥 [24_amp](../../../../../pytorch/pytorch%20дубинин/24_amp/24_amp.ipynb) |
| FE в Dataset | [урок 9](../Урок%209.%20Feature%20engineering/Урок%209.%20Feature%20engineering.md) |
| Псевдолейблинг, augment | [урок 10](../Урок%2010.%20Расширение%20и%20чистка%20датасета/Урок%2010.%20Расширение%20и%20чистка%20датасета.md) |
| [OOF](../Урок%205.%20Валидация/OOF%20—%20out-of-fold.md), ensemble, inference | [урок 12](../Урок%2012.%20Ансамбли.%20Оптимизация%20инференса/Урок%2012.%20Ансамбли.%20Оптимизация%20инференса.md) |
| sklearn Pipeline | [d.3.25 **25.6** · [d.3.25.6](../../../d.3%20Classic%20ML/d.3.25%20%D0%9A%D1%80%D0%BE%D1%81%D1%81-%D0%B2%D0%B0%D0%BB%D0%B8%D0%B4%D0%B0%D1%86%D0%B8%D1%8F/%D0%BF%D1%80%D0%B8%D0%BC%D0%B5%D1%80%D1%8B/d.3.25.6%20Pipeline%20%D0%B2%20%D0%BA%D1%80%D0%BE%D1%81%D1%81-%D0%B2%D0%B0%D0%BB%D0%B8%D0%B4%D0%B0%D1%86%D0%B8%D0%B8.md)](../../../d.3%20Classic%20ML/d.3.25%20Кросс-валидация/d.3.25%20Кросс-валидация.md) |
| Пример конфига Gesture | [config_gesture_example.py](./config_gesture_example.py) · [разбор](./Пример%20конфига%20Gesture%20—%20OmegaConf.md) |
| Репозиторий с ролика | локально: `Kaggle-Sign-Recognition` (config, utils warmup, train_functions) |

Когда смотреть гайд:

| Этап курса | Зачем |
| --- | --- |
| После урока 1 | Понять **целевую** структуру репо |
| После уроков 5–6 | CV, [OOF](../Урок%205.%20Валидация/OOF%20—%20out-of-fold.md), трекинг в коде |
| После урока 12 | Собрать финальный проект в один репозиторий |

---

## 13. Что унести · 🎬 [1:34:13](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=5653)

**Чеклист «хорошего» pipeline:**

1. **Один вход** — `main.py` (или аналог) + конфиг · 🎬 [37:23](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2243).
2. **Нет путей и гиперпараметров в теле loop** — только YAML/dict · 🎬 [8:52](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=532) · [16:04](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=964).
3. **Seed + set_seed** перед train · 🎬 [13:43](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=823) · [56:09](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=3369).
4. **CV** с [OOF](../Урок%205.%20Валидация/OOF%20—%20out-of-fold.md)-директорией для ансамблей · 🎬 [30:56](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1856) · [38:41](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2321).
5. **Best checkpoint** по val; last — опционально для resume · 🎬 [24:46](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1486) · [25:22](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=1522).
6. **Логи** (консоль + файл; W&B/Telegram — опционально) · 🎬 [57:12](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=3432) · [36:42](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=2202).
7. **data checkpoint** (classic) или зафиксированный препроцесс (DL) · 🎬 [1:19:35](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4775).
8. **draft ≠ prod** — хаос в ноутбуке, порядок в модулях · 🎬 [1:06:22](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=3982).
9. **Флаги train/inference и local/Kaggle** — один код, разные режимы · 🎬 [1:10:27](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=4227).
10. **Свой каркас** — репозитории автора как **эталон**, не как форк без понимания · 🎬 [4:41](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=281) · [1:34:03](https://www.youtube.com/watch?v=pD9_EMUBcpo&t=5643).

**Лектор имеет в виду:** время на воспроизводимость окупается — дальше ты меняешь идеи, а не переписываешь скрипт с нуля.

---

## Навигация

| | |
| --- | --- |
| **Роадмап** | [урок 1](../Урок%201.%20Интро.%20Пайплайн.md) п. **1** · [карта Excalidraw](https://link.excalidraw.com/readonly/Pmow4NhI20WIUm5oPgJm) |
| **Пример конфига DL** | [config_gesture_example.py](./config_gesture_example.py) · [разбор](./Пример%20конфига%20Gesture%20—%20OmegaConf.md) |
| **Плейлист** | [2](../Урок%202.%20Задача%20и%20таргет.%20Метрики%20и%20функции%20потерь.md) → … → [12](../Урок%2012.%20Ансамбли.%20Оптимизация%20инференса/Урок%2012.%20Ансамбли.%20Оптимизация%20инференса.md) |
| **Практика PyTorch** | 🔥 [fashion_mnist](../../../../../pytorch/pytorch%20дубинин/project/fashion_mnist.ipynb) · [0_как_учить_pytorch](../../../../../pytorch/pytorch%20дубинин/0_как_учить_pytorch.md) |