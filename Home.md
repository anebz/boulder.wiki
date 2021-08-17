Welcome to the boulder wiki!

Other pages in this wiki

* [Initial data cleanup](https://github.com/anebz/boulder/wiki/Initial-data-cleanup)
* [Classical ML experiments](https://github.com/anebz/boulder/wiki/Classical-ML-experiments)

## Unify interval data

[Issue 23 of the repo](https://github.com/anebz/boulder/issues/239): Fixed with this script:

```python
import pandas as pd
df = pd.read_csv('boulderdata.csv')

# change the time and the value. :15 -> :20 and :45 -> :40. remove the :30

df['current_time'] = df['current_time'].apply(lambda x: x.replace(':15', ':20').replace(':45', ':40'))
df = df[~df['current_time'].str.contains(':30')]

df = df.set_index('current_time')
df.to_csv('boulderdata.csv')
```