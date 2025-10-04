# Split Train-Test
***
Sépare le dataset en un jeu de train (80%) et un jeu de test (20%)
```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X,y,test_size=0.2)
```

# Transformer les variables
***
### OneHotEncoder
```python
from sklearn.preprocessing import OneHotEncoder


```

# Normalisation / Standardisation
***
### StandardScaler

```python
from sklearn.preprocessing import StandardScaler

std_scaler = StandardScaler()
X_std = std_scaler.fit_transform(X_train)
```
Exemple : 
```python
# Standardizing continuous numerical features
continuous_columns = data.select_dtypes(include=['float64']).columns.tolist()

scaler = StandardScaler()
scaled_features = scaler.fit_transform(data[continuous_columns])

# Converting to a DataFrame
scaled_df = pd.DataFrame(scaled_features, columns=scaler.get_feature_names_out(continuous_columns))

# Combining with the original dataset
scaled_data = pd.concat([data.drop(columns=continuous_columns), scaled_df], axis=1)
```

