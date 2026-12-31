# Workflows partagés de NerionMC

Les plugins appellent ces workflows avec `@main` : une correction fusionnée ici s'applique aussitôt à tous. Ce dépôt est public, ne rien y mettre de confidentiel.

| Workflow | Rôle |
|---|---|
| [`ci.yml`](.github/workflows/ci.yml) | Compilation, tests, style, recherche de secrets (Gitleaks), fusion des outils mis à jour par Dependabot |
| [`pr-title.yml`](.github/workflows/pr-title.yml) | Titre de PR au format Conventional Commits |
| [`release.yml`](.github/workflows/release.yml) | Version, tag et release GitHub à chaque fusion dans `main` |
| [`revue.yml`](.github/workflows/revue.yml) | Relecture de la PR par Claude, à titre d'avis |
| [`controle.yml`](.github/workflows/controle.yml) | Vérifie les workflows de ce dépôt (actionlint) |

## Dans un plugin

Le dépôt fournit `mvnw`, `.java-version`, `.releaserc.json` et un jar `target/<nom du dépôt>-*.jar`. Copier les fichiers de `.github/` d'un plugin existant suffit : ils ne contiennent que les déclencheurs et les droits.

## Revue par Claude

Elle utilise l'abonnement Claude de la personne qui a créé le jeton, et ses limites. Le modèle est Haiku, le plus léger, pour peu entamer ces limites (`--model` dans `revue.yml`). Pour ne jamais rien payer en plus, laisser les crédits d'utilisation désactivés dans [les réglages Claude](https://claude.ai/settings/usage).

1. `claude setup-token` donne un jeton valable un an.
2. L'enregistrer dans chaque dépôt : `gh secret set CLAUDE_CODE_OAUTH_TOKEN -R NerionMC/<dépôt>`.

La revue part à l'ouverture d'une PR, à sa réouverture et à la sortie du mode brouillon, pas à chaque commit. Pour en demander une autre, fermer puis rouvrir la PR. Sans jeton, elle est sautée sans bloquer.

## Dependabot

- Groupe `outils` (Maven, Checkstyle, JUnit) : fusionné seul quand la CI est verte.
- Groupe `bibliotheques` : une PR par mois, à fusionner à la main.
- Paper, Velocity et Netty suivent la version installée sur le réseau : à changer à la main.
