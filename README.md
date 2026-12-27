# RAG Scholar · Assistant de révision sur PDF

[English](README.en.md) · [Illustration du quiz](rag-learning-assistant/docs/images/quiz-mode.png) · [Installation](#installation)

## Comment retrouver l’explication exacte d’un cours ?

À la veille d’un examen, un étudiant se souvient d’un schéma sur la recherche documentaire, mais ignore dans quel chapitre il se trouve. Il cherche le mot « recherche » dans plusieurs PDF et obtient des dizaines de résultats. L’un des supports parle de « similarité » et un autre emploie le terme anglais *retrieval*.

L’étudiant doit encore distinguer la définition du cours d’une explication générale trouvée ailleurs. **Comment poser une question avec ses propres mots, retrouver le passage qui justifie la réponse et vérifier qu’on l’a compris ?**

## De la question à la révision

RAG Scholar permet d’interroger des supports de cours locaux. Il recherche d’abord des passages proches de la question, puis les transmet à un modèle de langage qui rédige une explication. Cette méthode s’appelle la génération augmentée par recherche documentaire, ou **RAG**.

Voici un parcours à essayer avec un cours qui traite du RAG. Les formulations ci-dessous sont des exemples de demandes.

| Besoin | Demande de l’étudiant | Vérification possible |
| --- | --- | --- |
| Comprendre | « Pourquoi chercher des passages avant de produire une réponse ? » | Comparer l’explication aux références du PDF. |
| Synthétiser | « Résume les étapes du RAG en distinguant l’indexation et la recherche. » | Vérifier que le résumé couvre les deux phases et identifier les points omis. |
| S’entraîner | « Prépare un QCM de cinq questions sur la recherche vectorielle. » | Répondre au [quiz](rag-learning-assistant/docs/images/quiz-mode.png), puis revenir au cours pour vérifier les corrections. |

![Réponse de RAG Scholar à une question sur le RAG avec références aux pages des cours](rag-learning-assistant/docs/images/rag-answer.png)

## Deux moments clés du traitement

**À l’importation**, l’application extrait le texte du PDF et le découpe en passages qui se chevauchent. Chaque passage reçoit une représentation numérique de son sens, appelée vecteur. L’index local associe ce vecteur à son texte, au nom du fichier et à la page où il commence. [Voir l’indexation](rag-learning-assistant/docs/images/pdf-indexing.png).

**À la question**, le système distingue une demande liée au cours d’une conversation générale. En mode documentaire, il représente la question dans le même espace numérique, retrouve les passages les plus proches et les fournit au modèle. La réponse présente des références regroupées par fichier et par page. Le dialogue peut ensuite se poursuivre avec une question complémentaire.

Ollama exécute localement deux modèles aux rôles distincts. `nomic-embed-text` produit les vecteurs utilisés par ChromaDB. `llama3.2:3b` rédige le texte à partir des extraits sélectionnés.

## Comment juger la qualité d’une réponse ?

1. **Choisir une page témoin.** Repérer une définition dans un PDF contenant du texte, puis importer ce document.
2. **Reformuler.** Poser la question sans reprendre exactement les termes de la définition. Vérifier si la bonne référence apparaît.
3. **Examiner le passage.** Comparer les affirmations à la page indiquée et, si nécessaire, à la suivante. Un extrait peut traverser deux pages et le système référence sa page de départ.
4. **Tester une limite.** Poser une question dont la réponse est absente du cours. Examiner si le modèle signale le manque d’information ou propose une affirmation sans preuve.

Une page citée indique ce que le moteur a retrouvé. Elle ne garantit pas que chaque phrase est correcte. Le résumé dépend des passages sélectionnés et peut omettre des chapitres. Un PDF composé uniquement d’images doit être converti en texte par reconnaissance optique avant l’importation.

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