# How to run a deal-finder scan

This repo is a static website (GitHub Pages: https://spatel990.github.io/vdeals/) that shows up to 20 new-with-tags Vinted items with the best resale profit. A scan refreshes `data.json`. Nothing else normally changes.

## Data format (`data.json`)

```
{ "meta":  { "updatedAt": <ms epoch>, "note": "...",
             "salesLog": [ { "id", "name", "price", "soldAt" (ms epoch), "days" (listed to sold) } ] },
  "items": [ { "id": "<vinted id>", "name", "brand", "cat": "clothes"|"shoes",
               "gender": "men"|"women", "size", "price" (total incl. buyer fee, £),
               "rrp", "resaleLow", "resaleHigh", "risk": "low"|"medium"|"high",
               "code" (style code read from the tag or label, or omitted if not read),
               "favs" (Vinted favourites at the last check),
               "ebayLow" (cheapest new Buy It Now price on eBay UK, or omitted),
               "sx" (StockX check for trainers: { url, size, ask, last, offer, n6 (sales of this size in last 6 months), median (median of those), sales[], checked } or { found:false }),
               "listedAt" (ms epoch), "url" ("https://www.vinted.co.uk/items/<id>"),
               "thumb" ("thumbs/<id>.jpg" or an https://images1.vinted.net/... f800 photo URL),
               "note", "saturation": "low"|"medium"|"high", "satNote",
               "shopPrice", "shopName", optional "prevPrice", optional "status": "sold"|"removed", optional "soldAt" } ] }
```

The page works out, for each item:
- **Size adjustment**: resale is cut by 10% for less common sizes (men's shoes UK 7.5 and under or 12 and over; women's shoes UK 4 and under or 8 and over; clothes XS or XXL and up).
- **Profit** = middle of the (adjusted) resale range − price − £3 delivery to the buyer − £3.50 postage to sell on.
- **Risk**: shown as at least medium when `code` is missing.
- **Offer**: about 13% under the seller's own price (price before Vinted's fee).
- **Demand** from `favs` per week since `listedAt`: Hot 7+, Steady 2–7, Slow under 2. **Likely to sell** comes from demand, or from saturation when demand is unknown.
- **Best buys**: the top 5 that are not high risk and clear £15 profit. The rest show under **Worth a look**. Items under £5 profit are hidden by default.
- **StockX route** (trainers): used only when `sx.n6 >= 2`. Expected StockX sale = min(median, ask − £1); payout = sale × 0.88 − £4 (StockX UK seller postage); StockX profit = payout − price − £3. Profit shown is the better of the two routes. **Rare find** tag when StockX profit ≥ £30 and ≥ £25 more than Vinted/eBay.
- **Recently sold** lists the last 10 entries of `meta.salesLog`.

## Steps

