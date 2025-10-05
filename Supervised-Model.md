### Régression linéaire
Créer et entraîner le modèle :
```python
from sklearn.linear_model import LinearRegression

model = LinearRegression()
model.fit(X_train, y_train)
```
Afficher l'équation y = aX1 + bX2 ... + c :
```python
model.coef_ #Coefficients (a, b, ...)
model.intercept_ #Valeur cible (c)
```

### Régression polynomiale
```python
from sklearn.preprocessing import PolynomialFeatures
from sklearn.linear_model import LinearRegression

poly = PolynomialFeatures(degree=2)
X_poly = poly.fit_transform(X)
model = LinearRegression().fit(X_poly, y)
```

### Régression logistique
Créer et entraîner le modèle :
```python
from sklearn.linear_model import LogisticRegression

model = LogisticRegression()
model.fit(X_train, y_train)
```
Afficher l'équation y = aX1 + bX2 ... + c :
```python
model.coef_ #Coefficients (a, b, ...)
model.intercept_ #Valeur cible (c)
```
Prédiction : 
```python
model.predict(X_test) #Prédiction binaire (0 ou 1)
model.predict_proba(X_test) #Prédiction en proba (entre 0 et 1)
```

### Decision Tree
Régression : 
```python
from sklearn.tree import DecisionTreeRegressor

dt_reg = DecisionTreeRegressor(criterion = 'squared_error', max_depth=8)
dt_reg.fit(X_train, y_train)
```
Classification :
```python
from sklearn.tree import plot_tree

decisionTree= DecisionTreeClassifier(criterion="entropy", max_depth = 4)
decisionTree.fit(X_train,y_train)
```
Visualiser les branches du Decision Tree : 
```python
from sklearn.tree import plot_tree
import matplotlib.pyplot as plt

plot_tree(drugTree)
plt.show()
```

### Random Forest
Régression : 
```python
from sklearn.ensemble import RandomForestRegressor

rf = RandomForestRegressor(n_estimators=100, random_state=42)
rf.fit(X_train, y_train)
```

### XGBoost
Régression : 
```python
from xgboost import XGBRegressor

xgb = XGBRegressor(n_estimators=100, random_state=42)
xgb.fit(X_train, y_train)
```

### KNN
Régression : ?
```python
```
Classification : 
```python
from sklearn.neighbors import KNeighborsClassifier
```