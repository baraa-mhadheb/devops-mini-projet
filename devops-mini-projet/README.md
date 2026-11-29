# Mini-Projet DevOps : Conteneurisation d'une Application Web avec Docker Compose

## Architecture
- **Frontend** : HTML5 / CSS3 / JavaScript servi via Nginx (`port 8080`)
- **Backend** : API REST Node.js / Express (`port 5000`)
- **Base de données** : MongoDB (`port 27017`) avec volume persistant (`mongo_data`)

## Démarrage rapide (dans WSL2 Ubuntu)
```bash
docker compose up -d --build
```
Accès à l'application : `http://localhost:8080`
