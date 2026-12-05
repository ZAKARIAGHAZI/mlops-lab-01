# MLOps Lab 01 - Customer Churn

Projet pédagogique MLOps pour entraîner, évaluer, enregistrer et servir un modèle de prédiction du churn client. Le pipeline utilise des données synthétiques, DVC, scikit-learn, FastAPI et GitHub Actions.

## Fonctionnalités

- Génération reproductible d'un jeu de données synthétique
- Nettoyage et validation des données
- Entraînement d'une régression logistique avec variables numériques mises à l'échelle et variables catégorielles encodées
- Sélection du seuil de décision sur le jeu de validation
- Évaluation sur un jeu de test jamais utilisé pour l'entraînement ou le tuning
- Quality gate basé sur le F1-score
- Registre local des modèles acceptés et mécanisme de rollback
- API FastAPI pour les prédictions
- Journalisation des prédictions et détection simple de data drift
- CI/CD GitHub Actions avec validation du code, exécution du pipeline et simulation de déploiement

## Pipeline MLOps

```text
Données synthétiques
        |
        v
Génération -> Préparation -> Entraînement -> Évaluation
                                               |
                                               v
                                    Quality gate F1
                                     /             \
                                Modèle refusé   Modèle accepté
                                                   |
                                                   v
                                           Registre local
                                                   |
                                                   v
                                             API /predict
                                                   |
                                                   v
                                      Journal + drift check
```

## Structure du projet

```text
.
|-- .github/workflows/mlops-ci-cd.yml
|-- data/
|   |-- raw.csv
|   |-- processed.csv
|   `-- splits/
|-- models/
|-- registry/
|-- reports/
|-- src/
|   |-- generate_data.py
|   |-- prepare_data.py
|   |-- train.py
|   |-- evaluate.py
|   |-- register.py
|   |-- rollback.py
|   |-- monitor_drift.py
|   |-- api.py
|   `-- pipeline_utils.py
|-- dvc.yaml
`-- dvc.lock
```

## Prérequis

- Python 3.10 ou supérieur recommandé
- Windows PowerShell
- Git

## Installation

Depuis la racine du projet :

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1

python -m pip install --upgrade pip
pip install dvc pandas numpy scikit-learn joblib fastapi uvicorn
```

Si l'exécution de scripts PowerShell est bloquée, activer temporairement l'environnement virtuel avec :

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

## Exécuter le pipeline avec DVC

Afficher le graphe des étapes :

```powershell
dvc dag
```

Exécuter les étapes DVC :

```powershell
dvc repro
```

Le pipeline exécute :

1. `src/generate_data.py` : création de `data/raw.csv`
2. `src/prepare_data.py` : création de `data/processed.csv`
3. `src/train.py` : création des splits, du candidat et des métadonnées

## Entraîner, évaluer et enregistrer

Le modèle candidat est entraîné puis évalué sur les données de test avant d'être soumis au quality gate :

```powershell
python src/train.py --version v1 --seed 42
python src/evaluate.py
python src/register.py --gate-f1 0.70
```

Le résultat crée ou met à jour les fichiers suivants :

- `models/candidate.joblib` : modèle candidat
- `models/churn_model_<run_id>.joblib` : copie versionnée après l'enregistrement
- `models/model.joblib` : alias du modèle actuellement actif
- `registry/candidate.json` : métadonnées du candidat
- `registry/metadata.json` : historique des versions
- `registry/current_model.txt` : nom du modèle actif
- `registry/current_model.json` : métadonnées du modèle actif
- `registry/train_stats.json` : statistiques utilisées pour le monitoring
- `reports/metrics.json` : métriques sur le jeu de test

Le gate accepte un modèle uniquement si son F1 dépasse le seuil configuré et est supérieur au baseline.

## API de prédiction

Démarrer l'API après avoir enregistré un modèle :

```powershell
uvicorn src.api:app --reload --host 0.0.0.0 --port 8000
```

Documentation interactive :

- Swagger UI : <http://localhost:8000/docs>
- ReDoc : <http://localhost:8000/redoc>

### Vérifier l'état du modèle

```powershell
Invoke-RestMethod -Uri "http://localhost:8000/health"
```

### Exemple de prédiction

```powershell
$body = @{
    tenure_months = 18
    num_complaints = 3
    avg_session_minutes = 22.5
    plan_type = "basic"
    region = "EU"
    request_id = "demo-001"
} | ConvertTo-Json

Invoke-RestMethod `
    -Method Post `
    -Uri "http://localhost:8000/predict" `
    -ContentType "application/json" `
    -Body $body
```

Champs attendus :

| Champ | Type | Contraintes |
|---|---|---|
| `tenure_months` | entier | entre 0 et 200 |
| `num_complaints` | entier | entre 0 et 50 |
| `avg_session_minutes` | nombre | entre 0 et 500 |
| `plan_type` | chaîne | `basic`, `premium`, etc. |
| `region` | chaîne | `NA`, `EU`, `AF`, `AS`, etc. |
| `request_id` | chaîne, optionnel | identifiant de corrélation |

La réponse contient la classe prédite, la probabilité de churn, la latence, la version du modèle et l'horodatage.

## Surveillance du drift

Chaque prédiction est enregistrée dans `logs/predictions.log`. Après plusieurs requêtes, lancer :

```powershell
python src/monitor_drift.py
```

Le script compare les moyennes des trois variables numériques observées en production aux statistiques d'entraînement à l'aide d'un score Z. Le seuil par défaut est `z >= 3`.

## Rollback

Revenir au modèle accepté précédant le modèle courant :

```powershell
python src/rollback.py
```

Activer explicitement une version acceptée :

```powershell
python src/rollback.py --target churn_model_<run_id>.joblib
```

Le rollback restaure également l'alias `model.joblib`, les métadonnées courantes et les statistiques de référence.

## CI/CD GitHub Actions

Le workflow `.github/workflows/mlops-ci-cd.yml` prend en charge Git Flow :

- CI rapide sur les pushes vers `main`, `develop`, `feature/**`, `release/**`, `hotfix/**` et les pull requests vers `main`/`develop`
- Vérification de la syntaxe Python
- Validation MLOps sur `develop`, `main`, `release/**` ou en workflow manuel
- Exécution de DVC et vérification du quality gate
- Publication des artefacts dans `models/`, `registry/` et `reports/`
- Simulation de déploiement en staging lors d'un push sur `main`

Variables GitHub nécessaires :

| Variable | Exemple | Usage |
|---|---|---|
| `PY_VERSION` | `3.11` | version Python utilisée par GitHub Actions |
| `F1_GATE_THRESHOLD` | `0.70` | seuil minimal du workflow |
| `APP_ENV` | `staging` | libellé de l'environnement de simulation |

Le seuil peut également être fourni directement au script d'enregistrement :

```powershell
python src/register.py --gate-f1 0.70
```