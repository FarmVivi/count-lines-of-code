---
name: release
description: Préparer ou publier une release de FarmVivi/count-lines-of-code, choisir le tag SemVer, rédiger les notes et vérifier l’image versionnée sur Docker Hub.
---

# Release GitHub et Docker Hub

1. Vérifier la branche par défaut, le SHA distant à livrer, les tags et les releases GitHub, brouillons inclus. Utiliser la dernière release stable comme base du diff. Choisir un patch pour la maintenance, une mineure pour un ajout compatible ou une majeure pour une rupture.
2. Examiner le diff jusqu’au SHA cible. Rédiger les notes en anglais avec les changements visibles, les éventuelles actions utilisateur et le lien de comparaison GitHub. Réutiliser un brouillon correspondant à la version et actualiser ses notes si nécessaire.
3. Vérifier le résultat de la CI pour le SHA cible. En cas de publication demandée, pousser le tag `vX.Y.Z` sur ce SHA. Si le tag existe, vérifier sa cible et réutiliser l’exécution correspondante. Un tag sur un autre SHA demande une décision du mainteneur.
4. Suivre `Docker Image CI` dans GitHub Actions pour le tag jusqu’à la fin du build et du push. Vérifier sur [Docker Hub](https://hub.docker.com/r/farmvivi/count-lines-of-code/tags) la présence de `X.Y.Z` et, pour la nouvelle version stable la plus récente, vérifier que `latest` pointe sur le même digest. L’image `main` est publiée par une exécution distincte.
5. Publier la release GitHub une fois l’image vérifiée. Confirmer le tag et l’état publié, puis transmettre les liens de la release, de la CI et de l’image. Pour une demande de préparation seule, s’arrêter aux contrôles et aux notes, ou au brouillon GitHub si demandé.
