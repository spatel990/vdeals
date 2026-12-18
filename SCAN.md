# How to run a deal-finder scan

This repo is a static website (GitHub Pages: https://spatel990.github.io/vdeals/) that shows up to 20 new-with-tags Vinted items with the best resale profit. A scan refreshes `data.json`. Nothing else normally changes.

## Data format (`data.json`)

```
{ "meta":  { "updatedAt": <ms epoch>, "note": "..." },
  "items": [ { "id": "<vinted id>", "name", "brand", "cat": "clothes"|"shoes",
               "gender": "men"|"women", "size", "price" (total incl. buyer fee, £),
               "rrp", "resaleLow", "resaleHigh", "risk": "low"|"medium"|"high",
               "listedAt" (ms epoch), "url" ("https://www.vinted.co.uk/items/<id>"),
               "thumb" ("thumbs/<id>.jpg" or an https://images1.vinted.net/... f800 photo URL),
               "note", "saturation": "low"|"medium"|"high", "satNote",
               "shopPrice", "shopName", optional "prevPrice", optional "status": "sold" } ] }
```

The page computes profit = (resaleLow+resaleHigh)/2 − price − £3.50 postage, hides items under £5 profit by default, and shows the top 20.

## Steps

1. Use the Claude built-in browser on www.vinted.co.uk (fetch pages from a vinted.co.uk tab; parse with DOMParser). Space requests ~2–3 s apart; if "rate limited" appears, wait 30 s. If a fetch returns "Session refresh", navigate the tab to a Vinted catalog page once, then continue.
2. **Recheck existing items**: fetch `/items/<id>`. If `"is_closed":true` or the page is gone, set `"status":"sold"`. If the price changed, set `prevPrice` to the old total and `price` to the new total (total = seller price × 1.05 + £0.70). Note some sellers price in AUD; use the GBP total shown in the catalog alt text.
3. **Search for new listings**: `/catalog?search_text=<q>&status_ids[]=6&order=newest_first&price_to=<cap>` (status 6 = new with tags). Grid items: `[data-testid="grid-item"]`; img alt = "title, brand, condition, size, X £, TOTAL £". Only keep listings from the last 2 weeks (Vinted item IDs are roughly chronological; also check "Uploaded … ago" on the item page).
   Brands/models to search: Arc'teryx (Beta, Atom, Gamma), Nike ACG (Smith Summit, Five Towers), Patagonia (Retro-X, Nano Puff, Torrentshell, Synchilla), The North Face (Denali, Mountain Jacket), Salomon (XT-6 Expanse, XT-Whisper, ACS Pro), Rab (Neutrino, Microlight Alpine, Kinetic), Mountain Equipment (Lightline, Fitzroy), Norrøna, Haglöfs, Fjällräven (Keb, Expedition), Montane, Barbour (Bedale, Ashby, Beaufort wax jackets), New Balance made in USA/UK (990, 991, 992, 993), Stone Island, Nike Vomero, adidas Samba/Gazelle, Hoka Mafate Speed.
4. **Check each candidate** on its item page. First confirm the item is the whole garment or pair: the Vinted category must match (jackets under Outerwear, shoes under Shoes), and the photos must show the full item. Reject accessories and parts (hoods, liners, laces, insoles) even if the title names a jacket model. Then check seller review count and rating, number of photos, description. Reject: sellers with 0 reviews on branded items, stock photos only, batches of identical listings at the same low price, "BNWT but wrong size, original box" Arc'teryx text, "not original"/"replica", Kayano 14 dented-box batches, Nuptse under £60.
5. **Price it**: find the current RRP and the cheapest new price at a UK shop (brand site, END., Footpatrol, SportsShoes, Next, Sports Direct, Cotswold, Ellis Brigham, Facewest, Mr Porter). Resale estimate must not exceed the cheapest shop price; lower it when many identical new items are for sale (saturation high = hundreds of new listings on eBay/Vinted). Only add items with ≥ £15 profit after postage and risk low or medium (high only for exceptional profit, with a clear note).
6. Write a short `note` in plain English for a 75-year-old reader: seller reviews, and what to ask the seller before buying if anything.
7. Set `thumb` to the listing's first `images1.vinted.net/.../f800/...` photo URL.
8. Keep at most ~40 items in the file (drop sold ones older than 3 days and the lowest-profit extras). Update `meta.updatedAt` to now.
9. Validate `data.json` parses, then commit and push to `main`.
