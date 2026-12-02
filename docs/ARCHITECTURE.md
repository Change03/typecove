# Architecture

Typecove is a Manifest V3 side panel with no build step, no runtime dependency and no server. This document explains how a document becomes code, and why the pieces are arranged this way.

## The pipeline

```
text ──► classify ──► infer / openapi ──► model IR ──► emitters ──► files
                              │                            │
                        (one parse)                  typescript, zod,
                                                     client+hooks, java, python
```

- `lib/generate.js` is the only entry point the UI uses: `generate(text, options, targets)`.
- A document is parsed **once** into a small type IR. Every emitter reads that IR, so a rename or a nullable type cannot drift between outputs.
- Emitters are pure functions returning strings; the panel never assembles code itself.

## Modules

| File | Responsibility |
| --- | --- |
| `util.js` | Case conversion, identifier/key quoting, JSON parsing with positions, string format detection. |
| `infer.js` | JSON sample → IR. Builds anonymous object shapes first, merges array elements, then names each shape once. Enum promotion, nullable normalisation, depth and cycle guards. |
| `openapi.js` | OpenAPI 3.x / Swagger 2.0 → the same IR plus endpoints. Local `$ref`, `allOf` (inlined), `oneOf`/`anyOf`, nullable (3.0 and 3.1), `additionalProperties`, parameters, request bodies, responses, base URL. |
| `emit-ts.js` | TypeScript interfaces/types, field casing, quoting, enums, dates, index signatures. |
| `emit-zod.js` | `z.object` + `z.infer`, dependency ordering, `z.lazy` for cycles, `z.ZodType<T>` annotation for recursive models, `.catchall`. |
| `emit-client.js` | Typed `fetch` client and TanStack Query v5 hooks (query keys, mutations, invalidation). |
| `emit-java.js` | Java 16 records and enums, Jackson `@JsonProperty` only where the wire name differs. |
| `emit-python.js` | Pydantic v2 `BaseModel`, aliases, `ConfigDict`, enums, `model_rebuild()` for cycles. |
| `license.js` | Gumroad licence verification, offline grace period, summaries. |
| `app.js` | Panel state: draft, options, target, licence, free/Pro gating, examples for locked targets. |
| `page-source.js` | Pure page-text normalisation and the function injected into the active tab. |
| `zip.js` | Store-only ZIP writer used by “.zip” (CRC32, UTF-8 names). |
| `storage.js` | `chrome.storage.local` adapter with an in-memory fallback. |

## Why anonymous shapes, then names

A naive JSON→type tool creates a model per object it meets, so `items[]` with three rows becomes `Item`, `Item2`, `Item3`. Typecove instead:

1. Builds an anonymous object node for every value, merging nodes across array elements (fields missing from one element become optional, types are widened).
2. Names each surviving shape once, after the merge, via `materialize()`.
3. Replaces the shape with `{ kind: 'ref', name }`.

That is why the model count stays small (a 300-row array yields one model) and why `z.lazy` is only needed for genuinely recursive OpenAPI schemas.

## Type IR

```js
{ kind: 'object', fields: [{ name, type, optional, description }], index?, empty? }
{ kind: 'array', element }
{ kind: 'string', format: 'date-time' | 'date' | 'uuid' | 'email' | null, samples }
{ kind: 'number', integer }
{ kind: 'boolean' } | { kind: 'null' } | { kind: 'unknown' }
{ kind: 'enum', values, base }
{ kind: 'literal', value }
{ kind: 'union', options }
{ kind: 'ref', name }
```

Models are `{ name, type, description }`; references are by name, so recursive and shared shapes need no special cases in emitters.

## Free / Pro gating

`app.allowedTargets()` returns `['typescript']` until a licence is verified. Only those targets are generated, so a locked target never holds the user's document in memory. Locked tabs show a real example generated from the bundled sample documents — the label says “example”, and the copy/save buttons are disabled.

The check itself is client-side (as it must be for an offline tool). It is a good-faith unlock, not a cryptographic one; the licence API call is the only network traffic the extension can make.

## Permissions

| Permission | Use |
| --- | --- |
| `storage` | draft, options, licence record |
| `sidePanel` | the product UI |
| `activeTab` + `scripting` | read the current tab only when **This page** is pressed |

No `<all_urls>`, no content scripts, no `tabs` permission: `chrome.tabs.query({active:true})` only needs to return the active tab's id, and `activeTab` grants access to that tab for the injected reader.

## Tests

`npm test` runs ~156 `node:test` cases:

- **Parsers** — JSON edge cases, OpenAPI 3.0/3.1/2.0, refs, allOf, cycles, external refs, YAML/HTML page failures.
- **Emitters** — exact output assertions per target and option.
- **State** — free/Pro gating, licence persistence and expiry, draft restore, locked examples never containing user data.
- **Syntax** — every generated TypeScript file from eight fixtures is compiled with `tsc --strict` against the real `zod` and `@tanstack/react-query` types; every `models.py` goes through `py_compile`; Java files are checked for one public type, balanced braces and package line; the browser ZIP writer round-trips through Python's `zipfile`.
- **Runtime** — generated Zod schemas are executed against the payload they came from, and the generated fetch client is executed against mock responses (URL, query, headers, body, 204, ApiError).
- **Distribution** — `npm run verify` checks archive layout, manifest values, permission minimality, image sizes and privacy copy.

## Packaging

- `scripts/package-cws.mjs` → `dist/typecove-cws-v1.0.0.zip`: `extension/` only, `manifest.json` at the root, no tests or docs.
- `scripts/package.mjs` → `dist/typecove-v1.0.0.zip`: the whole product under `typecove/` for Gumroad.
- `scripts/verify-dist.mjs` re-opens both archives with Python's `zipfile` and asserts their contents.
