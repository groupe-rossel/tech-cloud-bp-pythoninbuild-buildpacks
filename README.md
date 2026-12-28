# tech-cloud-bp-pythoninbuild-buildpacks

Buildpack Rossel qui rend les binaires CPython de `paketo-buildpacks/cpython`
disponibles sur le `PATH` **pendant la phase de build** (et au launch), sans
aucun changement dans le code applicatif.

## Pourquoi

`paketo-buildpacks/cpython` n'écrit que `PYTHONPATH` dans `env.build` ; il ajoute
son répertoire `bin` au `PATH` via `exec.d`, que le lifecycle CNB n'exécute
qu'**avant le launch**, jamais pendant le build. Résultat : un build Java
(Gradle/Maven) qui shell-out vers `python3` échoue avec
`Cannot run program "python3"` sur les nouvelles stacks (post Heroku 26 /
resolute, où l'image de base n'embarque plus Python).

Ce buildpack écrit `env.build/PATH.prepend` (mécanisme CNB natif) pointant vers
le layer cpython, ce qui rend `python3` visible par les buildpacks suivants
pendant la phase de build.

## Utilisation — locators plats (pas de composite)

Northflank résout les `urn:cnb:registry:` uniquement comme locators de haut
niveau, pas à l'intérieur d'un composite. Le transformer émet donc à plat, dans
cet ordre :

```
buildpackLocators:
  - "urn:cnb:registry:paketo-buildpacks/cpython"
  - "https://github.com/groupe-rossel/tech-cloud-bp-pythoninbuild-buildpacks.git"
  - "urn:cnb:registry:paketo-buildpacks/java"
```

(cpython d'abord pour que son layer existe, ce buildpack ensuite, puis java/gradle.)

Via le transformer Northflank : `stackOptions.withPython: true` sur un composant
`language: java` émet automatiquement ces locators (avant java) plus la variable
de build `BP_CPYTHON_VERSION`. Voir AB#80099.

## Fichiers

- `buildpack.toml` : composant `be.rossel.tech.pythoninbuild`.
- `bin/detect` : participe toujours (inclus explicitement via les locators).
- `bin/build` : crée la layer `pythoninbuild` marquée build+launch avec
  `env.build/PATH.prepend` / `env.launch/PATH.prepend` vers
  `/layers/paketo-buildpacks_cpython/cpython/bin`.
