# @felixspriewald/tsconfig

```json
{ "extends": "@felixspriewald/tsconfig/base.json" }
```

`base.json` enthält nur Strenge und Sprachstand. `module`, `outDir`, `jsx` usw. setzt das Projekt.

## Node-Projekte

`base.json` bringt keine Laufzeit-Typen mit (`lib` ist nur `es2024`). Ohne sie meldet `tsc`
z. B. `Cannot find name 'console'`. In Node-Projekten deshalb:

```sh
pnpm add -D @types/node
```

```json
{
	"extends": "@felixspriewald/tsconfig/base.json",
	"compilerOptions": { "module": "nodenext", "types": ["node"] }
}
```

Probe.
