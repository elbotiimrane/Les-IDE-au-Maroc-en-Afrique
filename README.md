# Les IDE au Maroc en Afrique 🌍

> **Projet Finance Internationale — ENCG Settat 2025–2026**
>
> Analyse économétrique des déterminants des Investissements Directs Étrangers (IDE) au Maroc et en Afrique subsaharienne à partir de données réelles World Bank (WDI/WGI).

---

## Aperçu

Ce projet étudie les facteurs qui expliquent les flux d'IDE entrants vers les pays africains, avec un focus particulier sur le **positionnement du Maroc** comme hub d'investissement régional et sur sa stratégie d'expansion vers le continent (IDE sortants : Attijariwafa Bank, BMCE/Bank of Africa, OCP, Maroc Telecom).

### Équation principale estimée

```
IDE_in_it = α_i + β₁·ln(PIB/hab) + β₂·Inflation + β₃·Ouverture
           + β₄·Gouvernance + β₅·ln(Taux de change) + β₆·Dév. financier
           + β₇·Compte courant + β₈·Dette extérieure + β₉·Réserves + ε_it
```

---

## Contenu du dépôt

```
Les IDE au Maroc en Afrique/
├── modele_ide_reel.py              # Script Python — modèle économétrique complet
├── panel_ide_final.csv             # Panel de données (WDI + WGI, Banque Mondiale)
├── dashboard_resultats.html        # Tableau de bord interactif — résultats économétriques
├── dashboard_resultats_finance.html# Tableau de bord interactif — analyse financière
├── rapport_final_v3_corrige.pdf    # Rapport final (PDF)
└── rapport_final_v3_corrige.docx   # Rapport final (Word)
```

---

## Méthodologie économétrique

Le script Python (`modele_ide_reel.py`) implémente le pipeline suivant en **7 sections** :

| Section | Contenu |
|---------|---------|
| 1 | Chargement & nettoyage des données WDI/WGI |
| 2 | Spécification du modèle et justification des variables |
| 3 | **Estimateur Within** (Effets Fixes) — élimine l'hétérogénéité individuelle |
| 4 | **Estimateur GLS Swamy-Arora** (Effets Aléatoires) — quasi-demeaning |
| 5 | **Test de Hausman** — sélection du modèle retenu (EF vs EA) |
| 6 | **Modèle IDE sortants Maroc** (OLS HC1) |
| 7 | Statistiques descriptives, corrélations & profil Maroc vs moyenne panel |

### Variables explicatives

| Variable | Source | Signe attendu |
|----------|--------|---------------|
| ln(PIB/habitant) | WDI | ＋ |
| Inflation (déflateur PIB) | WDI | − |
| Ouverture commerciale (X+M)/PIB | WDI | ＋ |
| Gouvernance (indice WGI composite) | WGI | ＋ |
| ln(Taux de change officiel LCU/USD) | WDI | ambivalent |
| Développement financier (crédit privé/PIB) | WDI | ＋ |
| Solde compte courant/PIB | WDI | − |
| Dette extérieure/RNB | WDI | ambigu |
| Réserves (mois d'importations) | WDI | ＋ |

---

## Données

- **Source** : [World Development Indicators (WDI)](https://databank.worldbank.org/source/world-development-indicators) + Worldwide Governance Indicators (WGI) — Banque Mondiale
- **Couverture** : Panel non cylindré de pays africains (2000–2022 environ)
- **Format** : `panel_ide_final.csv` — une observation par pays-année
- **Variables clés** : `country`, `year`, `ide_in` (IDE entrants, % PIB), `ide_out` (IDE sortants), variables macro et de gouvernance

---

## Installation & utilisation

### Prérequis

```bash
pip install numpy pandas scipy
```

### Exécution du modèle

```bash
# Depuis le dossier contenant les fichiers
cd "Les IDE au Maroc en Afrique"
python modele_ide_reel.py
```

Le script affiche dans la console les résultats des estimations (Effets Fixes, Effets Aléatoires, Test de Hausman, OLS Maroc) ainsi que les statistiques descriptives et le profil Maroc vs moyenne africaine.

### Tableaux de bord interactifs

Ouvrir directement dans un navigateur :

- `dashboard_resultats.html` — Visualisations des résultats économétriques
- `dashboard_resultats_finance.html` — Analyse financière des flux IDE

---

## Principaux résultats

- Le **test de Hausman** détermine si les Effets Fixes ou Aléatoires sont retenus pour le panel.
- La **gouvernance** et l'**ouverture commerciale** ressortent comme des déterminants positifs et significatifs des IDE entrants.
- Le Maroc se positionne nettement **au-dessus de la moyenne africaine** sur plusieurs indicateurs (gouvernance, développement financier, réserves).
- Les IDE sortants marocains sont portés par la **solidité du système bancaire** et l'accumulation de réserves de change.

---

## Structure du rapport

Le rapport final (`rapport_final_v3_corrige.pdf`) couvre :
1. Revue de littérature (paradigme OLI, théorie d'Uppsala)
2. Présentation des données et statistiques descriptives
3. Spécification et estimation des modèles
4. Interprétation économique des résultats
5. Recommandations de politique économique

---

## Auteurs

Projet réalisé dans le cadre du cours de **Finance Internationale**  
École Nationale de Commerce et de Gestion de Settat (ENCG Settat) — 2025–2026
