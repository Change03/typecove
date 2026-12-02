# Privacy policy — Typecove

_Last updated: 2026-12-03_

Typecove is a Chrome extension that converts JSON and OpenAPI documents into typed code. It is built so that the documents you paste never leave your computer.

## What Typecove does with your data

- **Your documents** — JSON, OpenAPI, JSON Schema, code you paste or load from a page — are processed in the side panel on your device. They are not uploaded, logged, or sent to any server we operate. We operate no server at all.
- **Drafts** — the text you last pasted, your options and your licence record are stored in `chrome.storage.local` on your machine, so the panel can restore your work. Nothing is synced to your Google account. **Settings → Clear saved draft** removes the text; uninstalling the extension removes all of it.
- **Licence keys** — when you press **Activate**, the key you typed is sent once to Gumroad's licence API (`https://api.gumroad.com/v2/licenses/verify`) to confirm the purchase. Gumroad returns the buyer e-mail and variant; we store only the key, the verification time, and the e-mail if Gumroad returns one. No document content is included.
- **Pages you read** — the **This page** button reads the text of the tab you opened the panel from, using Chrome's `activeTab` + `scripting` permissions that are granted at that moment. It does not read other tabs, your history, or pages you did not explicitly read. When that page is rendered HTML (a Swagger UI page), the panel asks the same site for its API description at the usual addresses (`/v3/api-docs`, `/openapi.json`, and so on), so it can read the spec you are already looking at. The read text is handled exactly like pasted text.
- **No analytics, no tracking, no ads.** The extension contains no analytics SDK and no remote code.

## What we collect

Nothing. We do not collect, sell, share, or transfer personal information. The Chrome Web Store's Limited Use requirements apply: data is used only to provide the feature you asked for.

## Permissions and why each exists

| Permission | Why |
| --- | --- |
| `storage` | Keep your draft, options and licence state on your device. |
| `sidePanel` | Show the generator in Chrome's side panel. |
| `activeTab` | Read the page you are looking at only after you press **This page**. |
| `scripting` | Inject the small reader into that one tab when you press the button. |
| `https://api.gumroad.com/*` | The single licence verification request. |

There are no host permissions for any other site and no always-on content scripts.

## Data retention and removal

Drafts and licence state stay in `chrome.storage.local` until you clear them or uninstall the extension. Gumroad keeps purchase records under its own privacy policy for tax and accounting reasons; we cannot delete those from the extension.

## Children

Typecove is a developer tool and is not directed at children under 13.

## Changes

If this policy changes, the date above changes and the new version ships with the next extension release.

## Contact

황민창 · hwmich0305@gmail.com · https://github.com/Change03/typecove
