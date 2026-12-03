# Mitten Metal — Michigan Cat, Scrap &amp; Parts Value Finder

**GitHub repo:** `flitrx/mitten-metal` — live at https://flitrx.github.io/mitten-metal/ once GitHub Pages is enabled.

Estimate your catalytic converter, check Michigan scrap prices, find the valuable easy-pull parts on your vehicle — and turn them into a Facebook Marketplace or eBay listing in one tap.

**Live site:** enable GitHub Pages on this repo (Settings → Pages → Deploy from branch, `main`, `/ (root)`). No server, no build step, no cost. Open `index.html` directly in a browser and it works.

## What it does

### 1. Vehicle picker — all US vehicles 1981–2026
Pick Year (1981–2026), Make, and Model. Makes include Chevrolet, Toyota, Ford, GMC, Ram, Honda, Nissan, Jeep, Dodge, BMW, Mercedes-Benz, Hyundai, Kia, Subaru, Volkswagen, Audi, Chrysler, Buick, Cadillac, Mazda, Lexus, Acura, Volvo, and more. Models include Traverse, 4Runner, F-150, Silverado, Ram 1500, Camry, Civic, Accord, Explorer, Grand Cherokee, Tacoma, and more.

Paste a VIN for a basic decode: the 10th character gives the model year, and the WMI prefix (first 2–3 characters) gives the make for common makes. The full NHTSA VIN decode (trim, engine, plant) needs the server version — see "Live version" below.

### 2. Cat estimator
By vehicle class, engine, and fuel, with an OEM vs aftermarket toggle.

- OEM generally $200–$600 per cat; aftermarket $5–$50 per cat.
- 2014 Chevrolet Traverse: 3 cats, $350–$700 for the set if OEM and intact.
- 1997 Toyota 4Runner: 1–2 cats (1 Federal / 2 California emissions), $250–$600 if OEM.
- Today's PGM snapshot is shown: Pt $1,731.85, Pd $1,219.25, Rh $8,850 (Dec 2026, Minted Metal / LBMA + Umicore).

**Caveat — read this:** this is a *range estimate, never an exact price*. OEM vs aftermarket is decisive, and the exact price is by the serial number stamped on the converter can. Keep the honeycomb intact. Use section 5, Serial check, to price that exact code.

### 3. Michigan scrap price board
Snapshot averages for Dec 3, 2026, with source links: #1 and #2 copper, aluminum cans, clean aluminum, steel / shred, brass, and catalytic converters.

This GitHub static version is a snapshot — prices move daily and vary by yard, grade, and quantity, so call your local yard before you haul. There is a form to add a yard quote you were actually given; quotes are saved in your browser (localStorage) and shown on the board.

### 4. Parts lister
- **40 universal easy-pull parts for any vehicle** — alternator, starter, headlights, taillights, mirrors, wheels, battery, radiator, AC compressor, seats, infotainment, ECM/BCM/cluster, and more — each with difficulty, tools, time, and a generic price range. Motor and transmission are excluded.
- **Hot parts for the top 30 most-scrapped models**, with detailed entries for the 2014 Chevrolet Traverse (headlight assemblies, taillights, 18-in alloys, 2nd/3rd-row seats, infotainment/ECM/BCM/cluster, alternator/starter/AC compressor) and the 1997 Toyota 4Runner (front seats, rear liftgate/hatch with glass, rear axle — check for factory e-locker, transfer case, ECU, hood/grille/lights), plus F-150, Silverado, Ram 1500, Camry, Civic, Accord, Explorer, Grand Cherokee, and more.

Click any part and it generates a Facebook Marketplace title, an eBay title, a description with a condition checklist, and quick-sale / list / top prices, with copy buttons.

### 5. Add a part
Add a missing part + the price you sold it for. Saved in your browser (localStorage) and shown in the list, so the database grows from real sales.

### 6. Serial check
Paste the serial/code stamped on the converter shell, jump out to Converter Database (converterdatabase.com) or Ecotrade to price that exact code, and log the price you actually got for that code (localStorage).

## How to use it
1. Pick your year / make / model (or paste a VIN).
2. Check the cat estimate — toggle OEM vs aftermarket.
3. Check the Michigan scrap board for the shell and metals.
4. Click a part to generate your listing, copy it, and post it.
5. Log any yard quote or serial price you get, so your own numbers build up.

## Live version
The live daily-refresh version is the Muse artifact (slug `cat-and-parts-value-finder`). It refreshes the scrap board and the cat estimator daily at 7:00 AM America/Detroit, pulling platinum / palladium / rhodium spot prices from the free Minted Metal API and scaling the cat ranges from them, with today's metal prices, % moves, and a last-updated date shown. This GitHub version is the static, no-server equivalent — same core value, snapshot prices.

## Sources
- Vehicle data: NHTSA vPIC — https://vpic.nhtsa.dot.gov/api
- Platinum / palladium / rhodium prices: Minted Metal — https://mintedmetal.com/api/prices.json
- Scrap averages: iScrap App — https://iscrapapp.com/ and local Michigan yards
- Converter serial lookup: https://converterdatabase.com and https://ecotradegroup.com

Prices are estimates. Verify with your yard and with sold listings for your exact year/trim.

## License
MIT License © 2026 flitrx. See `LICENSE`.
