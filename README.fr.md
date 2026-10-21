# Secure B2B Webhook Dispatcher

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-API-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Docker Compose](https://img.shields.io/badge/Docker%20Compose-supported-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/)

🇬🇧 [English](README.md) | 🇷🇺 [Русский](README.ru.md) | 🇩🇪 [Deutsch](README.de.md) | 🇫🇷 [Français](README.fr.md) | 🇨🇳 [简体中文](README.zh-CN.md)

Un service FastAPI qui reçoit et journalise des webhooks B2B, avec authentification par clé API, contrôles d’horodatage et de nonce contre les rejeux, ainsi qu’un endpoint distinct de génération de rapports PDF à partir de fichiers Excel.

Le dépôt comprend également un modèle de rapport HTML et une chaîne de génération PDF basée sur Pandas, Jinja2 et WeasyPrint. Ce README décrit le code tel qu’il existe actuellement et ne prétend ni que le service est prêt pour la production ni que des contrôles absents sont appliqués.

## Fonctionnalités

- Reçoit les événements sur `POST /api/v1/webhook/incoming`, valide leur contenu et enregistre les données d’audit dans SQLite.
- Exige l’en-tête `X-API-Key` pour le webhook et les endpoints de statistiques protégés.
- Vérifie par défaut les en-têtes anti-rejeu `X-Timestamp` et `X-Nonce`.
- Prend en charge l’en-tête HMAC-SHA256 `X-Hub-Signature-256`.
- Génère des rapports PDF à partir de fichiers Excel téléversés et renvoie le fichier au client.
- Fonctionne derrière Nginx avec la configuration Docker Compose fournie ; les routes API sont soumises à une limitation de débit par adresse IP.

## Architecture

```mermaid
flowchart LR
    WebhookClient["Webhook externe / Client"] -->|HTTP POST| Nginx["Nginx Reverse Proxy<br/>Limitation de débit API"]
    Nginx -->|/api/v1/webhook/incoming| WebhookAPI["Endpoint webhook FastAPI"]

    WebhookAPI --> APIKey["Vérification obligatoire de la clé API"]
    APIKey --> Replay["Contrôle horodatage + nonce"]
    Replay --> HMAC["Contrôle HMAC-SHA256 facultatif<br/>voir la note de sécurité"]
    HMAC --> Processor["Validation et traitement du webhook"]
    Processor --> SQLite[("SQLite<br/>Journal d’audit des webhooks")]

    ReportClient["Client de rapports"] -->|Envoi du fichier Excel| Nginx
    Nginx -->|/api/reports/generate| ReportAPI["Endpoint de rapports FastAPI"]
    ReportAPI --> Pandas["Pandas<br/>Lecture Excel et calcul des métriques"]
    Pandas --> Jinja["Jinja2<br/>Modèle HTML du rapport"]
    Jinja --> WeasyPrint["WeasyPrint<br/>Génération PDF"]
    WeasyPrint --> TempFile["Fichier PDF temporaire"]
    TempFile -->|Téléchargement FileResponse| ReportClient
```

L’endpoint PDF renvoie directement le fichier généré au client. L’implémentation actuelle ne téléverse **pas** les rapports vers S3 ou un autre stockage objet.

## Comportement de sécurité et limites actuelles

- **Clé API :** l’endpoint webhook et les endpoints de statistiques exigent l’en-tête `X-API-Key`.
- **Protection contre les rejeux :** l’endpoint webhook vérifie par défaut `X-Timestamp` et `X-Nonce`. Les horodatages de plus de cinq minutes sont rejetés. Le nonce doit comporter au moins 16 caractères et est conservé dans un cache en mémoire propre au processus. Ce cache n’est pas partagé entre processus et est vidé au redémarrage.
- **HMAC n’est pas actuellement appliqué en mode fail-closed :** une signature fournie est vérifiée, mais l’absence de signature est autorisée et une signature invalide est seulement journalisée, sans rejet de la requête. L’implémentation actuelle ne doit donc pas être présentée ni utilisée comme une authentification HMAC obligatoire.
- **Le rendu PDF peut bloquer la boucle événementielle :** les endpoints de rapports asynchrones appellent Pandas et WeasyPrint de manière synchrone. Ce travail coûteux en CPU et en E/S n’est **pas actuellement déporté avec `run_in_threadpool` ou une tâche en arrière-plan** ; il peut donc retarder les autres requêtes traitées par le même worker.
- **Aucun stockage objet :** les PDF sont créés dans des fichiers temporaires puis renvoyés dans une réponse HTTP de type fichier.

Ces limites doivent être corrigées et couvertes par des tests avant toute déclaration de disponibilité pour la production ou toute utilisation de HMAC comme frontière de sécurité.

## Démarrage rapide

### Docker Compose

```bash
git clone https://github.com/melaven/webhook-dispatcher.git
cd webhook-dispatcher
cp .env.example .env
# Définissez des valeurs uniques pour DISPATCHER_API_KEY et WEBHOOK_SECRET dans .env.
docker compose up --build
```

La configuration Compose publie Nginx sur les ports 80 et 443. L’API est accessible via le proxy. Pour le développement local, le service peut aussi être lancé directement :

```bash
python -m venv .venv
source .venv/bin/activate  # Windows : .venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

## Envoyer un webhook de test signé

L’exemple calcule le HMAC-SHA256 sur les **octets exacts du corps de la requête** et inclut la clé API ainsi que les en-têtes anti-rejeu requis. Définissez d’abord des identifiants locaux :

```bash
export DISPATCHER_API_KEY='replace-with-your-local-api-key'
export WEBHOOK_SECRET='replace-with-your-local-hmac-secret'

BODY='{"event_type":"lead.created","source":"demo","data":{"name":"Demo User","phone":"+12025550123","email":"demo@example.com"}}'
TIMESTAMP="$(date +%s)"
NONCE="$(python -c 'import secrets; print(secrets.token_hex(16))')"
SIGNATURE="$(printf '%s' "$BODY" | openssl dgst -sha256 -hmac "$WEBHOOK_SECRET" | awk '{print $NF}')"

curl --fail-with-body -X POST "http://localhost/api/v1/webhook/incoming" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $DISPATCHER_API_KEY" \
  -H "X-Timestamp: $TIMESTAMP" \
  -H "X-Nonce: $NONCE" \
  -H "X-Hub-Signature-256: sha256=$SIGNATURE" \
  --data-binary "$BODY"
```

> **Important :** une signature valide est acceptée, mais l’endpoint actuel ne rejette ni une signature HMAC absente ni une signature invalide. Cet exemple montre comment calculer et envoyer une signature ; il ne rend pas sa vérification obligatoire. Ne l’interprétez pas comme la preuve que les requêtes non signées ou altérées sont rejetées.

Utilisez un nonce différent pour chaque requête. La protection contre les rejeux repose sur un cache en mémoire propre au processus ; elle ne survit pas au redémarrage.

## Générer un rapport PDF

Envoyez un classeur `.xlsx` ou `.xls` de 10 Mo maximum et téléchargez le PDF généré :

```bash
curl --fail-with-body -X POST "http://localhost/api/reports/generate" \
  -H "X-API-Key: $DISPATCHER_API_KEY" \
  -F "excel_file=@./sample.xlsx" \
  -F "client_name=Demo Client" \
  --output report.pdf
```

L’endpoint lit le classeur avec Pandas, calcule les métriques, génère le HTML avec Jinja2, crée le PDF avec WeasyPrint et le renvoie sous forme de fichier. Le rendu s’exécute actuellement de façon synchrone dans l’endpoint asynchrone et peut bloquer la boucle événementielle du worker API concerné.

## Endpoints API

| Méthode | Endpoint | Authentification | Fonction |
|---|---|---|---|
| `POST` | `/api/v1/webhook/incoming` | Clé API ; en-têtes anti-rejeu requis par défaut ; HMAC actuellement facultatif | Valider et journaliser un événement entrant |
| `GET` | `/api/v1/stats` | Clé API | Consulter les statistiques des webhooks |
| `GET` | `/api/v1/security/replay-stats` | Clé API | Consulter les statistiques du cache anti-rejeu |
| `POST` | `/api/reports/generate` | Clé API | Générer un PDF à partir d’un fichier Excel |
| `GET` | `/api/reports/sample` | Clé API | Générer et télécharger un PDF d’exemple |
| `GET` | `/health` | Aucune | Vérification de l’état du service |
| `GET` | `/docs` | Aucune | Documentation interactive FastAPI |

## Stack technique

- **API :** Python, FastAPI, Pydantic
- **Persistance :** SQLAlchemy asynchrone avec SQLite pour l’audit des webhooks
- **Contrôles webhook :** validation de clé API, prise en charge HMAC-SHA256, contrôles d’horodatage et de nonce anti-rejeu
- **Rapports :** Pandas, Jinja2, WeasyPrint
- **Périmètre et packaging :** Nginx, Docker Compose

Redis figure dans la configuration Compose fournie, mais le cache de nonce actuel est local au processus. Ce README ne prétend pas que la protection contre les rejeux s’appuie sur Redis.

## Tests et documentation complémentaire

Lancez les tests automatisés depuis la racine du projet :

```bash
pytest -q
```

- [Guide de test](TESTING.md)
- [Guide de protection contre les rejeux](REPLAY_PROTECTION_GUIDE.md)
- [Licence](LICENSE)
