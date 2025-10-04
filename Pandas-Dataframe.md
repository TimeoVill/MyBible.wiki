# Import
```python
import pandas as pd
```
# Exploration
***
### Visualiser des données
head(x) : affiche les x premières données / tail(x) : affiche les x dernières données / sample(x) : affiche x données au hasard.
```python
df.head()
df.tail()
df.sample()
```

# Visualisation
***
### Histogrammes
Afficher la distribution des valeurs des variables du dataframe sous forme d'histogrammes.
```python
import matplotlib.pyplot as plt

df.hist()
plt.show()
```