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
### Value Counts
Retourne la fréquence d'apparition des valeurs d'une variable. [Voir l'affichage sous forme d'histogramme](https://github.com/TimeoVill/MyBible/wiki/Pandas-Dataframe#distribution-des-valeurs-dune-variable)
```python
df['var_name'].value_counts()
df.var_name.value_counts()
```
### Matrice de corrélation
Calcule la matrice de corrélation. [Voir affichage d'une matrice de corrélation](https://github.com/TimeoVill/MyBible/wiki/Pandas-Dataframe#matrice-de-corr%C3%A9lation-1)
```python
df.corr()
```

# Manipulation des données
***
### Sélectionner des variables
```python
df = df[['Latitude', 'Longitude']]
```
### Supprimer une variable
```python
df.drop('var_name',axis=1)
df.drop(['var_name1','var_name2'], axis=1)
```
### Filtrer selon une variable
```python
df = df[df.var_name == value]
df = df[df.var_name > value]
```
### Changer le type d'une variable
```python
df[['var_name1','var_name2']] = df[['var_name1','var_name2']].astype('float')
```
iLoc, Trier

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
### Distribution des valeurs d'une variable
Afficher la distribution des valeurs d'une variable catégorielle (sous forme d'histogramme).
```python
category_counts = df['var'].value_counts()

# Plot the count plot
plt.bar(category_counts.index, category_counts.values, color='blue')
plt.xlabel('var')
plt.ylabel('Count')
plt.title('Category Distribution')
plt.xticks(rotation=45)  # Rotate labels for better readability if needed
plt.show()
```
### Matrice de corrélation
Matrice de corrélation complète : 
```python
import matplotlib.pyplot as plt
import seaborn as sns

correlation_matrix = df.corr()

plt.figure(figsize=(10, 8))
sns.heatmap(correlation_matrix, annot=True, cmap='coolwarm', fmt='.2f', linewidths=0.5)
```
Matrice de corrélation sur une seule variable : 
```python
import matplotlib.pyplot as plt

correlation_values = raw_data.corr()['var_name'].drop('var_name')
correlation_values.plot(kind='barh', figsize=(10, 6))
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