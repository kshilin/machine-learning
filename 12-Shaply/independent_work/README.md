# Отбор признаков
```python
import pickle
        
with open('saved_dictionary.pkl', 'rb') as f:
    loaded_dict = pickle.load(f)

loaded_dict

s = pd.Series(loaded_dict)
target_positions = mask  # Порядковые номера строк (начиная с 0)
 
# Превращаем Series в DataFrame и применяем стиль
styled = s.to_frame().style.apply(
    lambda col: [
        'background-color: red' if i in target_positions else ''
        for i in range(len(col))
    ]
)
 
styled

```
