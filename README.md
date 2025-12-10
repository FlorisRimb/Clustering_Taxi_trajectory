
# Clustering de Trajectoires GPS (Taxi Trajectory)

Ce projet a pour objectif de réaliser du **clustering de trajectoires GPS**, à partir du dataset **Taxi Trajectory** (Kaggle).
Nous appliquons deux méthodes complémentaires :

* **ST-DBSCAN** (clustering spatio-temporel sur les points GPS)
* **TRACLUS** (clustering basé sur la forme des trajectoires)

L’objectif final est de **regrouper des trajets similaires**, et d’**afficher les résultats sur une vraie carte**.

---

##  Installation et récupération du projet

```bash
git clone https://gitlab.univ-lr.fr/frimbeau/clustering_trajectory.git
cd clustering_trajectory
```

---

##  Données

Créer un dossier `data` à la racine du projet :

```
clustering_trajectory/
│
├── data/
└── cluster.ipynb
```

Télécharger les données via ce lien :
 [https://www.kaggle.com/datasets/crailtap/taxi-trajectory/data](https://www.kaggle.com/datasets/crailtap/taxi-trajectory/data)

Placer le fichier CSV (`train.csv`) dans le dossier `data/`.

---

##  Dépendances

Installer les dépendances :

```bash
pip install -r requirements.txt
```

Le fichier contient notamment :

* `pandas`, `numpy` (manipulation des données)
* `frechetdist`, `shapely` (distance entre trajectoires)
* `dtw-python` (comparaison avancée de trajectoires)
* `st-dbscan` (clustering spatio-temporel)
* `traclus-python` (clustering de trajectoires)
* `folium` (visualisation cartographique)

Si vous mettez à jour Python, il peut être nécessaire de redémarrer le kernel.

---

## Contenu du Notebook (`cluster.ipynb`)

### 1️⃣ Chargement et préparation des données

* Transformation de `POLYLINE` (texte) en tableau de points GPS `(longitude, latitude)`
* Conversion au format exploitable pour les algorithmes

### 2️⃣ Mesures de similarité entre trajectoires

* Calcul de la **distance de Fréchet** entre deux trajets
* Permet de comparer quantitativement deux trajectoires

### 3️⃣ Clustering Spatio-temporel : **ST-DBSCAN**

* Les points sont transformés en `[temps, longitude, latitude]`
* ST-DBSCAN identifie :

  * des zones d'activité denses
  * du bruit (points isolés)
* Résultat : **clustering des points GPS**

### 4️⃣ Clustering de trajectoires : **TRACLUS**

* Segmentation automatique des trajectoires
* Regroupement de sous-trajectoires similaires
* Extraction d’une **trajectoire représentative par cluster**

### 5️⃣ Visualisation sur carte

* Attribution de chaque trajectoire à un cluster TRACLUS via distance de Fréchet
* Affichage de **tous les trajets colorés selon leur cluster**
* Visualisation sur carte intéractive (Folium, OpenStreetMap)

---

## 🗺️ Résultats

* ST-DBSCAN : identifie des zones spatio-temporelles fréquentées
* TRACLUS : extrait des **routes typiques** et regroupe les trajets similaires
* Visualisation finale : **toutes les trajectoires réelles colorées selon leur cluster** sur une carte.