1. Use the Claude built-in browser on www.vinted.co.uk (fetch pages from a vinted.co.uk tab; parse with DOMParser). Space requests ~2–3 s apart; if "rate limited" (HTTP 429) appears, wait 30 s. If a fetch returns "Session refresh", navigate the tab to a Vinted catalog page once, then continue.
2. **Recheck existing items**: fetch `/items/<id>`. Record `favs` from `favourite_count`. If `"is_closed":true` or the page is gone, set `"status":"sold"` and `soldAt` to now, and add an entry to `meta.salesLog` (days = soldAt − listedAt). If the price changed, set `prevPrice` to the old total and `price` to the new total (total = seller price × 1.05 + £0.70). Some sellers price in AUD; use the GBP total shown in the catalog alt text.
3. **Search for new listings**: `/catalog?search_text=<q>&status_ids[]=6&order=newest_first&price_to=<cap>` (status 6 = new with tags). Results (layout changed 31 Dec 2026): each result is `a[data-testid$="--overlay-link"][href*="/items/"]` (testid is "product-item-id-<id>--overlay-link"; the anchor's own textContent holds the description string) (href `/items/<id>-<title-slug>`). Its parent element's textContent starts with the old description string "title, brand: X, condition: Y, size: Z, A £, B £" (B = total incl. fee), followed by the visible card text; split it off before the visible "£" prices. Only keep listings from the last 2 weeks (Vinted item IDs are roughly chronological; also check "Uploaded … ago" on the item page).
   Brands/models to search:
   - Outdoor: Arc'teryx (Beta, Atom, Gamma), Nike ACG (Smith Summit, Five Towers), Patagonia (Retro-X, Nano Puff, Torrentshell, Synchilla), The North Face (Denali, Mountain Jacket), Rab (Neutrino, Microlight Alpine, Kinetic), Mountain Equipment (Lightline, Fitzroy), Norrøna, Mammut, Houdini.
   - Shoes: New Balance Made in USA/UK (990, 991, 992, 993), New Balance 1906R, 1000 and 2002R "Protection Pack", Salomon (XT-6 Expanse, ACS Pro), Asics (Gel-1130, GT-2160, Gel-Kayano 14), Nike Vomero, Hoka Mafate Speed.
   - Clothing: Carhartt WIP (Detroit jacket, Active jacket), Ralph Lauren (knitwear, quarter-zips), Barbour (full wax jackets only: Bedale, Ashby, Beaufort), Stone Island, C.P. Company.
   - Collabs (search by collab name, both men's and women's sections, and read the first 2 pages because they are often listed under the plain brand): JJJJound, Aimé Leon Dore, Kith, Teddy Santis, Stone Island x New Balance, Salehe Bembury. When a search term is added for the first time, keep all listings from the last 2 weeks, not only ones newer than the last scan.
   - Seasonal, late December to January: UGG (strict photo checks, often faked).
   - Dropped for low yield: Fjällräven, Montane, Haglöfs, adidas Samba and Gazelle (too many cheap new pairs).
4. **Check each candidate** on its item page. First confirm the item is the whole garment or pair: the Vinted category must match (jackets under Outerwear, shoes under Shoes), and the photos must show the full item. Reject accessories and parts (hoods, liners, laces, insoles) even if the title names a jacket model. Reject items with printed event, company or charity logos. Then check the seller's reviews and rating, the photos and the description. Reject: "not original"/"replica", batches of identical listings at the same low price, "BNWT but wrong size, original box" Arc'teryx text, Kayano 14 dented-box batches, Nuptse under £60, generic hang tags that do not name the model (for example "Arc'teryx trousers").
5. **Read the style code** from the tag, box label or inside label photo (or the description) and set `code`. Check it matches the listing: model, colour, men's, women's or kids' (a "Y" size or GS code means kids'), and size. Price the item only from the code. If no code can be read, leave `code` out; the page then shows at least medium risk, and the resale estimate should be cautious.
6. **Price it**: find the current RRP and the cheapest new price at a UK shop. Always search each shop's own site by style code AND by model name, including its sale section, because sale prices often do not show in web search: Footpatrol (/search?q=), size?, END., Scorpion Shoes (also sells on eBay as scorpionshoes-london / scorpionshoes-uk), Offspring, JD Sports, Sneakersnstuff, Kith EU, Hanon, Overkill, the brand's own site, SportsShoes, Next, Sports Direct, Cotswold, Ellis Brigham, Facewest, Mr Porter. Note which sizes the shop has; the cap still applies even if the listing's size is sold out there, because buyers compare prices. Search eBay UK for new, Buy It Now, UK-located listings of the same code (`/sch/i.html?_nkw=<code or model>&LH_ItemCondition=1000&LH_PrefLoc=1&LH_BIN=1&_sop=15`; ignore auctions and "results matching fewer words") and set `ebayLow`. **Resale high must not exceed the cheaper of the shop price and `ebayLow`.** Lower it further when many identical new items are for sale (saturation high). Add items with at least £10 profit after both postage costs and the size adjustment (at least £8 if the listing is Hot or the model sells at least twice a week), and risk low or medium (high only for exceptional profit, with a clear note). The page decides which become Best buys; adding more candidates keeps the list from running dry.
7. **StockX cross-check (all trainers with a style code, including ones below £15 profit on Vinted resale, because a rare size can change everything)**. In a stockx.com tab:
   - Find the product: `fetch('/en-gb/search?s=<code>')` and take the first `/en-gb/<slug>` link (skip sell/search/category links). Confirm the page title shows the same style code. If none matches, set `sx = {found:false}`.
   - Open `/en-gb/<slug>?size=<US size>`: New Balance and Salomon men's US = UK + 0.5; Nike and Jordan men's US = UK + 1; adidas men's US = UK + 0.5; women's pages use US W with a W suffix (New Balance women's US = UK + 2, e.g. UK 6 → `size=8W`; Nike women's US = UK + 2.5). Check the page shows "Size: UK x" matching the listing.
   - Read "Buy Now for £x" (lowest ask), "Last Sale", "Highest Offer". Click **Market Data**, then the **Sales** tab, and read the dated sale rows for this size (format "dd/mm/yy | £x | New"). Set `n6` = sales in the last 6 months and `median` = their median.
   - Ignore StockX when this size has fewer than 2 sales in 6 months. Never use "Highest Offer" as a sale price (offers are usually lowballs).
   - Ignore the "Sell now" price, and never sell into an offer below the expected sale.
