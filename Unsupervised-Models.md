### DBScan
Créer et entraîner le modèle :
```python
from sklearn.cluster import DBSCAN

min_samples=3 # minimum number of samples needed to form a neighbourhood
eps=1.0 # neighbourhood search radius
metric='euclidean' # distance measure 

dbscan = DBSCAN(eps=eps, min_samples=min_samples, metric=metric).fit(coords_scaled)
```
Prédiction :
```python
df['Cluster'] = dbscan.fit_predict(df)  # Ajoute le label des clusters au dataframe de base
```
Utiliser Value_Counts pour obtenir le nombre de point par Cluster (-1 sont les points identifiés comme noise).

### HDBSCAN
Créer et entraîner le modèle :
```python
from sklearn.cluster import hdbscan

min_samples=None
min_cluster_size=3
hdb = hdbscan.HDBSCAN(min_samples=min_samples, min_cluster_size=min_cluster_size, metric='euclidean')
```