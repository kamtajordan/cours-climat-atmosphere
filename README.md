# Cours climat et atmosphère

Livre Jupyter (Jupyter Book) de cours sur la physique de l'atmosphère, la sensibilité climatique, l'analyse de données climatiques et la modélisation du système Terre.

Basé sur le livre « Earth System Modelling » d'Adrian Tompkins (ICTP), dont une partie des notebooks vient du livre en ligne de Brian Rose. Adapté et complété pour CLIMATELAB.

## Organisation

| Élément | Contenu |
|---|---|
| `intro.md` | Page d'accueil du livre |
| `_toc.yml` | Table des matières : ordre des chapitres et des notebooks |
| `_config.yml` | Configuration du livre (titre, dépôt, options de build) |
| `chapitres/` | Pages d'introduction des chapitres (`content_*.md`) |
| `notebooks/1-thermodynamique/` | Rayonnement, équilibre radiatif, modèles d'équilibre énergétique, rétroactions |
| `notebooks/2-physique-atmosphere/` | Cours de physique de l'atmosphère : Stefan-Boltzmann, Wien, Planck, rayonnement (chapitre 5) |
| `notebooks/3-analyse-donnees/` | Analyse de données climatiques (CDA1 à CDA9) et modélisation (`mod_*`) |
| `notebooks/4-divers/` | Modèle stochastique, prévision d'ensemble, NAM, VECTRI |
| `notebooks/images/`, `notebooks/data/` | Images et fichiers NetCDF utilisés par les notebooks (chemins `../images/`, `../data/`) |
| `scripts/` | Scripts Python autonomes (dont l'application Streamlit sur la mousson) |
| `notes/` | Idées pour de futurs modules |
| `.binder/environment.yml` | Environnement conda du livre |
| `.github/workflows/deploy.yml` | Construction et publication automatiques sur GitHub Pages à chaque push sur `main` |

Les notebooks d'un même dossier partagent `../images/` et `../data/` : garder cette profondeur si on en ajoute ou en déplace.

## Environnement

```bash
conda env create -f .binder/environment.yml   # crée l'environnement « climate-analysis »
conda activate climate-analysis
pip install jupyter-book climlab
```

## Construire le livre

```bash
jupyter-book build .
# résultat : _build/html/index.html
```

Les notebooks ne sont pas réexécutés au build (`execute_notebooks: off`) : les sorties enregistrées dans les notebooks sont celles affichées.

## Application Streamlit

```bash
streamlit run scripts/streamlit_monsoon.py
```
