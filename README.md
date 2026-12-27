# RAG Scholar · Assistant de révision sur PDF

[English](README.en.md) · [Installation](#installation) · [Architecture et API](rag-learning-assistant/README.md) · [Exemple de quiz](rag-learning-assistant/docs/images/quiz-mode.png) · [Indexation](rag-learning-assistant/docs/images/pdf-indexing.png)

RAG Scholar répond aux questions d’un étudiant à partir de ses supports de cours et **cite les pages utilisées**. L’étudiant peut ainsi vérifier chaque explication dans le PDF d’origine, demander un résumé ou s’entraîner avec un quiz de cinq questions.

FastAPI expose l’application. Ollama exécute localement les modèles de langage et de représentation vectorielle. ChromaDB retrouve les passages pertinents dans les documents importés.

![Réponse de RAG Scholar à une question sur le RAG avec références aux pages des cours](rag-learning-assistant/docs/images/rag-answer.png)

## Vérifier une réponse

1. Importer un PDF contenant du texte exploitable et attendre la fin de l’indexation.
2. Repérer une définition dans le document et demander à l’assistant d’expliquer la notion en deux phrases.
3. Ouvrir la page citée et comparer chaque affirmation avec le texte du cours.
4. Passer en mode quiz et demander cinq questions sur le même sujet.

Les références indiquent les passages retrouvés. Le modèle peut interpréter un extrait de façon incorrecte. Une page numérisée sans couche de texte nécessite une reconnaissance optique de caractères avant l’importation.

## Parcours d’une question dans le code

| Étape | Module | Fonctionnement |
| --- | --- | --- |
| Lecture | [Traitement PDF](rag-learning-assistant/backend/core/pdf_processor.py) | PyMuPDF extrait le texte page par page. Les fragments conservent le nom du fichier et le numéro de page. |
| Orientation | [Routage](rag-learning-assistant/backend/agents/router.py) | Des règles identifient les demandes courantes. Un modèle de langage intervient si l’intention est ambiguë. |
| Recherche | [Index vectoriel](rag-learning-assistant/backend/core/vector_store.py) | La recherche par similarité classe les extraits indexés à partir de leurs représentations vectorielles. |
| Génération | [Agent RAG](rag-learning-assistant/backend/agents/rag_agent.py) | L’agent rassemble les extraits, produit une réponse, un résumé ou un quiz et joint les références. |
| API | [Application FastAPI](rag-learning-assistant/backend/main.py) | L’API gère les imports, les conversations, la mémoire des échanges et le suivi de l’état du service. |

La [configuration par défaut](rag-learning-assistant/backend/config.py) découpe le texte en fragments de 512 mots avec un chevauchement de 64 mots et sélectionne cinq passages par question.

## Installation

Installer Python 3.11, Git et Ollama. Démarrer l’application Ollama ou exécuter `ollama serve` dans un autre terminal si le service est arrêté.

```bash
git clone https://github.com/MedByteSystems/Rag-learning-assistant.git
cd Rag-learning-assistant/rag-learning-assistant
python -m venv .venv
```

Activer l’environnement avec `.\.venv\Scripts\Activate.ps1` dans PowerShell ou `source .venv/bin/activate` sous Linux ou macOS. Depuis le même dossier, exécuter les commandes suivantes.

```bash
python -m pip install -r requirements.txt
ollama pull llama3.2:3b
ollama pull nomic-embed-text
python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000
```

Ouvrir [l’interface](http://127.0.0.1:8000), vérifier [l’état du service](http://127.0.0.1:8000/health) ou consulter [la documentation interactive de l’API](http://127.0.0.1:8000/docs). Le téléchargement des modèles nécessite une connexion Internet. Les PDF importés et l’index vectoriel restent sur la machine locale.

[Documentation technique](rag-learning-assistant/README.md) · [Aperçu de l’interface](rag-learning-assistant/docs/images/ui_overview.png)
