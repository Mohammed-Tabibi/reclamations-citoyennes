# Réclamations citoyennes

Plateforme qui permet aux citoyens de signaler un problème (route abîmée, éclairage en panne, déchets, fuite d'eau) depuis leur téléphone, et aux agents municipaux de le traiter depuis un back-office web.

## Structure du dépôt

| Dossier | Contenu | Responsable |
|---|---|---|
| `backend/user-service` | Comptes, authentification, agents, départements (Spring Boot, port 8081) | Mohammed |
| `backend/reclamation-service` | Réclamations, workflow, photos, statistiques (Spring Boot, port 8082) | Ilyass |
| `web` | Back-office pour les agents et les admins (Angular) | Mohammed |
| `mobile` | Application citoyenne (React Native, Expo) | Ilyass |
| `infra` | Docker Compose, puis Helm et Kubernetes | Les deux |
| `docs` | Contrat d'API, MCD, format du JWT | Les deux |

## Démarrer

1. Cloner le dépôt.
2. Copier `.env.example` vers `.env`, puis remplir les valeurs vides.
3. Le lancement avec Docker Compose arrive avec le ticket SCRUM-17.

## Règles de travail

- Ne jamais pousser directement sur `main`.
- Une branche par ticket : `feature/SCRUM-18-base-user-service`.
- Un message de commit commence par le ticket : `SCRUM-18 Ajouter les entités User et Role`.
- Chaque Pull Request est relue par l'autre avant le merge.
- Aucun mot de passe ni clé API dans Git : ils vont dans `.env`, qui est ignoré.

## Liens

- Tableau Jira : https://mohammedtabibi.atlassian.net/jira/software/projects/SCRUM/boards/1
