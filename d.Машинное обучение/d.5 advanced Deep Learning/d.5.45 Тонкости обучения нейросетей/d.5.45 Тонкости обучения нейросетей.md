# d.5.45 · Тонкости обучения нейросетей

**🔵 ML Handbook (ментор):** [training-tricks.html · гл. 45](https://mlhandbook-production.up.railway.app/parts/deep-learning/training-tricks.html) · [README.md](./README.md) · [карта d.5](../d.5%20advanced%20Deep%20Learning.md)

**Метки:** 🔵 ментор (`*(handbook 45.x)*`) · 🟠 Дубинин — BN [16](https://www.youtube.com/watch?v=CSRu8byqxNs), scheduler [12](https://www.youtube.com/watch?v=oWevpnv3RI0) (см. [0_как_учить_pytorch](../../../../pytorch/pytorch%20дубинин/0_как_учить_pytorch.md)).

#### 🔵 **▸ Handbook (ментор)** · карта гл. 45

| § handbook | На сайте | Якорь |
|:---:|:---|:---|
| 45.1 | инициализация He/Xavier | [§2](#2-инициализация-handbook-451) |
| 45.2 | BN / LN / GN | [§3](#3-нормализации-handbook-452) |
| 45.3 | gradient clipping | [§4](#4-clip-градиента-handbook-453) |
| 45.4 | warmup, scheduler | [§5](#5-warmup-и-lr-handbook-454) |
| 45.5 | residual | [§6](#6-residual-handbook-455) |
| 45.6 | чек-лист отладки | [§7](#7-арсенал-и-отладка-handbook-456) |
| — | собес | [§10](#10-перед-собесом-mle--ml-инженер) |

**Практика:** [practice/](./practice/README.md) · [handbook_gl45_практика.ipynb](./practice/handbook_gl45_практика.ipynb)

Дубли/углубление с базой: инициализация и BN — [d.4.36](../../d.4%20Deep%20Learning/d.4.36%20Оптимизация%20и%20обучение%20в%20DL/d.4.36%20Оптимизация%20и%20обучение%20в%20DL.md) §1; Dropout, входная нормализация — [d.4.37](../../d.4%20Deep%20Learning/d.4.37%20Регуляризация%20в%20DL/d.4.37%20Регуляризация%20в%20DL.md). Scheduler, warmup в коде — [pytorch/12](../../../../pytorch/pytorch%20дубинин/12/12_lr_scheduler.ipynb). BPTT clipping — [d.5.40](../d.5.40%20Последовательности%20RNN%20LSTM%20GRU%20Transformer/d.5.40%20Последовательности%20RNN%20LSTM%20GRU%20Transformer.md).

---

## 0. Зачем отдельная глава

Архитектуру понять легко; **сойдётся ли loss** — зависит от мелочей: нули в весах, lr без warmup, NaN от взрыва градиента. Глава 45 — **чек-лист инженера** при обучении трансформеров, глубоких MLP и RNN.

Для **fine-tune BERT/LLM** критичны: **малый lr**, **warmup**, **clip**, **LayerNorm** (не путать с BatchNorm).

---

## 1. Инициализация *(handbook 45.1)*

| Ошибка | Почему плохо |
| --- | --- |
| **все веса = 0** (или константа) | симметрия нейронов — одинаковые градиенты навсегда |
| **слишком большие** | активации и градиенты **взрываются** по слоям |
| **слишком маленькие** | **затухание** сигнала |

| Схема | Под что |
| --- | --- |
| **Xavier / Glorot** | tanh, sigmoid |
| **He / Kaiming** | **ReLU** (дефолт в современных CNN/MLP) |

He: дисперсия весов ∝ 2/n_in → std ≈ √(2/n_in).

```python
nn.init.kaiming_normal_(layer.weight, nonlinearity="relu")
nn.init.zeros_(layer.bias)
```

У `nn.Linear` в PyTorch уже разумный дефолт — **не обнуляй веса руками**.

Глубокий MLP без He — loss часто **не падает** (handbook: 10+ слоёв на digits).

---

## 2. Нормализации *(handbook 45.2)*

Нормируют активации: вычесть mean, поделить на std, затем обучаемые γ, β.

| Норма | Статистики по | Когда |
| --- | --- | --- |
| **BatchNorm** | батчу (per channel в CNN) | vision, большой batch |
| **LayerNorm** | признакам **одного** объекта | **трансформеры**, RNN |
| **GroupNorm** | группам каналов | малый batch, детекция |

```python
bn = nn.BatchNorm1d(64)(x)   # по батчу, per feature
ln = nn.LayerNorm(64)(x)     # per object, batch size не важен
```

**Правило:** CNN → BN; NLP/transformer → **LN**; train/eval для BN — [d.4.37](../../d.4%20Deep%20Learning/d.4.37%20Регуляризация%20в%20DL/d.4.37%20Регуляризация%20в%20DL.md).

---

## 3. Clip градиента *(handbook 45.3)*

В **RNN и трансформерах** норма градиента иногда **взрывается** → NaN.

```python
torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
# затем optimizer.step()
```

Если после шага `loss=nan` — первые подозреваемые: **слишком большой lr** и отсутствие clip.

---

## 4. Warmup и lr *(handbook 45.4)*

В начале веса случайны — **большой lr** ломает модель. **Warmup:** первые шаги lr растёт от 0 до рабочего, потом cosine/step decay.

**Трансформеры без warmup** часто **не сходятся**. Fine-tune BERT: lr ~2e-5 + короткий warmup — стандарт.

Подробнее scheduler'ы — d.4.36 §2.6, pytorch/12.

---

## 5. Residual *(handbook 45.5)*

$$\Large y = F(x) + x$$

Не только ResNet: **блок трансформера** — attention + FFN с residual.

Градиент может «проехать» по **+x**, минуя затухание в F(x) → **сотни слоёв** обучаемы. Связь с [d.5.41](../d.5.41%20Свёрточные%20сети%20CNN/d.5.41%20Свёрточные%20сети%20CNN.md) (ResNet) и [d.5.40](../d.5.40%20Последовательности%20RNN%20LSTM%20GRU%20Transformer/d.5.40%20Последовательности%20RNN%20LSTM%20GRU%20Transformer.md).

---

## 6. Арсенал и отладка *(handbook 45.6)*

| Приём | Зачем |
| --- | --- |
| **AdamW** (weight decay) | веса не раздуваются |
| **label smoothing** | не переуверенность softmax |
| **AMP + grad accumulation** | память/скорость, большой эффективный batch |
| **seed** | воспроизводимость экспериментов |

### «Сеть не учится» — порядок проверки

1. **Learning rate** (чаще всего виноват).
2. **Данные и метки** (перепутаны классы, утечка).
3. **Масштаб входа** (нормализация).
4. **Инициализация**.
5. **NaN** → clip + уменьшить lr.

Краткий список из handbook — в [§10](#10-перед-собесом-mle--ml-инженер).

---

## 7. Связь с NLP / recsys

| Ситуация | Тонкость |
| --- | --- |
| Fine-tune классификатора текста | маленький lr, warmup, LN внутри BERT |
| Обучение two-tower с нуля | He/init, возможно BN на табличных фичах, LN на эмбеддинг-стеке |
| Длинные сессии (RNN/Transformer4Rec) | **clip** обязателен |
| Большой batch в ранжировании | grad accumulation |

---

## 8. Практика (handbook, позже)

MLP 10+ слоёв: нулевая vs большая vs He init; BN стабилизирует; искусственный взрыв + clip.

---

## 10. Перед собесом (MLE / ML-инженер)

### Не перепутать

| Ловушка | Ответ |
| --- | --- |
| **d.5.45** vs **d.4.36** | d.4.36 — **база** (SGD, Adam, BN в целом); **глава 45** — **сводка трюков** и **отладка**, когда сеть уже «не учится». |
| **d.5.45** vs **d.5.44** | Здесь — **как обучать / fine-tune**; d.5.44 — **сжатие готовой** модели под inference. |
| **BatchNorm** vs **LayerNorm** | **CNN, большие batch** → BN; **Transformer, малый batch, NLP** → **LN** по токенам/последовательности. |
| **He** vs **Xavier** | **He** √(2/fan_in) — под **ReLU**; Xavier — tanh/sigmoid. |

### Частые вопросы — короткие ответы

1. **Сеть не учится — с чего начать?** — **lr** → данные/метки → **нормализация входа** → инициализация → **NaN** → clip + уменьшить lr ([§7](#7-арсенал-и-отладка-handbook-456)).
2. **Зачем gradient clipping?** — RNN/трансформеры: **взрыв** градиента по длине → `clip_grad_norm_` перед `step`.
3. **Warmup?** — Стабильный старт **трансформера/BERT**: lr с **нуля** плавно вверх, потом decay.
4. **Residual?** — **y = F(x) + x** — путь градиента «в обход» глубокого F → ResNet, блок transformer.
5. **Fine-tune BERT?** — **Малый lr**, warmup, **LN** (не BN), иногда clip → связка с [d.5.42](../d.5.42%20Transfer%20learning/d.5.42%20Transfer%20learning.md).

### Чек-лист «готов к вопросам по главе 45» (ML Handbook)

- [ ] **He** для ReLU; нулевая инициализация = симметрия.
- [ ] **BN / LN** — когда какой.
- [ ] **lr + warmup** для трансформера; scheduler по задаче.
- [ ] **gradient clipping** — когда обязателен.
- [ ] **residual** — зачем для глубины.
- [ ] Нормализация **входных** признаков (и **ImageNet** stats при transfer).

«90% проблем» — отсюда (формулировка ментора).

---

## 11. Шпаргалка

Нуль в весах = симметрия. He ≈ √(2/fan_in). CNN→BN, Transformer→LN. clip_grad_norm перед step. Warmup для transformers. Residual = градиентный лифт. **Собес:** [§10](#10-перед-собесом-mle--ml-инженер).

Назад: [d.5.44](../d.5.44%20Оптимизация%20нейросетей%20сжатие/d.5.44%20Оптимизация%20нейросетей%20—%20дистилляция%20квантование%20прунинг.md) · [карта d.5](../d.5%20advanced%20Deep%20Learning.md)