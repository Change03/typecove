# Typecove

**Paste JSON or an OpenAPI document. Get typed code.**

Typecove is a Chrome side panel that turns API payloads into the code you would otherwise write by hand: TypeScript interfaces, Zod schemas, a typed `fetch` client with TanStack Query v5 hooks, Java records and Pydantic v2 models.

Everything runs on your machine. There is no account, no server and no telemetry; the only network request the extension can make is a licence check against Gumroad.

- **Free core** — JSON or a Swagger/OpenAPI page → TypeScript `interface` / `type`, nested models, optional and union inference, `Date` and enum detection, camelCase / PascalCase, copy and `.ts` download.
- **Pro** (one-time \$29 Personal / \$79 Team — [get it on Gumroad](https://hwmich5.gumroad.com/l/typecove)) — Zod (`z.object` + `z.infer`), TanStack Query hooks with a typed fetch client, whole-OpenAPI endpoint batches, Java records/enums and Pydantic v2 models.

## Why this one

Most JSON→TypeScript extensions stop at one file of interfaces and are free tools with no maintenance. Typecove goes the next step: the same parsed model feeds every target, so a request body that becomes `OrderInput` in TypeScript becomes `OrderInput` in Zod, in the client, and in Pydantic. OpenAPI documents are read whole — `$ref`, `allOf`, `oneOf`, nullable, `additionalProperties`, recursive schemas — and turn into a client and hooks you can drop into a React app.

- No `<all_urls>`. The extension asks for `activeTab`, `scripting`, `sidePanel` and `storage`; it reads a page only when you press **This page**.
- No cloud parsing. Your payload never leaves the browser.
- Generated code is TypeScript-strict clean: the test suite compiles every emitter's output with `tsc --strict` against real `zod` and `@tanstack/react-query` types.

## Install (developer build)

1. `npm install` (only for the test suite; the extension itself has no runtime dependencies).
2. Open `chrome://extensions`, turn on **Developer mode**, choose **Load unpacked**, and pick `extension/`.
3. Click the Typecove icon (or press `Alt+Shift+T`) to open the side panel.

## Use

1. Paste a JSON response, or open a JSON / Swagger UI page and press **This page**.
2. Check the detected chip: `JSON · 7 models` or `OpenAPI 3.0.3 · 5 endpoints`.
3. Pick a target: **TypeScript**, **Zod**, **Query**, **Java** or **Pydantic**.
4. **Copy**, **Save** one file, or **.zip** the whole set.

Options: root name, field casing, `interface` vs `type`, Java package, date detection, enum detection, and “null means optional”.

## Repo layout

This repository is the public showcase: the documentation, the privacy policy and the store artwork. The working source tree (`extension/`, `tests/`, `scripts/`) lives in the paid Gumroad package and is not published here.

```
README.md             what Typecove is and how it is used
docs/ARCHITECTURE.md  how a document becomes code (modules and pipeline)
PRIVACY.md            exactly what the extension does with your data
LICENSE               MIT, for the source shipped in the paid package
screenshots/cws/      1280×800 gallery slides, 440×280 tile, Gumroad cover
```

## Develop

```bash
npm install
npm test          # 156 tests: parsers, emitters, licence, panel state, tsc, py_compile, live client
npm run build     # dist/typecove-cws-v1.0.0.zip + dist/typecove-v1.0.0.zip
npm run verify    # archive layout, manifest, permissions, images
npm run images    # icons + store screenshots
```

## Publishing

1. Create the Gumroad product and copy its id from **Advanced** into `extension/lib/config.js` (`GUMROAD_PRODUCT_ID`). Until then licence verification answers “misconfigured” and sends nothing.
2. `npm run build && npm run verify`.
3. Upload `dist/typecove-cws-v1.0.0.zip` to the Chrome Web Store and the contents of `dist/typecove-v1.0.0.zip` to Gumroad.
4. The listing copy is in `store-listing.md` and `gumroad-listing.md`.

## Licence

MIT for the source in this repository. The [Gumroad package](https://hwmich5.gumroad.com/l/typecove) adds the compiled extension and the right to use Pro features; see `gumroad-listing.md` there.

Support: hwmich0305@gmail.com
