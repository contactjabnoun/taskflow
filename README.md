# TaskFlow
# TaskFlow
Gestionnaire de tâches en ligne de commande, écrit en Python.
Projet du cours DevOps, Chapitre 2 (Git et GitHub).
## Installation
git clone git@github.com:A/taskflow.git
cd taskflow
python -m venv .venv
source .venv/bin/activate # Windows : .venv\Scripts\activate
pip install -r requirements.txt
## Utilisation
python -m taskflow.cli add "Réviser Git" --priority haute
python -m taskflow.cli list [--pending]
python -m taskflow.cli done <id>
python -m taskflow.cli delete <id>
python -m taskflow.cli search <mot>
python -m taskflow.cli stats
## Tests
python -m pytest
## Équipe
- A : mainteneur (done, delete)
- B : contributeur (search)
- C : contributeur (stats)