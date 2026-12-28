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

## Utilisation

Un seul locator, placé **avant** le buildpack java :

```
buildpackLocators:
  - "https://github.com/groupe-rossel/tech-cloud-bp-pythoninbuild-buildpacks.git"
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
