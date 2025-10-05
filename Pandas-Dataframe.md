# Import
```python
import pandas as pd
```
# Exploration des données
***
### Visualiser des données
head(x) : affiche les x premières données / tail(x) : affiche les x dernières données / sample(x) : affiche x données au hasard.
```python
df.head()
df.tail()
df.sample()
```
### Matrice de corrélation
Calcule la matrice de corrélation.
```python
df.corr()
```
# Manipulation des données
***
### Supprimer une variable
```python
df.drop('var_name',axis=1)
```
iLoc, Drop

# Visualisation des données
***
### Histogrammes
Afficher la distribution des valeurs des variables du dataframe sous forme d'histogrammes.
```python
import matplotlib.pyplot as plt

df.hist()
plt.show()
```
### Matrice de nuage de point X vs Y
Afficher toutes les combinaisons possibles de nuages de point XvsY entre les variables d'un DataFrame.
```python
import matplotlib.pyplot as plt

pd.plotting.scatter_matrix(df, alpha=0.2)
plt.show()
```
Meilleur affichage :
```python
import matplotlib.pyplot as plt

axes = pd.plotting.scatter_matrix(df, alpha=0.2)
# need to rotate axis labels so we can read them
for ax in axes.flatten():
    ax.xaxis.label.set_rotation(90)
    ax.yaxis.label.set_rotation(0)
    ax.yaxis.label.set_ha('right')

plt.tight_layout()
plt.gcf().subplots_adjust(wspace=0, hspace=0)
plt.show()
```

# Type et format
***
### Df vers Pandas.Serie (tableau 1D)
Deux méthodes pour obtenir un Pandas.Serie : 
```python
df.var_name
df['var_name']
```
### Pandas.Serie vers NP Array (tableau 1D)
```python
pd_serie.to_numpy()
```
### NP Array 1D vers np array 2D
```python
array.reshape(-1,1)
```