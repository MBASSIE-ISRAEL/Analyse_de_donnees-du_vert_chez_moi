# Analyse de données : « Du vert près de chez moi » 
---


Ce dépôt/notebook propose une exploration de données sur des propositions de végétalisation à Paris, ainsi que des exercices de manipulation de données en Python. Il couvre la préparation, l’analyse descriptive, quelques éléments de *feature engineering*, un aperçu de corrélations et une cartographie interactive des projets.


Objectifs pédagogiques et analytiques
---

- S’exercer aux opérations de base en pandas (création/ajout de colonnes, filtrage, itération, fonctions personnalisées).
- Charger et nettoyer un jeu de données réel (remplacements de valeurs, renommage de colonnes, harmonisation de catégories).
- Produire des visualisations (comptages par arrondissement, analyses croisées).
- Encoder des variables qualitatives et examiner les corrélations avec une cible (Target).
- Réaliser une cartographie interactive des projets (acceptés vs refusés) avec Folium.

---

Contenu du notebook
---

1. Partie 1 — Manipulations pandas

   * Création d’un `DataFrame` jouet avec des types variés (booléens, NaN, chaînes, dicts, listes, dates).
   * Exemples :

     * Détection de multiples (3 ou 4) ;
     * Extraction conditionnelle d’identifiants depuis des dicts ;
     * Jointure logique entre colonnes pour construire des listes/dictionnaires ;
     * Création d’une colonne calculée (`col_calculate`) ;
     * Définition d’une fonction **sigmoïde** et application vectorisée ;
     * Comparaison de premiers éléments entre listes et chaînes.

2. Partie 2 — Jeu de données « du-vert-pres-de-chez-moi.csv »

   * Lecture du CSV (séparateur `;`, encodage `utf-8`).
   * **Nettoyage & harmonisation** :

     * Remplacement des valeurs de *Avancement du projet* par deux classes (**Réalisé** / **Refusé**), puis renommage en **`Target`** ;
     * Standardisation d’une nouvelle variable **`Type généralisé`** à partir de la colonne *Type de végétalisation* (regroupement par mots-clés : *Mur végétalisé*, *Pot ou bac à fleurs*, *Plantation d’arbre*, *Jardinière en pleine terre*, *Végétalisation d’un pied d’arbre*, *Autre proposition*).
   * **Analyses descriptives** :

     * Comptage par **arrondissement** (barres) ;
     * **Analyse croisée** (arrondissement × type de végétalisation) via `pivot_table` + barres empilées ;
     * **Encodage** des variables qualitatives (`LabelEncoder`) et **matrice de corrélation** (visualisée en *heatmap*).
   * **Cartographie Folium** :

     * Affichage de points géolocalisés (vert = **Réalisé**, rouge = **Refusé**). *Note : il faut « Faire confiance au notebook » dans Jupyter pour afficher la carte.*
---

Prérequis
---

* **Python** ≥ 3.9
* Jupyter Notebook/Lab
* Bibliothèques : `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `folium`

Installation rapide
---

```bash
# Option 1 : installation directe
pip install pandas numpy matplotlib seaborn scikit-learn folium

# Option 2 : via un environnement virtuel
python -m venv .venv
source .venv/bin/activate  # (Windows: .venv\Scripts\activate)
pip install -r requirements.txt
```

> Conseil : créez un fichier `requirements.txt` avec les dépendances ci‑dessus pour faciliter la reproduction.

---

Exécution
---

1. Lancez Jupyter :

   ```bash
   jupyter lab  # ou jupyter notebook
   ```
2. Ouvrez le notebook **Analyse\_de\_donnees\_du\_vert\_chez\_moi.ipynb**.
3. Placez le fichier **`du-vert-pres-de-chez-moi.csv`** à la racine du projet (ou adaptez le chemin dans la cellule de lecture `pd.read_csv`).
4. Exécutez les cellules dans l’ordre.



Données attendues
---

* **Fichier** : `du-vert-pres-de-chez-moi.csv`
* **Colonnes clés** (selon la version fournie) :

  * `Geo Point` (latitude,longitude), `Geo Shape`, `Arrondissement`, `Adresse`,
  * `Proposition non réalisable`, `Type de végétalisation`, `Etat de la proposition`, `Numéro`,
  * `Commentaire accompagnant la proposition` (orthographe variable), `Avancement du projet` → **`Target`** après nettoyage.


Sorties et résultats attendu
---

* Graphique **Nombre de projets par arrondissement** (barres).
* **Top arrondissements** en acceptation/refus (comptages sur `Target`).
* Diagramme **empilé** (arrondissement × `Type généralisé`).
* **Heatmap** de corrélation (après encodage) et **top variables** corrélées à `Target`.
* **Carte Folium** avec marqueurs colorés selon `Target`.


Dépannage
---

* **Carte Folium non visible** : dans Jupyter, allez dans *File → Trust Notebook* et relancez la cellule.
* **Problèmes d’encodage** : vérifier `encoding='utf-8'` à l’import. Si besoin, tester `latin-1`.
* **Valeurs manquantes** : ajuster la stratégie de remplissage selon vos besoins d’analyse.



Structure 
---
.
├─ du-vert-pres-de-chez-moi.csv
├─ Analyse_de_donnees_du_vert_chez_moi.ipynb
├─ README.md
└─ 

