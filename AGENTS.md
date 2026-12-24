# Count Lines of Code

Ce dépôt publie l’image Docker `farmvivi/count-lines-of-code`. Le `Dockerfile` installe Bash, Git et cloc sur Alpine. Le point d’entrée `script.bash` clone le dépôt Git fourni en argument et en compte les lignes.

## Vérification

- Syntaxe du script avec `bash -n script.bash`.
- Pour un changement d’image ou de script, construire avec `docker build -t count-lines-of-code:local .`, puis lancer `docker run --rm count-lines-of-code:local <url-depot-test>` sur un petit dépôt Git accessible avec un résultat attendu.
- Si le moteur local est indisponible, vérifier le build dans `.github/workflows/docker-image-ci.yml` pour le SHA concerné et préciser si le script a été exécuté.

## Skills

- [issues](.agents/skills/issues/SKILL.md) pour le backlog GitHub.
- [release](.agents/skills/release/SKILL.md) pour les tags GitHub et la publication Docker Hub.
- [update-deps](.agents/skills/update-deps/SKILL.md) pour Alpine, les paquets et les actions GitHub.

Corriger ces instructions quand le dépôt ou une vérification contredit un point. N’ajouter que des faits vérifiés et utiles aux prochaines interventions.
