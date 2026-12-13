# Field gap: generator vs real OLX.pl and Otodom.pl

- **Date:** 2026-12-13
- **Question:** does the fake house-price generator expose the right fields for the analysis we
  plan (spec §8–9), compared with what real OLX.pl and Otodom.pl sale listings (flats and houses)
  show?
- **Inputs:** DataKlubform `CLAUDE.md`, `docs/spec.md` (§3, §8, §9, §10), `docs/handoff.md`,
  ADR 0006; generator repo [house-prices-generator](https://github.com/data-klub/house-prices-generator)
  `docs/spec.md` §2.5–2.6 at commit `86c49ae` (its package is still empty, so the spec is the design).
- **Status:** research note. It changes no spec or ADR. Proposed changes are in
  [§5](#5-prioritized-recommendations).

## 1. Method and evidence

Only public material was used: web search results for the sites' own category and filter pages,
and the OLX Group developer documentation. No listing page was scraped and no real listing is stored
here (spec §10, CLAUDE.md hard rules). Field labels are shown in Polish as the sites print them,
with the English meaning.

This session could not fetch `developer.olxgroup.com` or `apify.com` (both blocked by the
environment's network policy). Each field row therefore carries an evidence tag:

| Tag | Meaning |
|---|---|
| **S** | Seen this session in a public search result (site filter page or listing snippet) |
| **D** | Public OLX Group developer documentation (seen as a search result) |
| **K** | Known label from the public site layout, **not re-checked this session**. Verify before relying on it |

A follow-up worth doing: a person opens one flat ad and one house ad on each site in a normal
browser and ticks off the **K** rows. That is reading, not scraping. Or someone with access reads
the Otodom Taxonomy API docs (`developer.olxgroup.com/docs/otodom-taxonomy-tree`).

## 2. What gold needs

From spec §9:

- `gold.price_history` (one row per listing per price version) needs `listing_id`, `price_pln`,
  `price_on_request`, `is_promo` and `price_lowest_30d_pln`, plus SCD2 `valid_from`/`valid_to` from
  crawl dates.
- `gold.comparables` (median price/m² by **district × property type × area band × month**) needs
  `teryt`/district (from `location_text` + `lat`/`lon`), `property_type`, `area_m2` and `price_pln`,
  and a month. It should also exclude `price_on_request`.

Two dimensions real sites make obvious are missing from that grain: **market** (primary vs
secondary) and, more weakly, **finishing state**. On both sites primary-market (developer) prices
are quoted for a unit in "stan deweloperski" (developer standard, unfinished interior), so mixing
them with secondary-market prices moves the median. See recommendation 2.

## 3. Gap table

Legend: ✓ = present, ✗ = absent, ~ = partly or only implied, ? = unknown.
"Generator" means the renderer described in the generator spec §2.5–2.6.
"Canonical" means the canonical listing field list in spec §8.

### 3.1 Identity, dates and text

| Real field (label → meaning) [ev.] | OLX | Otodom | Generator has it? | Canonical §8 | Needed for gold? | Recommendation |
|---|---|---|---|---|---|---|
| ID ogłoszenia → listing id [K] | ✓ | ✓ | ✓ stable ids (API §3) | `listing_id` | Yes, key | Keep |
| URL [S] | ✓ | ✓ | ✓ | `url` | Yes, key | Keep |
| Tytuł → title [S] | ✓ | ✓ | ✓ | `title` | No (SCD2 tracked) | Keep |
| Opis → description [S] | ✓ | ✓ | ✓ but **English** (§2.6) | `description` | No (feeds renovation classifier, package prices) | Keep, render in Polish (§4) |
| Dodane / Odświeżono → added / refreshed date line [S] | ✓ | ✗ | ✓ OLX, 3 formats, English | `created_at`, `refreshed_at` | Indirect | Keep. Don't use it for the gold month (rec. 6) |
| Zaktualizowano → last updated [K] | ✗ | ✓ | ✓ `last_updated` | `source_last_updated` | No | Keep |
| Wyróżnione / promowane → paid placement badge [K] | ✓ | ✓ | ✗ | — | No | Skip |
| Liczba wyświetleń → view count [K] | ✓ | ✗ | ✗ | — | No | Skip |
| Zdjęcia, rzut → photos, floor plan [K] | ✓ | ✓ | ✗ | — (ignored in SCD2) | No | Skip |
| Obsługa zdalna → remote viewing / virtual tour [K] | ✗ | ✓ | ✗ | — | No | Skip |

### 3.2 Price

| Real field (label → meaning) [ev.] | OLX | Otodom | Generator has it? | Canonical §8 | Needed for gold? | Recommendation |
|---|---|---|---|---|---|---|
| Cena → price [S] | ✓ text ("999 000 zł") | ✓ | ✓ both (OLX also an integer widget field) | `price_pln` | **Yes** | Keep |
| Cena za m² → price per m² [S] | ✓ | ✓ | ✓ OLX; ~ Otodom (only "price/m²" in §2.4) | — | Yes, **derived** | Derive in silver as `price_pln / area_m2`. Keep the site's value in bronze as a parser check |
| Do negocjacji → negotiable [K] | ✓ | ✗ | ✓ OLX | `price_negotiable` | No | Keep |
| Zapytaj o cenę → price on request [K] | ? | ✓ | ✓ Otodom ("Ask for price") | `price_on_request` | **Yes** (excluded from medians, history state) | Keep, label in Polish |
| Najniższa cena z 30 dni → lowest price in 30 days before a cut (Omnibus rule) [K, unverified] | ? | ~ promos | ✓ Otodom | `price_lowest_30d_pln`, `is_promo` | **Yes** (price history) | Keep. Check that real Otodom shows it |
| Czynsz → monthly service charge [S] | ✗ on sale ads [K] | ✓ | ✓ Otodom, with "no information" sentinel | `monthly_rent_pln`, `rent_status` | No (useful feature) | Keep |

### 3.3 Property

| Real field (label → meaning) [ev.] | OLX | Otodom | Generator has it? | Canonical §8 | Needed for gold? | Recommendation |
|---|---|---|---|---|---|---|
| Kategoria: Mieszkania / Domy → property type [S] | ✓ | ✓ | ✓ | `property_type` | **Yes** | Keep |
| Rynek: pierwotny / wtórny → market [S] | ✓ | ✓ | ✓ OLX; **not listed for Otodom** | `market` | **Yes**, should be a comparables dimension | **Add** to the Otodom renderer and to gold (rec. 2) |
| Powierzchnia → area [S] | ✓ | ✓ | ✓ (OLX "117,56 m²") | `area_m2` | **Yes** (area band, price/m²) | Keep. Define it (rec. 7) |
| Usable area (powierzchnia użytkowa) as its own field | ✗ | ✗ (for houses "Powierzchnia" already means usable area [K]) | ~ text only (edge case 22) | `usable_area_m2` | No | Keep nullable, mark "text-derived only" |
| Powierzchnia działki → plot area [S] | ✓ houses | ✓ houses | ✓ OLX; ~ Otodom ("plot & surroundings" section) | `plot_area_m2` | No (maybe a house plot band later) | Keep. Name it in the Otodom renderer |
| Liczba pokoi → rooms [S] | ✓ flats only: Kawalerka, 2 pokoje, 3 pokoje, 4 i więcej | ✓ | ✓ but OLX has no 1-room ("Kawalerka") value; no rooms field for OLX houses (matches the real site) | `rooms` | No (useful secondary split) | Add the `Kawalerka` value (rec. 8) |
| Poziom / Piętro → floor [S] | ✓ Parter, 1–10, Powyżej 10, Suterena, Poddasze [K for the last two] | ✓ "3/5", "parter/4" [K] | ✓ ("Ground floor", "1".."10", "Above 10"; "3/5") | `floor` | No | Add basement/attic values (rec. 8) |
| Building floor count (from "x/y") [K] | ✗ | ✓ | ✓ Otodom | `building_floors` | No | Keep |
| Liczba pięter → storeys of a house [S filter] | ✓ | ✓ [K] | ✓ OLX `floors` | — | No | Derive into `building_floors` for houses. No new column |
| Rodzaj zabudowy → building type [S] | ✓ flats: blok, kamienica, apartamentowiec, dom wolnostojący, szeregowiec, loft, pozostałe [K for the full list]; houses: wolnostojący, bliźniak, szeregowiec, gospodarstwo, letniskowy, pozostałe | ✓ | ✓ OLX (shorter list); ~ Otodom | `building_type` | Possibly (blok vs kamienica prices differ) | Keep. Align value lists with the real ones |
| Rok budowy → year built [K] | ✗ | ✓ | ~ Otodom (implied by "building & materials") | `year_built` | No (strong price driver; a later comparables refinement) | **Add** explicitly to the Otodom renderer |
| Materiał budynku → building material [K] | ✗ | ✓ | ✗ | — | No | Add to the renderer as raw data only. No canonical column yet |
| Okna → windows [K] | ✗ | ✓ | ✗ | — | No | Skip |
| Winda → lift [S, in text] | ✗ | ✓ | ✗ | `amenities[]` | No (matters for high floors) | Add to the renderer, map into `amenities[]` |
| Stan wykończenia → finishing state [S] | ✗ | ✓ do zamieszkania / do remontu / do wykończenia / brak informacji | ✓ (English values) | `finishing_state` | Weakly (primary vs secondary bias) | Keep, label in Polish |
| Forma własności → ownership [S] | ✗ | ✓ pełna własność, spółdzielcze własnościowe prawo do lokalu, udział, użytkowanie wieczyste, brak informacji [K for the full list] | **✗** | `ownership` | No (price driver: cooperative and shared titles sell cheaper) | **Add** to the Otodom renderer (rec. 3) |
| Ogrzewanie → heating [S] | ✗ | ✓ (miejskie, gazowe, pompa ciepła, kominkowe, węglowe, …) | ✓ array | `heating[]` | No | Keep |
| Umeblowane → furnished [S] | ✓ Tak / Nie | ~ "Wyposażenie: meble" [K] | ✓ OLX (Yes/No in English); ~ Otodom equipment | — | No | Derive into `amenities[]` (`furnished`). No new column |
| Balkon / ogród / taras → outdoor space [K] | ✗ | ✓ | ~ "extras" | `amenities[]` | No | Name it explicitly in the renderer |
| Garaż / miejsce parkingowe → parking [K] | ✗ | ✓ | ~ extras + priced in text (edge case 13) | `amenities[]` | No | Keep |
| Media, Zabezpieczenia, Informacje dodatkowe (piwnica, klimatyzacja, …) → utilities, security, extras [K] | ✗ | ✓ | ✓ arrays | `amenities[]` | No | Keep |
| House plot details: Ogrodzenie, Dojazd, Położenie, Okolica, Dach, Poddasze → fence, access road, setting, surroundings, roof, attic [K] | ✗ | ✓ | ~ fencing only | — | No | Skip (raw stays in bronze) |
| Certyfikat energetyczny → energy certificate [D: Taxonomy API changelog, 2024-07-09, optional] | ✗ | ✓ | ✗ | — | No | Later. Good candidate for edge case 10 "schema drift" (rec. 9) |
| Dostępne od → available from [K] | ✗ | ✓ | ~ only via edge case 20 | `available_from` | No | Add explicitly to the Otodom renderer |

### 3.4 Advertiser

| Real field (label → meaning) [ev.] | OLX | Otodom | Generator has it? | Canonical §8 | Needed for gold? | Recommendation |
|---|---|---|---|---|---|---|
| Prywatne / Firmowe; Typ ogłoszeniodawcy: prywatny / biuro nieruchomości / deweloper → advertiser type [S] | ✓ two values | ✓ three values | ✓ | `advertiser_type` | No (filter; developer ⇒ primary) | Keep. OLX "Firmowe" maps to `business` (agency vs developer unknown) |
| Nr oferty w biurze → agency reference number [K] | ✗ | ✓ | ✓ | `agency_ref` | No (`property_match`) | Keep |
| Seller name, profile id, "Na OLX od" (member since) [K] | ✓ | ✓ agency/developer name | ✓ | `seller_hash` (hashed) | No | Keep, hashed in silver |
| Telefon → phone [K] | Behind "Pokaż numer" (click, often login) | Behind a click | ✓ open in the company block | Dropped (PII) | No | Make it mostly absent (rec. 10) |
| Company data (name, address, NIP) [K, unverified] | ~ EU DSA trader info for business sellers | ~ agency profile | ✓ name, tax id, phone, **email**, address | NIP hashed | No | Keep. Email is rarely public, so make it rare |
| Inwestycja → development / investment [S] | ✗ | ✓ | ✓ development pages | `investment_id` | No | Keep |

### 3.5 Location

| Real field (label → meaning) [ev.] | OLX | Otodom | Generator has it? | Canonical §8 | Needed for gold? | Recommendation |
|---|---|---|---|---|---|---|
| Location text [S] | ✓ city, district | ✓ street (sometimes), district, city, voivodeship breadcrumb | ✓ 3 precision levels | `location_text`, `location_precision` | **Yes** (→ district) | Keep |
| Map coordinates [K] | ✓ approximate (area circle) | ✓ approximate | ✓ + OLX zoom 17/13 | `lat`, `lon` | **Yes** (district fallback) | Keep |
| TERYT | ✗ | ✗ | ✗ (truth only) | `teryt` (derived) | **Yes** | Derive in silver (`dim_location`) |
| OLX card that is an Otodom ad (syndication, links to otodom.pl) [K, verify] | ✓ | — | ✗ (cross-posts always reworded) | — | Indirect (dedupe, `property_match`) | Add (rec. 5) |

## 4. Mismatches

### 4.1 Generator fields that real sites lack (or show differently)

| Generator field / behaviour | Real sites | Note |
|---|---|---|
| OLX business "company block" with tax id, phone, **email**, address | Phone is behind a click/login; email is rarely shown; trader data (name, address, NIP) may be shown under EU DSA [unverified] | Fine as PII test input. Make email/phone optional and uncommon so tests don't assume them |
| OLX map `zoom` 17 vs 13 as a precision signal | OLX shows an approximate area, not an exact pin [K] | Keep as a generator convention (edge case 27). A real parser may get radius instead of zoom, so keep `location_precision` source-neutral |
| OLX integer price in a "widget field" | Plausible (page state JSON) [K] | Keep. Bronze stores the raw payload anyway |
| Otodom JSON-LD that disagrees with visible fields | Structured data exists; disagreement is a synthetic edge case | Keep for tests |
| Values in English ("Ground floor", "Yes", "Primary", "2 rooms", "ready to move in", "Ask for price", "Added 01 November 2026") | Sites print Polish | See §4.3 |
| Truth-only attributes (true condition, true sale price, renovation labels) | Not on sites, by design | Correct: tests only, never read by the pipeline |

### 4.2 Canonical fields (spec §8) with a weak or missing source

| Canonical field | Source situation |
|---|---|
| `ownership` | Real on Otodom, **no generator renderer field** ⇒ always null from the mock |
| `year_built` | Real on Otodom, only implied in the generator ("building & materials" section) |
| `available_from` | Real on Otodom, generator only via edge case 20 |
| `usable_area_m2` | **No field on either site**; text only. Keep nullable, text-derived |
| `created_at` | OLX date line becomes "Odświeżono" after a bump, so the original date is lost. Otodom doesn't show it clearly [K]. Use `listing_lifecycle.first_seen` instead |
| `price_negotiable` | OLX only |
| `monthly_rent_pln`, `heating[]`, `amenities[]`, `investment_id`, `agency_ref`, `building_floors` | Otodom only; nullable on OLX, as §8 allows |
| `location_precision`, `teryt`, `description_sha256`, `seller_hash` | Derived in silver, no direct source (as intended) |

Real fields with **no canonical field**: price per m² (derive), furnished, lift, outdoor space,
parking (all can go into `amenities[]`), house storeys (→ `building_floors`), building material,
windows, energy certificate, remote viewing. None is needed for the first gold tables.

### 4.3 Language conflict: generator spec vs ADR 0006

Generator spec §1 says "English text and labels", §2.5 is titled "Source renderers (English
labels, Polish geography)", and §2.6 is "Descriptions (English)". All its example values are English.
DataKlubform **ADR 0006 (Accepted 2026-11-26)** says listing content, labels and date lines are
**Polish**, and `docs/handoff.md` records "The generator renders Polish text and labels, and parsers
read Polish labels." The generator spec was moved before that decision and was not updated.

Not fixed here. Generator milestone G4 (renderers) should not start until the generator spec is
updated, or the parsers will be written against the wrong labels. Examples of what changes:
"Ground floor" → "Parter", "Above 10" → "Powyżej 10", "Yes/No" → "Tak/Nie",
"Primary/Secondary" → "Pierwotny/Wtórny", "2 rooms" → "2 pokoje", "4 or more" → "4 i więcej",
"ready to move in" → "do zamieszkania", "no information" → "brak informacji",
"Ask for price" → "Zapytaj o cenę", "Added 01 November 2026" → "Dodane 01 listopada 2026",
"Refreshed today at 12:23" → "Odświeżono dzisiaj o 12:23". ADR 0006 also asks for a label glossary in
the generator spec.

## 5. Prioritized recommendations

Proposals only. They change the generator spec (G4) or DataKlubform `docs/spec.md` §8–9 in
their own PRs.

1. **Update the generator spec to Polish labels and descriptions** (ADR 0006) before G4, and add
   the glossary ADR 0006 asks for. This blocks the parsers.
2. **Make `market` first-class.** Add "Rynek: pierwotny / wtórny" to the Otodom renderer
   (today it is listed only for OLX). Propose adding `market` to the `gold.comparables` grain, or
   a primary/secondary split, because developer-standard prices bias the median.
3. **Add `ownership` (Forma własności) to the Otodom renderer**, with real values and a
   "brak informacji" sentinel. It is a canonical field with no mock source today.
4. **Name the Otodom fields that are only implied:** `year_built`, `available_from`, plot area,
   lift, outdoor space, parking, building type and building material. Parsers and golden files need
   exact keys.
5. **Model OLX↔Otodom syndication.** Some cross-posts should be the same agency ad appearing on
   OLX with a link to otodom.pl (same text and `agency_ref`), not only reworded copies. Verify on the
   live site first. This matters for dedupe and `property_match`.
6. **Pin the gold "month" to the observation date** (`fetched_at` / `ingest_date`) or
   `first_seen`, not `created_at`. OLX refreshes overwrite the date line, and Otodom doesn't
   reliably show a creation date. Add a sentence to spec §9.
7. **Define `area_m2`** in spec §8: the site's main "Powierzchnia" field (usable floor area for
   flats and houses), never plot area. `usable_area_m2` stays nullable and text-derived only.
8. **Use real value lists** in the renderers: OLX rooms `Kawalerka`; floor `Suterena`/`Poddasze`;
   Otodom floor `parter/4` and `> 10`; full OLX building-type lists for flats and houses.
9. **Use the Otodom energy certificate as the edge case 10 "schema drift" field.** It really
   appeared as a new optional attribute in 2024. Skip a canonical column for now.
10. **Make seller contact data realistic:** phone and email mostly absent from OLX and Otodom
    payloads (they are behind a click or login), while phones in descriptions stay (edge case 26)
    so PII scrubbing is still tested.

## 6. Sources

Public pages only, found through web search on 2026-12-13. Individual listing pages are not cited.

- OLX.pl real-estate filter pages: <https://www.olx.pl/nieruchomosci/q-mieszkanie/>,
  <https://www.olx.pl/nieruchomosci/mieszkania/q-mieszkanie-na-sprzedaż/>, <https://olx.pl/nieruchomosci/domy/>
- Otodom search pages: <https://www.otodom.pl/pl/wyniki/sprzedaz/mieszkanie/cala-polska>,
  <https://www.otodom.pl/pl/wyniki/sprzedaz/dom/cala-polska>
- OLX Group developer docs (Otodom Taxonomy API, energy-certificate changelog entry 2024-07-09):
  <https://developer.olxgroup.com/docs/otodom-taxonomy-tree>, <https://developer.olxgroup.com/docs/changelog>,
  <https://developer.olxgroup.com/docs/advert-validation-rules>
- Otodom terms for developers (investment listings): <https://www.otodom.pl/regulamin/deweloperzy/>
