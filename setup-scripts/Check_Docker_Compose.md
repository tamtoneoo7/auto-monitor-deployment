# Vérifications Docker Compose avant lancement

Ce document définit la procédure que l'agent doit suivre **avant** d'exécuter `docker compose up` ou toute autre commande de déploiement. L'objectif est de déboguer la configuration en amont pour éviter les échecs au lancement.

## Règle d'or

> Ne jamais lancer `docker compose up`, `docker compose start` ou `docker compose run` sans avoir d'abord validé la configuration avec les commandes ci-dessous.

## Étape 1 — Validation syntaxique rapide

```bash
docker compose config -q
```

- Mode silencieux : ne produit aucune sortie si la configuration est valide.
- Vérifier le **code de retour** : `0` = valide, `1` = erreur.
- Si la commande échoue, afficher l'erreur et corriger le fichier `docker-compose.yml` avant de continuer.
- C'est le premier filtre : rapide, il détecte les erreurs YAML, les clés invalides et les références manquantes (fichiers `.env`, services, volumes).

Pour inspecter le code de retour explicitement :

```bash
docker compose config -q && echo "CONFIG OK" || echo "CONFIG INVALIDE"
```

## Étape 2 — Rendu de la configuration résolue

```bash
docker compose config
```

- Affiche la configuration **finale** telle que Docker Compose la comprend : interpolation des variables `${VAR}`, fusion des fichiers multiples, valeurs par défaut appliquées.
- Lire attentivement la sortie et vérifier les points de la checklist ci-dessous.

### Checklist de lecture du rendu

| Élément | À vérifier |
|---|---|
| **Variables d'environnement** | Aucune variable non résolue ne doit rester sous la forme `${VAR}` ou vide alors qu'elle est requise. Vérifier que le fichier `.env` est bien chargé. |
| **Ports** | Mappings `hôte:conteneur` corrects, pas de conflit avec des ports déjà utilisés sur la machine (`ss -tlnp` ou `docker ps`). |
| **Volumes** | Les chemins hôtes existent ou sont des volumes nommés déclarés dans la section `volumes:`. Attention aux chemins relatifs. |
| **Images** | Tags explicites (éviter `latest` en production), noms d'images valides. |
| **Networks** | Les networks référencés par les services sont bien déclarés. |
| **depends_on / healthcheck** | Les dépendances entre services sont cohérentes ; les healthchecks pointent vers des commandes existantes dans l'image. |
| **Secrets / credentials** | Aucun mot de passe en clair ne devrait apparaître dans le rendu final si des secrets sont utilisés. |

## Étape 3 — Vérifications complémentaires

```bash
# Lister les services définis (sans les lancer)
docker compose config --services

# Lister les volumes déclarés
docker compose config --volumes

# Vérifier quelles variables d'environnement seront injectées
docker compose config --environment
```

Si le projet utilise plusieurs fichiers compose ou un profil, répéter les étapes avec les mêmes flags :

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml config -q
docker compose --profile monitoring config
```

## Procédure complète (ordre imposé)

1. `docker compose config -q` → code retour `0` obligatoire.
2. `docker compose config` → lecture du rendu + checklist du tableau.
3. `docker compose config --services` / `--volumes` / `--environment` → contrôles ciblés si doute.
4. Corriger le compose / `.env` et **recommencer à l'étape 1** après chaque modification.
5. Seulement ensuite : `docker compose up -d` (ou la commande de lancement prévue).

## Erreurs fréquentes détectées par `config`

- `yaml.scanner.ScannerError` → indentation ou syntaxe YAML cassée.
- `service "X" has neither an image nor a build context` → service incomplet.
- `undefined volume` / `undefined network` → référence non déclarée.
- Variable vide dans le rendu → `.env` manquant, mauvais `env_file`, ou faute de frappe dans le nom de variable.
- `port is already allocated` (au `up`, évitable) → vérifier les ports du rendu contre `docker ps` dès l'étape 2.
