# tech-cloud-bp-pythoninbuild-buildpacks

Composite buildpack Rossel qui rend Python disponible **pendant la phase de build**
dans une image Java, sans aucun changement dans le code applicatif.

## Pourquoi

`paketo-buildpacks/cpython` n'écrit que `PYTHONPATH` dans `env.build` ; il ajoute
son répertoire `bin` au `PATH` via `exec.d`, que le lifecycle CNB n'exécute
qu'**avant le launch**, jamais pendant le build. Résultat : un build Java
(Gradle/Maven) qui shell-out vers `python3` échoue avec
`Cannot run program "python3"` sur les nouvelles stacks (post Heroku 26 /
resolute, où l'image de base n'embarque plus Python).

## Composition (composite, pattern tech-cloud-bp-php-buildpacks, api 0.8)

`buildpack.toml` (racine) déclare l'ordre :

1. `paketo-buildpacks/cpython` — résolu par id contre le builder (pas de `uri`,
   pas de `version` => latest embarqué dans le builder), pour que le layer CPython existe ;
2. `be.rossel.tech.pythoninbuild.path` (sous-répertoire `path/`, `uri = "./path"`) —
   écrit `env.build/PATH.prepend` + `PATH.delim` (et `env.launch/...`) pointant vers
   `/layers/paketo-buildpacks_cpython/cpython/bin`, ce qui rend `python3` visible
   par les buildpacks suivants **pendant la phase de build** (mécanisme CNB natif
   `env.build`, appliqué par le lifecycle).

## Packaging (buildpackage) — recommandé

Un composite fetché en **git** n'embarque pas ses membres : Northflank le clone
comme un seul buildpack et ne résout pas `paketo-buildpacks/cpython` (erreur
`paketo-buildpacks_cpython/buildpack.toml: no such file or directory`). Seuls les
**packages** (registre CNB ou `docker://`) embarquent composite + membres — c'est
pourquoi `urn:cnb:registry:paketo-buildpacks/python` fonctionne.

`package.toml` (pattern paketo-buildpacks/python) bundle le composite + cpython
+ le composant local `./path`. La dépendance cpython référence le tag **`latest`**
volontairement : la CI résout la version derrière `latest` au moment du publish
(`pack buildpack inspect docker://docker.io/paketobuildpacks/cpython:latest`) et
l'épingle dans `package.toml` + `buildpack.toml` avant le `pack buildpack
package` (pack exige un tag semver concret) — chaque publish embarque donc le
dernier cpython stable sans bump manuel. La version **runtime** de CPython reste
épinglée séparément via `BP_CPYTHON_VERSION` (posée par le transformer) :

```
pack buildpack package ghcr.io/groupe-rossel/tech-cloud-bp-pythoninbuild-buildpacks:1.0.0 --config package.toml --publish
```

(avec `pack buildpack package` sur pack ≥ 0.36 ; `pack buildpackage` avant. Nécessite
un daemon docker + un login registre, typiquement en CI.)

## Visibilité publique du package ghcr (requis pour Northflank)

Northflank fetche le locator `docker://ghcr.io/...` **anonymement** : le package doit
donc être **public**. Les packages ghcr sont privés par défaut.

La visibilité d'un package ne peut **plus être modifiée par l'API REST** : le
`PATCH /orgs/{org}/packages/{package_type}/{package_name}` a été retiré de l'API
actuelle (spec OpenAPI courant + doc REST `apiVersion=2026-03-10` : seuls
GET / DELETE / restore / versions existent sur ces paths) — tout token y obtient
**HTTP 404** (y compris les PAT classiques ; les tokens de GitHub App sont en plus
exclus via `enabledForGitHubApps: false`). Vérifié via context7 + spec OpenAPI.

=> **Action manuelle unique** : passer le package en public dans l'UI
(repo → Packages → `tech-cloud-bp-pythoninbuild-buildpacks` → Package settings →
Change visibility → Public). La visibilité **persiste entre les publishs**.

La CI (`buildpackage.yml`) émet un warning rappelant ce flip manuel, puis applique
un **gate fatal** à chaque publish : pull anonyme (ce que fait Northflank) via
`docker logout ghcr.io` + `docker manifest inspect ghcr.io/...:latest` et `:1.0.0`
sans login — le run échoue si le package n'est pas public.

## Utilisation

Un seul locator (le package), placé **avant** le buildpack java :

```
buildpackLocators:
  - "docker://ghcr.io/groupe-rossel/tech-cloud-bp-pythoninbuild-buildpacks:1.0.0"
  - "urn:cnb:registry:paketo-buildpacks/java"
```

Via le transformer Northflank : `stackOptions.withPython: true` sur un composant
`language: java` émet automatiquement ce locator (avant java) plus la variable de
build `BP_CPYTHON_VERSION`. Voir AB#80099.

## Fichiers

- `buildpack.toml` : composite `be.rossel.tech.pythoninbuild` (ordre cpython → path).
- `path/buildpack.toml` : composant `be.rossel.tech.pythoninbuild.path`.
- `path/bin/detect` : participe toujours (inclus via le composite).
- `path/bin/build` : crée la layer `pythoninbuild` marquée build+launch avec
  `env.build/PATH.prepend` / `env.launch/PATH.prepend` vers le bin du layer cpython.
