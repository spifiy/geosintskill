# The Plonk It clue hierarchy

The Plonk It guide teaches a layered approach: cheap, decisive clues first,
then refinements. Don't skip steps — a quick driving-side check rules out
half the world before you start looking at architecture.

## Tier 0 — Trivial confirms (use first when present)

- **Country name on a sign / billboard / vehicle** (".uk", ".br", "MEXICO",
  "República de…"). If it's there, you're done.
- **Flag** painted on infrastructure, government building, or vehicle.
- **Phone number country code** ("+33", "+81") on a billboard.
- **Currency symbol** on price tags (₽ Russia, ₴ Ukraine, ฿ Thailand,
  ₪ Israel, ₩ Korea, ₫ Vietnam).

## Tier 1 — Continent-killers

These eliminate >50% of the map in seconds.

1. **Google car / camera generation**
   - White Renault Kangoo or Hilux with snorkel = specific countries
   - Generation 2 halo = Gen 2 country list
   - Generation 4 (sharp HDR) = recent re-coverage countries
   - Trekker (no car visible) = pedestrian-only coverage
   - See `camera-meta.md`

2. **Driving side**
   - Left = ~75 territories (mostly British-influenced + Japan, Indonesia,
     Thailand, southern Africa)
   - Right = everywhere else
   - See `driving-side.md`

3. **Script on signs**
   - Latin, Cyrillic, Arabic, Greek, Hebrew, Devanagari, Hangul, Kanji,
     Hiragana, Thai, Khmer, Lao, Burmese, Sinhala, Tamil, Bengali,
     Georgian, Armenian, Tibetan, Mongolian (vertical), Amharic
   - See `language-script.md`

## Tier 2 — Country-fixers

These usually pin a country exactly when present.

4. **Bollards** (roadside posts) — nationally standardised. ~95% reliable
   when visible. See `bollards.md`.
5. **Utility poles** — concrete vs wood, cross-arm shape, line count,
   transformer style. See `utility-poles.md`.
6. **License plates** — proportions, colour band, EU stars, Mercosur
   header, rear plate length. See `license-plates.md`.
7. **Snow poles / chevrons** — country-specific colour patterns on
   crash barriers and snow marker poles.

## Tier 3 — Country & region refiners

8. **Road lines** — colour (yellow vs white centre line), edge line
   presence, dash length. See `road-markings.md`.
9. **Road signs** — shape (rectangular vs round), background colour
   (blue motorway = continental Europe; green = USA/Italy/China; white =
   UK/Ireland/Netherlands), font, arrow style. See `road-signs.md`.
10. **Architecture** — house style, window shutters, roof tiles, balcony
    railings, religious buildings. See `architecture.md`.
11. **Vegetation / soil / climate** — eucalyptus, palm species, soil
    redness, snow cover, boreal vs Mediterranean vs tropical.
    See `landscape.md`.

## Tier 4 — Region within country

Once the country is fixed, narrow to region using:

- **Area code on signs / phone numbers**
- **Town name suffix** (-stan, -ville, -burg, -ovo, -kowo, -shire, -do)
- **Mountains, coastline, river** orientation vs sun
- **Sun position & shadow direction** (gives latitude + cardinal direction)
- **Vehicle plate prefix** (German letters, Russian oblast codes,
  Italian provincial codes)
- **Soil colour & vegetation zone**

## Anti-patterns to avoid

- Don't anchor on architecture before checking script — Mediterranean
  villas look identical across 8 countries.
- Don't anchor on a single road sign font — many countries copy each
  other (Vienna Convention).
- Don't trust "feels European" / "feels Asian" — use a hard clue.
- Forest / tunnel / interior / motorway-with-no-features rounds: use
  camera generation + sun position; accept low confidence.