8. Write a short `note` in plain English for a 75-year-old reader: seller reviews, and what to ask the seller before buying if anything.
9. Set `thumb` to the listing's first `images1.vinted.net/.../f800/...` photo URL.
10. Keep at most ~40 items in the file (drop sold ones older than 3 days and the lowest-profit extras; their sales stay in `meta.salesLog`). Update `meta.updatedAt` to now.
11. Validate `data.json` parses, then commit and push to `main`.

## Speed and demand data (added 20 Dec 2026)

Collect these for every serious candidate (anything likely to clear £15), and refresh them for live items on each full refresh. Use the person's Chrome (Claude in Chrome), which is signed in to eBay and StockX.

- `velocity.ebaySold90`: eBay UK sold listings, new condition, UK sellers, last 90 days: `/sch/i.html?_nkw=<model>&LH_Sold=1&LH_Complete=1&LH_ItemCondition=1000&LH_PrefLoc=1&_ipg=120`. Count only results whose title contains the model token (eBay pads results with unrelated items when a style code has few matches; stop at "Results matching fewer words"). Also store `ebaySold = {n, days: 90, median}`.
- `velocity.ebayActive`: the same search without the sold filters (`&LH_BIN=1`), counting titles with the model token.
- `velocity.sxSize90`: StockX sales in this size in the last 3 months (Market Data > Sales, or Historical Data "Number of Sales, last 3 months" with the size selected).
- `velocity.vintedActive` (optional): identical new listings on Vinted in this size.
- `trend`: `rising`, `flat` or `falling`, with a short `trendNote`. Use StockX: compare the last 3 sales with the 6-month median (more than 10% lower = falling, more than 10% higher = rising). For clothing, compare eBay sold medians month on month, or use Google Trends (UK, past 12 months) for the model name. Mark new releases whose prices are dropping, or that a shop is discounting, as falling.
- `exitPrice` (optional): override for the safe exit price when the cheapest new alternative is misleading.
- Restock and release risk: check Sole Retriever / Sneaker News / The Sole Supplier release calendars for upcoming restocks or new colourways of the same model; note them in `note` and treat as falling.
- Cheapest new UK price: The Sole Supplier product page, Google Shopping, and each shop's own site search including sale sections (see step 6).

