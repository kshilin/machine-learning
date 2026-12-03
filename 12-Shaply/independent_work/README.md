# Отбор признаков
```python
import pickle
        
with open('saved_dictionary.pkl', 'rb') as f:
    loaded_dict = pickle.load(f)

loaded_dict

import pickle
        
with open('saved_dictionary.pkl', 'rb') as f:
    loaded_dict = pickle.load(f)

col = X_train.columns[mask_columns]
col_name_origin = [loaded_dict.get(k) for k in list(col)]
col_name_origin
```
