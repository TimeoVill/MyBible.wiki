# Import
***
```python
import matplotlib.pyplot as plt
```
# Paramètres du graph
***
Label name, limit, etc
```python
plt.xlabel("varX")
plt.ylabel("varY")
plt.xlim(0,100)
plt.xlim(0,100)
```

# Types de graphes ?
***
### Nuage de point
Affiche un nuage de point avec la variable X en abscisse et la variable Y en ordonnée.
```python
plt.scatter(df.var1, df.var2)
plt.xlabel("var1")
plt.ylabel("var2")
plt.show()
```
