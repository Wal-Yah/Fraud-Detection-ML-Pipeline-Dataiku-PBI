## Nettoyage — kyc_score

**Problème** : 8% de valeurs manquantes + outliers (valeurs à -1, 0, 999)

**Choix** : imputation par la médiane (pas la moyenne)

> La moyenne sur [45, 52, 60, 63, 68, 71, **999**] = 194 → faussée  
> La médiane = 63 → valeur du milieu, insensible aux extrêmes

**Ordre des opérations dans Dataiku (important)** :
1. Remplacer les NaN par la médiane → `Fill with median`
2. Supprimer les outliers → `Remove rows where kyc_score < 1 OR > 100`

> ⚠️ Inverser cet ordre changerait la médiane calculée

**Résultat** : toutes les lignes vides reçoivent la même valeur (ex: 51).  
Normal — c'est la médiane globale du portefeuille, valeur neutre attribuée  
aux dossiers KYC incomplets.

**Logique métier** : un dossier incomplet n'est ni risqué ni clean.  
En production : imputation conditionnelle par segment client (Retail, Private…)