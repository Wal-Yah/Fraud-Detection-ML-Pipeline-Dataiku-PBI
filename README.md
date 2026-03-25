# Détection de Fraude Bancaire — Pipeline Data End-to-End

> **Stack** : SQL · Dataiku DSS · Power BI  
> **Secteur** : Banque — Fraude & Compliance (LCBFT)  
> **Données** : 2 datasets synthétiques (2 000 lignes chacun)

---

## Contexte

Projet d'analyse data simulant le travail d'un analyste dans une équipe **Risk & Compliance** bancaire.

L'objectif est de détecter les clients à risque de fraude en croisant deux sources de données :
- les comportements transactionnels (canaux, montants, pays, alertes compliance)
- le profil crédit (score, endettement, incidents de paiement)

Le résultat final est un **score de risque ML par client (0 à 1)** visualisé dans un dashboard Power BI interactif destiné aux équipes compliance et direction.

---

## Architecture du pipeline

```
fraude_dirty.csv  ──┐
                    ├──► Dataiku (nettoyage + jointure + ML) ──► Power BI (dashboard)
credit_scoring.csv ─┘
```

| Étape                 | Outil                         | Livrable                            |
|-----------------------|-------------------------------|-------------------------------------|
| Nettoyage des données | Dataiku DSS — recette Prepare | Dataset propre sans NaN ni outliers |
| Jointure des sources  | Dataiku DSS — recette Join    | Dataset fusionné (1 800 lignes)     |
| Modèle ML             | Dataiku DSS — AutoML (XGBoost)| Score de risque fraude par client   |
| Visualisation         | Power BI Desktop              | Dashboard 3 pages + DAX + RLS       |
 ---------------------------------------------------------------------------------------------

## Datasets

### `fraude_compliance_DIRTY_2080.csv`
2 080 lignes · 29 colonnes · problèmes de qualité volontairement injectés

| Problème | Volume | Colonnes concernées |
|----------|--------|---------------------|
| Valeurs manquantes (NaN) | 880 cellules (~8%) | kyc_score, pep_flag, pays_destination… |
| Doublons | 80 lignes (~4%) | Double saisie sur nom_client |
| Outliers | 95 valeurs | Âges impossibles, montants négatifs, KYC > 100 |

Variables clés : `kyc_score`, `pep_flag`, `pays_a_risque_flag`, `fraude_confirmee` (cible ML), `nb_alertes_compliance`

### `profil_credit_scoring_2100.csv`
2 100 lignes · 21 colonnes · jointure possible sur `nom_client`

Variables clés : `score_credit` (300–850), `taux_endettement_pct`, `nb_incidents_paiement`, `statut_credit`, `risque_credit`

---

## Nettoyage des données (Dataiku)

Voir [`dataiku/NETTOYAGE.md`](dataiku/NETTOYAGE.md) pour le détail complet.

Choix techniques principaux :

- **Médiane** pour les NaN numériques (robuste aux outliers — ex: kyc_score)
- **Catégorie `Non_verifie`** pour `pep_flag` manquant (≠ "Non" — non-conformité compliance)
- **Winsorisation** pour les montants aberrants (on corrige sans supprimer la ligne)
- **Déduplication** sur 3 clés combinées : `nom_client + canal + montant_total`

---

## Modèle ML — Détection de fraude

**Variable cible** : `fraude_confirmee` (0 = propre, 1 = fraude)  
**Type** : Classification binaire  
**Algorithmes testés** : Random Forest · XGBoost · Logistic Regression  
**Métrique** : AUC-ROC (cible > 0.80)

Top features prédictives identifiées par le modèle :
1. `kyc_score` (faible score = risque élevé)
2. `pays_a_risque_flag` (transactions vers pays LCBFT)
3. `canal_a_risque_flag` (crypto-exchange, virement international)
4. `pep_flag` (Personne Exposée Politiquement)
5. `score_credit` (corrélation inverse avec la fraude)

> ⚠️ Colonnes exclues du modèle pour éviter la data leakage :
> `risque_label`, `statut_dossier`, `risque_score_compliance`

---

## Dashboard Power BI

Voir [`powerbi/DASHBOARD.md`](powerbi/DASHBOARD.md) pour le détail des DAX et visuels.

**3 pages** :

| Page | Audience | Contenu |
|------|----------|---------|
| Vue Executive | Direction, RSSI | KPIs globaux, évolution mensuelle, carte géographique |
| Analyse des facteurs | Analystes fraude | Scatter ML, heatmap horaires, impact KYC, top pays |
| Liste clients à risque | Compliance, LCBFT | Tableau filtrable par score, drill-through fiche client |

**Fonctionnalités implémentées** :
- 20+ mesures DAX (CALCULATE, RANKX, TOPN, Time Intelligence YTD)
- Row-Level Security (RLS) par profil : Analyste Retail / Compliance / Direction
- Drill-through inter-pages (vue globale → fiche client)
- Mise en forme conditionnelle (rouge/orange/vert selon score ML)
- Signets pour les présentations aux comités de direction

---

## Compétences démontrées

| Domaine | Compétence |
|---------|-----------|
| Data Quality | Détection et traitement de NaN, doublons, outliers |
| SQL | Jointures, agrégations, vues analytiques |
| Dataiku DSS | Pipeline no-code/low-code, AutoML, déploiement de modèle |
| Power BI | Modèle en étoile, DAX avancé, RLS, publication Service |
| Métier bancaire | KPIs LCBFT, conformité PEP, Risk & Compliance |

---

## Structure du repo

```
├── README.md
├── data/
│   ├── fraude_compliance_DIRTY_2080.csv
│   └── profil_credit_scoring_2100.csv
├── dataiku/
│   └── NETTOYAGE.md
├── powerbi/
│   └── DASHBOARD.md
└── sql/
    └── requetes_analyse.sql
```

---

*Projet réalisé dans le cadre d'une montée en compétences data — secteur bancaire.*
