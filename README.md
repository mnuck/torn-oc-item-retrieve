# Torn OC Item Retrieve Highlighter

Tampermonkey userscript for [Torn City](https://www.torn.com) that highlights faction armory items safe to retrieve after an organized crime completes, as well as items needed by members for active planning OCs.

## The Problem

Faction members borrow items from the armory for organized crimes. After an OC finishes, there's no visual cue that the item can be retrieved and loaned to someone else—or which available items are currently needed by members in planning OCs.

## What It Does

- **Retrieve highlighting**: Adds a green glow to the **Retrieve** link on loaned OC items held by members who don't currently need them for an active planning OC.
- **Loan highlighting**: Adds a green glow and tooltip to the **Loan** button on available OC items needed by faction members, and pre-selects/highlights needy members when loaning.
- **Missing & off-tab cues**: Surfaces a banner for needed OC items that are missing from the armory, loaned out across all copies, or located on another armory tab (e.g. Drugs, Armor).

## Installation

1. Install the [Tampermonkey](https://www.tampermonkey.net/) browser extension
2. Install from the [raw script URL](https://github.com/mnuck/torn-oc-item-retrieve/raw/refs/heads/main/oc-item-retrieve.user.js) (auto-updates via `@updateURL`), or create a new userscript and paste the contents of `oc-item-retrieve.user.js`
3. Visit your faction's **Planning Crimes** tab once so the script can read active OC item needs
4. Open your faction **Armory** to see the highlights

## How It Works

No API key is required. When you visit the faction **Planning Crimes** tab, the script reads the active planning crimes on the page and caches member item needs locally in Tampermonkey storage (`ocScrapedData`). Revisit the Planning Crimes tab whenever you want to refresh the cache.

## Debugging

Open the browser console — the script logs with the `🔵 OC Retrieve:` prefix. Use `window.OCItemRetrieve` for manual inspection (`debug = true`, `inspectAll()`, `inspectRow(0)`, `rescan()`, `refresh()`, `hardReset()`).