How the page uses them:
- Expected days to sell starts from Vinted saves per day (Hot 6, Steady 14, Slow 30 days), is shortened when weekly sales are high (at least 2 a week: ×0.6) and lengthened when low (under 1 every 4 weeks: ×1.6, but not when the size has sold at least twice on StockX), is blended with the average days our past picks from the same brand took to sell (`meta.salesLog`), and is adjusted for competition (weeks of supply over 12: ×1.5), less common sizes (×1.3) and trend (falling ×1.2, rising ×0.9).
- Speed: Fast (10 days or less), Medium (up to 25), Slow.
- Profit per week = profit ÷ expected weeks; the default sort.
- Safe exit = the better of: 10% under the cheapest new alternative (shop, eBay, or the low resale estimate), or a quick StockX sale at 8% under the expected StockX price (after fees and £4 postage).
- Hard rules (always): not high risk, at least £12 profit, no more than a £5 loss at the safe exit price.
- Best buys must also have: at least £15 profit, a return of at least 25% (price under £100), 20% (£100–200) or 15% (over £200), speed not Slow, no loss at the safe exit price, trend not falling, and risk not high.
- Your own stock: keep no more than 3–4 unsold items; anything unsold after 6 weeks gets listed at the safe exit price.

## Search widening (added 20 Dec 2026)

- Vague-listing searches, 2–3 pages each, all genders: "new balance trainers", "new balance made in usa", "miusa", "new balance 990", "991", "992", "993", "1906r", "2002r", "salomon xt", "asics gel", "nike acg", price cap £400. Open listings whose photos show a box or tongue label and read the style code; unnamed collabs are the best buys.
- Style-code searches: U990, U991, U992, U993, U9060, M1906R, U2002R, M2002R, L47 (Salomon), 1203A and 1201A (Asics).
- Collab names (price cap £400, 2 pages): JJJJound, Aimé Leon Dore, Teddy Santis, Kith, Joe Freshgoods, Salehe Bembury, Action Bronson, Bodega, Concepts, Patta, Stüssy, Auralee, Comme des Garçons, Junya Watanabe, Thisisneverthat, Nanamica, Ganni, Miu Miu, Wales Bonner, Sacai, Clot, Union, Aminé.
- Collab pricing: eBay sold results for collabs are full of replicas (e.g. JJJJound Kayano 14 sold at £21–84 as well as £209–325 for real pairs). Never use the eBay median for a collab. Use only the genuine tier (the upper cluster, or StockX Seller View). A Vinted collab priced in the replica tier is a red flag: ask for the box label, size tag and insole photos before rating it. Run every name in the collab list on every full scan.
- For collab trainers, read StockX's all-sizes "Number of Sales, last 3 months" (Historical Data with no size selected) and store it as `velocity.sxModel90`.
- If fewer than three items pass every Best buys rule, the page fills up to three with near misses (pass the hard rules, fail exactly one other) and tags them "Nearly: <reason>".
- **Resale cap from eBay sold prices:** for anything without a trusted StockX route, the resale high must not exceed about 1.15× the median eBay UK sold price for new pairs of the same model in the last 90 days (same colour if there are at least 3 sales of it). Shops clearing stock on eBay (for example Scorpion Shoes) count as sold prices too.
- **Replica warning signs:** seller with no reviews, studio-style photos with long-nailed hands or the same corner backdrop used by replica sellers, a stock-sounding description, and a price far below market. Reject these.

## Clothes: fast sellers (added 20 Dec 2026)

The page shows Shoes and Clothes as separate sections, each with its own Best buys, so clothes are not crowded out by trainers. Clothes have no StockX data, so speed comes from eBay UK sold listings, Vinted saves per day and our own sold log.

