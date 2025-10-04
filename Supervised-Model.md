### Régression linéaire
Créer et entraîner le modèle :
```python
from sklearn.linear_model import LinearRegression

# Create a model object
regressor = LinearRegression()
# Train the model in the training data
regressor.fit(X_train, y_train)
```
Afficher l'équation y = aX1 + bX2 ... + c :
```python
regressor.coef_ #Coefficients (a, b, ...)
regressor.intercept_ #Valeur cible (c)
```

### Régression logistique
Créer et entraîner le modèle :
```python
from sklearn.linear_model import LogisticRegression

# Create a model object
regressor = LogisticRegression()
# Train the model in the training data
regressor.fit(X_train, y_train)
```
Afficher l'équation y = aX1 + bX2 ... + c :
```python
regressor.coef_ #Coefficients (a, b, ...)
regressor.intercept_ #Valeur cible (c)
```
Prédiction : 
```python
regressor.predict(X_test) #Prédiction binaire (0 ou 1)
regressor.predict_proba(X_test) #Prédiction en proba (entre 0 et 1)
```