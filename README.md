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
épinglé + le composant local `./path` :

```
pack buildpack package ghcr.io/groupe-rossel/tech-cloud-bp-pythoninbuild-buildpacks:1.0.0 --config package.toml --publish
```

(avec `pack buildpack package` sur pack ≥ 0.36 ; `pack buildpackage` avant. Nécessite
un daemon docker + un login registre, typiquement en CI.)

## Visibilité publique du package ghcr (requis pour Northflank)

Northflank fetche le locator `docker://ghcr.io/...` **anonymement** : le package doit
donc être **public**. Les packages ghcr sont privés par défaut.

La CI (`buildpackage.yml`) passe le package en public après chaque publish via une
**GitHub App** (pas de PAT longue durée) :

1. Créer une GitHub App (ex. `pythoninbuild-ci`), **installée sur l'organisation
   `groupe-rossel`** — obligatoire car l'API de visibilité des packages passe par
   `/orgs/{org}/packages/...`, inaccessible (HTTP 404) à une app installée seulement
   sur un dépôt. Restreindre l'installation à « Only select repositories » → ce dépôt,
   avec la permission **organisation** `Packages: Read and write` et la permission
   **repository** `Metadata: Read`. La CI borne de toute façon le token à ce repo
   (`repositories:` dans `actions/create-github-app-token`).
2. Ajouter au repo les secrets `PYTHONINBUILD_APP_ID` et `PYTHONINBUILD_APP_PRIVATE_KEY`.
3. La CI minte un token éphémère (`actions/create-github-app-token@v2`) et fait
   `PATCH /orgs/groupe-rossel/packages/container/tech-cloud-bp-pythoninbuild-buildpacks`
   avec `visibility=public`, puis vérifie le pull anonyme (gate fatal).

Sans l'app configurée, un warning rappelle de passer le package en public une fois
manuellement (repo → Packages → Package settings → Change visibility → Public) ;
la visibilité persiste ensuite entre les publishs.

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
