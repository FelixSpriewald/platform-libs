# @felixspriewald/biome-config

```json
{ "extends": ["@felixspriewald/biome-config/biome"] }
```

Biome-Standards (Format + empfohlene Lint-Regeln, Imports sortieren). Abweichungen nur mit Grund.

## Repos mit Changesets

Biome formatiert auch Markdown und liest das schließende `---` im Frontmatter einer
Changeset-Datei als Überschriften-Unterstreichung. Danach kann Changesets die Datei nicht mehr
lesen. Deshalb `.changeset/` ausnehmen:

```json
{ "files": { "includes": ["**", "!.changeset/**"] } }
```
