**Родитель:** [d.3.25 Кросс-валидация](../d.3.25%20Кросс-валидация.md)

# d.3.25.9 Домашка KNN — подбор k по F1

## Пример из домашки KNN — подбор k по F1

> Практический кусок (раньше отдельный подконспект): 5-fold CV + перебор k по F1. Вариант через `Pipeline` + `GridSearchCV` — **§7.5.5**. **Срез / эпоха / CV-score**, early stopping, те же фолды при смене HP → [k-fold — срез, эпохи и early stopping](../../../d.6%20Практический%20ML%20и%20финальный%20проект/d.6.1%20Практический%20ML/Урок%205.%20Валидация/k-fold%20—%20срез,%20эпохи%20и%20early%20stopping.md).

### Находим лучшее значение k с помощью кросс-валидации на основе F1-меры

```python
# Находим лучшее значение k с помощью кросс-валидации на основе F1-меры
num_folds = 5
train_folds_X = []
train_folds_y = []

# ЗАДАНИЕ: разделить обучающие данные на 5 фолдов и сохранить их в train_folds_X/train_folds_y
fold_size = binary_train_X.shape[0] // num_folds
for i in range(num_folds):
    start = i * fold_size
    end = (i + 1) * fold_size
    train_folds_X.append(binary_train_X[start:end])
    train_folds_y.append(binary_train_y[start:end])

k_choices = [1, 2, 3, 5, 8, 10, 15, 20, 25, 50]
k_to_f1 = {}  # словарь: значение k -> среднее F1 (int -> float)

for k in k_choices:
    f1_scores = []  # сюда положите 5 чисел (по одному на фолд)
    

    for fold_i in range(num_folds):
        # текущий фолд — валидация, остальные — обучение
        """ На каждом шаге внутреннего цикла:
        val_X / val_y — «экзамен»: фолд fold_i (например, первый).
        train_X / train_y — учимся на всех остальных фолдах (continue, когда j == fold_i).
        predict(val_X) — сдаём экзамен на этой валидационной пачке.
        Сравниваем с val_y — считаем F1: насколько предсказания совпали с настоящими ответами этого фолда. """
        val_X = train_folds_X[fold_i]
        val_y = train_folds_y[fold_i]
        # собираем train из всех фолдов, кроме текущего (валидационного)
        train_X = []
        train_y = []
        for j in range(num_folds):
            if j == fold_i:
                continue
            for sample in train_folds_X[j]:
                train_X.append(sample)
            for label in train_folds_y[j]:
                train_y.append(label)
        # KNN внутри ждёт numpy-массивы
        train_X = np.array(train_X)
        train_y = np.array(train_y)

        knn = KNN(k=k)
        knn.fit(train_X, train_y)
        prediction = knn.predict(val_X)
        _, _, f1, _ = binary_classification_metrics(prediction, val_y)
        f1_scores.append(f1)

    # среднее арифметическое
    k_to_f1[k] = float(np.mean(f1_scores))

for k in sorted(k_to_f1):
    print("k = %d, f1 = %f" % (k, k_to_f1[k]))
```

первый цикл разбивает на 5 пачек

а потом

 ![](../../../uploads/b6a79d50-4ce2-4be2-bc27-b1454afd5244/21f54f8d-50b0-49f7-ae32-51a8252d16e2/image.png "aspect=1")

 ![](../../../uploads/b6a79d50-4ce2-4be2-bc27-b1454afd5244/aa210ffa-2292-4a03-9f14-96ce7e39c9c5/image.png "aspect=1")

 ![](../../../uploads/b6a79d50-4ce2-4be2-bc27-b1454afd5244/d5ca69e1-29b2-489d-8348-ef9f700095a6/image.png "aspect=1")

 ![](../../../uploads/b6a79d50-4ce2-4be2-bc27-b1454afd5244/2aef84bf-f0c9-47b2-813b-18fe753a9360/image.png "aspect=1")

 ![](../../../uploads/b6a79d50-4ce2-4be2-bc27-b1454afd5244/b5a168d5-16e5-49de-9720-38c340f9b0d5/image.png "aspect=1")

 ![](../../../uploads/b6a79d50-4ce2-4be2-bc27-b1454afd5244/97007c55-ec85-4cb3-bc10-9cbfcc7c35fb/image.png "aspect=1")
