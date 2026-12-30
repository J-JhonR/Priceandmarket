# Prix du riz tchako en Haïti : où les prix augmentent-ils le plus vite ?

Projet de cours de Data Science. Une ONG peut renforcer son aide dans deux départements et veut
savoir lesquels choisir à partir des prix d'un produit de base.

**Recommandation provisoire :** Ouest en premier choix, Sud-Est en second (confiance moyenne à faible).

## Données

- `wfp_food_prices_hti.csv` : 19 107 relevés de prix, janvier 2005 à août 2026 (source : PAM, HDX « Haiti - Food Prices »).
- `wfp_markets_hti.csv` : 182 marchés, reliés aux prix par `market_id`.

Le produit analysé est le **riz tchako**, en **marmite**, prix de détail, en gourdes (HTG).

## Contenu du dépôt

| Fichier | Contenu |
|---|---|
| `Priceandmarket.ipynb` | Notebook complet : chargement, nettoyage, SQL, variations, bootstrap |
| `rapport.docx` | Rapport destiné à l'ONG (contexte, méthode, conclusion, limites) |
| `tableau_1_variation_2024.csv` | Variation sur 12 mois par département, en 2024 |
| `tableau_2_ecart_2024.csv` | Écart de prix Sud-Est − Ouest, mois par mois |
| `tableau_3_mois_manquants.csv` | Mois sans relevé par département, 2005-2024 |

## Comment reproduire

1. Installer Python 3 avec `pandas`, `numpy`, `matplotlib`.
2. Placer les deux fichiers CSV dans le même dossier que le notebook.
3. Ouvrir `Priceandmarket.ipynb` dans Jupyter Notebook.
4. Lancer **Kernel → Restart & Run All**.

## Limites principales

- Les données de riz tchako en marmite s'arrêtent en décembre 2024. La recommandation ne dit rien de 2025 et 2026.
- Une seule année (2024) sert à comparer les départements.
- Plusieurs départements ont peu de relevés. Nippes n'a pas de relevé de riz tchako en marmite.
- Les valeurs manquantes ne sont jamais remplacées par 0 ni interpolées : elles restent absentes des calculs.

## Auteur

Gamanuel : étudiant en Génie Informatique, Université Quisqueya, Port-au-Prince.