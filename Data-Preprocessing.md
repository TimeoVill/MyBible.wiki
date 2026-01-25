# Split Train-Test
***
Sépare le dataset en un jeu de train (80%) et un jeu de test (20%)
```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X,y,test_size=0.2)
```
# Vérifier le dataset
***
### Valeur nulle
Identifier/compter les valeurs nulles du DataFrame.
```python
df.isnull().sum()
```

# Filtrer
***
Filtrer par valeur d'une variable.
```python
df = df[df.var_name == value]
df = df[df.var_name > value]
```

# Transformer les variables
***
### Encoder la variable cible - LabelEncoder / Map
Convertie les valeurs d'une variable catégorielle en numéro (code).
LabelEncoder :
```python
from sklearn.preprocessing import LabelEncoder

label_encoder = LabelEncoder()
df['var_name'] = label_encoder.fit_transform(df['var_name'])
```
Mapping :
```python
custom_map = {'catA':0,'catB':1,'catC':2,'catX':3,'catY':4}
df['var_num'] = df['var'].map(custom_map)
```
### Encoder les variables ordinales - OrdinalEncoder
### Encoder les variables catégorielles - OneHotEncoder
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

### Normalisation
```python
from sklearn.preprocessing import normalize
```

