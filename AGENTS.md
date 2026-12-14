# Torn OC Item Retrieve Highlighter

## Architecture

Single-file Tampermonkey userscript. No build step, no dependencies.

- `oc-item-retrieve.user.js` — the entire extension (`@match https://www.torn.com/factions.php*`)

## Key Concepts

- **OC_ITEMS**: Hard-coded `Map<itemId, name>` of items used in organized crimes, also extended dynamically at runtime from scraped planning crimes data.
- **OC_ITEM_OFFTAB** & **SUBTAB_LABELS**: Maps OC items that do not live in the Utilities tab (e.g. `201` PCP → `drugs`, `643` Construction Helmet → `armour`) so the missing-items panel cues the user to the right armory sub-tab instead of linking the Item Market.
- **NO_RETRIEVE_ITEMS**: `Set<itemId>` of OC items routinely loaned for non-OC purposes (e.g. `421` Large Suitcase for travel). Loan highlighting and missing-item cues still work, but `processLoanedRow()` never flags loaned copies for Retrieve.
- **activeNeeds**: `Map<userId, Set<itemId>>` of all assigned OC slots in active crimes. Used to decide whether a loaned item is still needed or safe to retrieve.
- **itemNeedsMap**: `Map<itemId, Array<{id, name}>>` of assigned slots where `requirement.doesExist === false`. Used to highlight available **Loan**/**Give** buttons, autofill member names, and populate the missing-items panel (`#oc-missing-items-panel`).
- **persistNeeds()**: Re-saves `_activeNeeds` and `_itemNeedsMap` to cache immediately when a Loan or Give button is clicked so already-satisfied needs don't re-glow on other available stacks after a reload.

## Data Flow & Caching

The script does **not** use the Torn API or an API key. It operates in two hash-routed modes on `factions.php*`:

1. **Crimes tab (`tab=crimes`)** — `startCrimesScraper()` watches the DOM and runs `scrapePlanningCrimes()` (500ms debounce), reading `crime.playerSlots` from React fiber props and saving to Tampermonkey storage via `GM_setValue("ocScrapedData", ...)`.
   - `isActiveCrime()` filters out finished statuses (`DONE_CRIME_STATUS = /success|fail|expired|complete/i`) so visiting the Completed sub-tab cannot clobber the planning cache.
   - `scrapePlanningCrimes()` returns `null` if no active slots are found; callers must never overwrite the cache with `null`.
2. **Armory tab (`armoury`)** — `initArmory()` loads `ocScrapedData` via `loadScrapedData()` (warns in console if >120 minutes old, or renders `#oc-no-data-notice` if missing) and runs `scanArmoryRows()`.

## DOM Interaction

Torn uses AJAX navigation — the page doesn't fully reload when switching tabs or paginating. The script uses:

- **MutationObserver** on `document.body` to detect DOM changes
- **Debounced re-scan / re-scrape** (500ms) to avoid excessive processing
- **Hash change listeners** for switching between Crimes and Armory tabs and across Armory sub-tabs
- **Idempotent scanning** (no "row already checked" skip):
  - `data-oc-handled` on action buttons (`loan`, `give`, `retrieve`) — handler attached and tooltip set; cleared by `clearMarkers()` on hash change so handlers re-attach cleanly.
  - `data-oc-loan-submitted` on the item row — user clicked Loan/Give; intentionally preserved by `clearMarkers()` across navigation and only cleared by `OCItemRetrieve.hardReset()`.

### Selectors

The DOM structure is undocumented and may change:

- **Crime wrappers** (`scrapePlanningCrimes()`): `[class^="wrapper___"], [class*=" wrapper___"]`. Torn's CSS-module class names end in a build hash that changes without notice (e.g. `wrapper___tgDjk` became `wrapper___Bd3B7`). Never hard-code the hash; match the stable prefix. Crime data is read from React fiber props (`el.__reactFiber*.return.memoizedProps.crime`), which has been stable.
- **Armory item rows** (`ARMORY_ROW_SEL`): `li:has(div.img-wrap[data-itemid])`
- **Item ID** (`getRowItemId()`): `div.img-wrap[data-itemid]`
- **Loaned user ID** (`getRowLoanedUserId()`): `div.loaned a[href*='profiles.php']` (`XID=` query param)
- **Action buttons** (`scanArmoryRows()`, `processLoanedRow()`): `a.retrieve.active[data-role='retrieve']`, `a.loan.active[data-role='loan']`, `a.give.active[data-role='give']`
- **Handout autofill** (`makeHandoutClickHandler()`): visible `input.ac-search[name='user']`, hidden `input[type='hidden'][name='user']`, and `input.quantity, input[name='quantity']` (set to `1` for `give`)

If Torn changes their armory DOM structure, check `getRowItemId()`, `getRowLoanedUserId()`, `makeHandoutClickHandler()`, `processLoanedRow()`, and `scanArmoryRows()`.

## Debugging

Open browser console (logs use the `🔵 OC Retrieve:` prefix) and use `window.OCItemRetrieve`:

```js
OCItemRetrieve.OC_ITEMS              // static + dynamically extended item map
OCItemRetrieve.activeNeeds           // Map<userId, Set<itemId>>
OCItemRetrieve.itemNeedsMap          // Map<itemId, Array<{id, name}>>
OCItemRetrieve.debug = true          // enable verbose per-row logging
OCItemRetrieve.inspectAll()          // summary of all OC item rows
OCItemRetrieve.inspectRow(0)         // detailed diagnostic for row N
OCItemRetrieve.rescan()              // re-run scanArmoryRows()
OCItemRetrieve.refresh()             // clearMarkers() + rescan (keeps loan-submitted)
OCItemRetrieve.hardReset()           // clear everything including loan-submitted + rescan
OCItemRetrieve.scrapePlanningCrimes()
OCItemRetrieve.loadScrapedData()
OCItemRetrieve.clearMarkers()
```

## Updating OC Items

New OC items seen on the Planning Crimes tab are automatically added to `OC_ITEMS` and cached in `ocScrapedData`. To add them statically (and map any non-Utilities items in `OC_ITEM_OFFTAB`), update the maps near the top of `oc-item-retrieve.user.js`. To bulk-discover item IDs from completed faction crimes via the Torn API in the browser console:

```js
async function discoverOcItems(apiKey) {
  const items = new Map();
  let offset = 0;
  while (true) {
    const resp = await fetch(`https://api.torn.com/v2/faction/crimes?key=${apiKey}&cat=completed&limit=100&offset=${offset}`);
    const data = await resp.json();
    for (const crime of data.crimes || []) {
      for (const slot of crime.slots || []) {
        if (slot.item_requirement?.id) items.set(slot.item_requirement.id, crime.name);
      }
    }
    offset += (data.crimes || []).length;
    if (!data.crimes?.length || offset >= (data._metadata?.total || offset)) break;
    await new Promise(r => setTimeout(r, 1000));
  }
  console.log([...items.keys()].sort((a,b) => a-b));
}
```
