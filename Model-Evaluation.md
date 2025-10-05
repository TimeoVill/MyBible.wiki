# Regression
***
### Mean Absolute Error
Mesure l'erreur moyenne (différence moyenne entre valeur prédite et valeur réelle) en valeur absolue. <ins>Résultat dans la même unité que la variable cible.</ins>
```python
from sklearn.metrics import mean_absolute_error

mean_absolute_error(y_test, y_test_predict)
```

### Mean Squared Error (MSE)
Mesure l'erreur moyenne au carré. <ins>Résultat qui met en évidence les grandes erreurs mais dans une unité différente que la variable cible.</ins>
```python
from sklearn.metrics import mean_squared_error

mean_squared_error(y_test, y_test_predict)
```

### Root Mean Squared Error (RMSE)
Racine carré du MSE. <ins>Résultat qui met en évidence les grandes erreurs et dans la même unité que la variable cible.</ins>
```python
import numpy as np
from sklearn.metrics import mean_squared_error

np.sqrt((mean_absolute_error(y_test, y_test_predict))
```

### R-squared / R²
Coefficient qui estime la performance de la régression. <ins>Plus le résultat est grand, plus le modèle est performant (1 signifie un modèle parfait).</ins>
```python
from sklearn.metrics import r2_score

r2_score(y_test, y_test_predict)
```

# Classification
***
Precision
Recall
F1-Score
Matrice de confusion
Courbe ROC
AUC ROC
### Accuracy
Mesure la proportion de prédictions correctes (nb de prédictions correctes / nb total de prédictions). <ins>Plus le résultat est haut (proche de 1), plus le modèle est performant.</ins>
```python
from sklearn.metrics import accuracy_score

accuracy_score(y_test, tree_predictions)
```
### Log Loss
Mesure la qualité de la prédiction. <ins>Plus le résultat est proche de 0, plus le modèle est performant.</ins>
```python
from sklearn.metrics import log_loss

log_loss(y_test, y_test_predict_proba) #Utiliser predict_proba
```
