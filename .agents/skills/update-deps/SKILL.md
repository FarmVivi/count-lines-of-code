---
name: update-deps
description: Examiner ou préparer une mise à jour d’Alpine, des paquets APK ou des actions GitHub de count-lines-of-code, y compris une PR Dependabot.
---

# Mises à jour de dépendances

- Repérer les versions dans `Dockerfile` et `.github/workflows/docker-image-ci.yml`. Dependabot suit les images Docker et les actions GitHub dans `.github/dependabot.yml`. Examiner les PR ouvertes avant de préparer un bump concurrent.
- Lire les notes amont sur la plage de versions et vérifier les changements applicables. Pour Alpine, vérifier que Bash, Git et cloc restent disponibles et que l’entrée du conteneur fonctionne. Pour une action GitHub, vérifier les entrées réellement utilisées, les exigences du runner et les changements éventuels sur les tags ou le push Docker Hub.
- Suivre les contrôles d’`AGENTS.md`. Une PR exerce le build, tandis que le push au registre s’exécute sur `main` ou un tag de version. Rapporter les vérifications réellement effectuées.