- **Searches (new with tags, newest first, 2 pages each, both genders):** Arc'teryx (Beta, Atom, Gamma, Cerium, Proton), Patagonia (Retro-X, Nano Puff, Synchilla, Better Sweater, Torrentshell), The North Face (Nuptse, Denali, Himalayan, Mountain Jacket), Nike ACG (Smith Summit, Five Towers, Polartec, Therma-FIT ADV), Rab (Microlight, Neutrino, Cirrus), Mountain Equipment (Lightline), C.P. Company (polo, overshirt, lens), Stone Island (crewneck, overshirt, Soft Shell-R), Carhartt WIP (OG Detroit, Active, Michigan), Barbour (full wax: Bedale, Ashby, Beaufort, Transport), Ralph Lauren (cable-knit, quarter-zip, Polo Bear; November to January), Lululemon (Define jacket, Scuba hoodie, Align; women's sells fastest), Norrøna, Houdini, Mammut, Stüssy (outerwear only).
- **Fast-seller test:** eBay UK sold listings of the same model, new, in the last 90 days (`velocity.ebaySold90`). At least 6 sold (about one every two weeks) is the minimum for a clothes Best buy; at least 13 (one a week) counts as fast. Also use saves per day on the Vinted listing and the brand's average days to sell in `meta.salesLog` (Arc'teryx shells, ACG jackets, C.P. polos and Patagonia fleeces have sold in 1–3 days).
- **Good price:** the Vinted total must be at least £15 under the lower of the cheapest new shop price (check sale sections: END., Cotswold, Ellis Brigham, Mr Porter, Flannels, the brand's own site, Scorpion Shoes on eBay) and the eBay UK sold median for that model. As a rough screen, it is usually at most 60% of the original price.
- **Sizes:** M and L sell fastest; S and XL are fine; XS and XXL or larger get the 10% resale cut. For women's, UK 8–12 sells fastest.
- **Season:** the page speeds up warm outerwear and knitwear (puffers, fleeces, insulated jackets, knits) from October to February and slows it from April to August, and does the opposite for light shells, polos and T-shirts.
- **Authenticity:** read the style code from the tag. Arc'teryx tags must spell "Arc'teryx" and match the official model code format; reject tags laid out as "Model: x000…, SKU:, Size:, Color: (002291), MSRP USD", the known fake tag. Stone Island and C.P. Company need a Certilogo code or a clear badge photo. Reject Moncler and Canada Goose unless the seller shows a receipt.
- **Must be new with tags.** Tags must be in the photos (not just "new" in the title).

### Same model, same version (added after the Ashby mistake)
- Compare eBay sold prices only against the exact version. Barbour: the tag code shows it. MWX means wax; MCA, MQU and MTA mean casual, quilted or tech. Never price a casual Ashby or Bedale using wax sold prices (casual Ashby new sells for about £55–85, wax for about £185).
- In eBay sold results, exclude titles with words that change the version (wax / casual / showerproof / tech / puffer). Need at least 4 sales from different sellers. One shop's repeated listing counts once.
- Read the price tag in the photos: if the RRP on it is far below the model's usual RRP, it is a different version.

### Favourites must be refreshed every time (added 20 Dec 2026)
- On every refresh, re-read `favourite_count` from each live item's page and update `favs`, not just price and sold status. The Demand bar is favourites per week since listing, so a stale count makes it wrong (the 2002R showed 0 when it had 14).
- For a new item, set `listedAt` to when it was uploaded on Vinted (from "Uploaded … ago" on the page), not when we found it.

## StockX: use seller-side prices only (21 Dec 2026)
- StockX sales history has Buyer View and Seller View. Buyer View includes duties, taxes and buyer fees on cross-border sales and has run 2–3 times higher than what sellers received (1906R UK 10: buyer £218–245 vs seller £74–110). Never use Buyer View or the "last sale" figure for resale.
- For the StockX route record `sx.seller` (median of recent Seller View sales in the size) and, when visible in StockX Pro, `sx.earnMore`. StockX's own guidance: "above the Earn More price, few sales have taken place".
- `sx.ask` is the cheapest live ask as UK buyers see it (about 4% above the seller's ask).
- `resaleLow/High` must come from eBay UK sold listings of new items: low ≤ 95% and high ≤ 110% of the eBay median.

## Wider search list (21 Dec 2026)
Also scan: Birkenstock Boston/Arizona, UGG Tasman/Ultra Mini/Lowmel, On Cloudmonster, Hoka Bondi/Clifton/Mafate, Nike Tech Fleece, Air Max 1/90/95/Plus, Dr. Martens 1460, Fjällräven Kånken, adidas Spezial. eBay UK new medians (Dec 2026): Boston £53, Arizona £50, Tasman £50, Ultra Mini £58, Lowmel £74, Cloudmonster £79, Clifton £63, Bondi £65, Tech Fleece £67, AM95 £74, AM90 £70, AM Plus £90, 1460 £89, Kånken £30, Spezial £60, Samba £50, Gazelle £53, 530 £46, 550 £42, 9060 £67, 1906R £68, 1130 £63, Gel-NYC £53, Kayano 14 £58, XT-6 £96, Mexico 66 £57. Vinted asking prices for these are usually at or above these medians, so they rarely pass; only flag listings at least £20 under the median after £6.50 postage.
- Compare against the exact sub-model (e.g. ACG shorts against ACG shorts, not jackets; Air Max 1 general release, not collabs or golf versions).

## Exact style code and eBay supply (21 Dec 2026)
- Price every candidate against eBay UK sold listings searched by the exact style code read from the tag/label (e.g. II3650-317), not by description words like "floral". Filter out unrelated results the code search returns.
- Oversupply check: count active new eBay UK listings for that code versus sold in the last 90 days. If active > 3 × (90-day sold), cut resale to the price needed to be cheapest in that size and mark Slow.
- Vinted likes are a watchlist, not demand. Use offers ("In demand! X buyers sent offers") and eBay sold counts instead.

## Pricing sources and wider screen (22 Dec 2026, replaces earlier StockX weighting)
**Price sources, in order:**
1. eBay UK sold, new, UK sellers, last 90 days: the main resale price. Exact style code where known; same version only.
2. GOAT UK (goat.com/en-gb/search?query=<code or model>): lowest live price in £ for trainers. Readable in Chrome. Use as a ceiling check: resale high should not exceed GOAT's lowest UK price.
3. Laced: product pages load in Chrome; find the product via web search "laced <style code>" and read the page. Search on the site itself does not work by automation.
4. UK shop prices incl. sale sections: hard ceiling on resale.
5. StockX: reference only. Never used for profit, best place to sell, or safe exit (the site ignores it for these). Shown on cards as "StockX (reference only)".
- Not usable: Klekt (site down, 22 Dec), Grailed sold (needs a login; the user can sign in to Chrome if wanted), Depop (blocks automated reading).

**Wider first screen (so good items are not ruled out early):**
- Send any listing to a per-item eBay check if it is at most 95% of the rough model price (was 85%), or if the model is not in the rough list at all but the brand is.
- Trainers: also search "new without tags" (status_ids[]=1), which catches "new in box, never worn".
- Add generic searches: "bnwt jacket", "gore-tex jacket", "down jacket", "new in box trainers", "made in usa trainers", 2 pages each.
- Keep all safety rules (style code, version, seller reviews, replica pricing). They are not what limits finds.
- The site shows "Most to pay" on each card: the total price that still leaves about £20 at the low end of resale.

## Offers widen the search (26 Dec 2026)
Sellers on Vinted regularly accept 10–30% under their price (ours so far: ACG Five Towers 34% off, JJJJound Kayano 19% off counter, Nuptse gilet 14% off, W990BK6 and 1906R accepted offers). So:
- **Judge profit at the likely offer price, not the listed price.** The site's `offerPct` gives the likely discount on the seller's price: 15% standard; 25% if listed over 7 days with under 2 saves a week; 8% if hot (20+ saves, or 5+ saves within a day); +5% if the description says offers are welcome (set `openToOffers: true`); capped 5–30%. Set `offerPct` on an item to override (e.g. after a counter-offer).
- **First screen:** send a listing to the per-item check if `list price × 0.75 ≤ 0.95 × the rough model price` (i.e. it could work after a 25% offer), not just when the list price itself is cheap.
- **Add items** when profit at the offer price is at least £12 (the page tags those only profitable after an offer as "Needs an offer"). Profit at the listed price is shown too.
- **Walk-away price** is "Most to pay" (about £20 profit at the low resale). Offer at the suggested price; accept a counter only up to Most to pay.
- **Calibrate:** record every offer made (listed price, offered, accepted/countered/declined) in the tracker's Notes, and adjust the discount bands every couple of weeks.
- Do not lowball hot listings (lots of saves in the first hours): offer close to price or buy outright, or they go to someone else.
