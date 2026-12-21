# @felixspriewald/tsconfig

```json
{ "extends": "@felixspriewald/tsconfig/base.json" }
```

`base.json` enthält nur Strenge und Sprachstand. `module`, `outDir`, `jsx` usw. setzt das Projekt.

| Datei        | Für                                                     | Braucht im Projekt               |
| ------------ | ------------------------------------------------------- | -------------------------------- |
| `base.json`  | Strenge und Sprachstand, sonst nichts                   | –                                |
| `node.json`  | Backend, von Node 26 direkt ausgeführt (Type Stripping) | `@types/node`; Importe mit `.ts` |
| `react.json` | Browser-Code, von Vite gebaut                           | `vite` (für `vite/client`)       |

```json
{ "extends": "@felixspriewald/tsconfig/node.json", "include": ["src/server"] }
```
