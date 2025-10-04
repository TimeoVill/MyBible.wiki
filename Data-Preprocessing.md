# Split Train-Test
***
Sépare le dataset en un jeu de train (80%) et un jeu de test (20%)
```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X,y,test_size=0.2)
```

# Normalisation / Standardisation
***
### StandardScaler

```python
from sklearn.preprocessing import StandardScaler

std_scaler = StandardScaler()
X_std = std_scaler.fit_transform(X_train)
```
