## Домашнее задание по курсу.

Правила выполнения и сроки опубликованы в СДО (LMS). Внимательноих прочитайте.

СОБЛЮДАЙТЕ СРОКИ И ПРАВИЛА.

Удачи!

Код для контроля
```python
from sklearn.metrics import ConfusionMatrixDisplay, classification_report
from sklearn.metrics import accuracy_score

y_true = pd.read_csv('y_true.csv')


ConfusionMatrixDisplay.from_predictions(y_true, y_predict);
print('accuracy_score :', accuracy_score(y_true, y_predict))
print(classification_report(y_true, y_predict))
```
