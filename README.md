# Automatisation de sauvegardes NAS

Sauvegardes incrémentales automatisées de serveurs Linux vers un NAS avec Bash, rsync et cron.

## Objectifs

- Automatiser les sauvegardes.
- Ne transférer que les données modifiées.
- Garder une trace de chaque exécution.

## Fonctionnalités

| Fonction | Description |
|---|---|
| Sauvegarde incrémentale | Transfert avec rsync via SSH |
| Planification | Exécution automatique avec cron |
| Rotation | Gestion des anciennes archives |
| Journalisation | Suivi des exécutions et des erreurs |
| Intégrité | Vérification des données sauvegardées |

## Architecture

```mermaid
flowchart LR
    A[Serveurs Linux] -->|Bash + rsync via SSH| B[NAS]
    B --> C[Journaux d'intégrité]
```

## Technologies

Linux · Bash · rsync · SSH · cron · NAS

## Auteur

**Jean Marie Vianney**, DevOps / Administration systèmes Linux