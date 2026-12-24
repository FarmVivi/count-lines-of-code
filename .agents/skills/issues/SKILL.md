---
name: issues
description: Gérer les issues et le backlog GitHub de FarmVivi/count-lines-of-code pour recenser, créer, prioriser, mettre à jour ou clôturer des tickets.
---

# Issues GitHub

- Chercher les tickets ouverts et fermés et vérifier le code et les PR liées avant de créer ou de modifier une issue. Avec `gh`, cibler `-R FarmVivi/count-lines-of-code`.
- Donner un titre centré sur le besoin. Pour un bug, préciser la commande ou l’image utilisée, les étapes de reproduction, le résultat observé et le résultat attendu. Pour une évolution, décrire le besoin et ajouter un critère d’acceptation vérifiable.
- Utiliser les labels existants pertinents, consultables avec `gh label list`. Si une estimation ou une priorité est demandée, l’indiquer dans le ticket selon les conventions en place.
- Relier les PR et issues concernées. Cocher uniquement les éléments vérifiés. À la clôture, indiquer ce qui résout le ticket et comment cela a été vérifié. Utiliser `Fixes #N` dans une PR lorsqu’elle résout entièrement le ticket.
- Préparer les corps multilignes dans un fichier et utiliser `--body-file` avec `gh issue create` ou `gh issue edit`.
