Ajout colonne à tableau déjà existant
``` import seaborn as sns
import pandas as pd
sns.set()
df = pd.DataFrame(data, columns=iris['feature_names'] )
```
Ajout colonne avec des critères :
```
df['label'] = df.apply(lambda x: iris['target_names'][int(x.target)], axis=1)
```

https://fr.wikipedia.org/wiki/Mod%C3%A8le_de_m%C3%A9langes_gaussiens

matrice de confusion
https://fr.wikipedia.org/wiki/Matrice_de_confusion