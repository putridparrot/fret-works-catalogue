# The Fret-works instrument catalogue

`catalogue.json` holds every instrument model Fret-works knows: scale lengths, fret counts, board widths, radius and
string spacing. Pick a model in the app and these figures fill in the bench. You can still change any of them for the
board you're building.

Makers change their instruments over the years (a 1960s Stratocaster isn't today's), so the catalogue is a starting point
rather than a promise. It does try to be honest about where each figure comes from, and to leave a figure out rather than
guess. When a figure is missing, the app uses the usual one for that kind of instrument and marks it **≈ typical**.

## Adding or correcting a model

1. Find the maker's published spec, or measure a real instrument.
2. Add or change the model in `catalogue.json`, giving lengths in the units the maker quotes them in.
3. Say where the figures come from in `source` (or in the family's `sources` if they apply to many models).
4. Leave out anything you can't source. A missing figure is shown as typical; a wrong one is trusted.
5. Raise the file's `revision` by one. Fret-works checks this repo once a day and takes up a copy with a higher
   revision than the one it has, so this is how a change reaches everyone using the app.

**Never change, reuse or remove a model's `id`.** Builders' saved progress, notes and shared links all point to it (the app
refuses a catalogue that has lost a model). A new model
takes the next unused number.

Changes come in by pull request. If you've already corrected or added models in the app (**Edit model** on the bench),
**Export** on the Instruments page saves them as a catalogue file in this same format, ready to merge into
`catalogue.json`.

## Lengths

A plain number is millimetres (unless the model declares other units, below). Text can name its unit:

| Written | Means |
| --- | --- |
| `43.05` or `"43.05 mm"` | 43.05 mm |
| `"25.5 in"` | 25½ inches (647.7 mm) |
| `"1 11/16 in"` | 1 11/16 inches (42.8625 mm) |

### The maker's units

A family or a model can say which units its maker quotes with `"units": "in"` or `"units": "mm"` (a model's own wins
over its family's). There, a plain number is in those units, so an inch-quoting maker needn't repeat `in`:

```json
{ "id": 80, "name": "Martin D-28", "units": "in", "frets": 20, "scale": 25.4, "nutWidth": "1 11/16", "radius": 16 }
```

Text that names a unit always means that unit, whatever the model's units (`"bridgeSpread": "54 mm"` in an inch model).
Without `units`, a plain number is millimetres, and the app takes the maker's units from how the scale is written.
The app shows a model's figures as its maker quotes them (a nut of 1 11/16″, with millimetres alongside) whichever units
it's set to.

A file that uses `units` must say `"version": 2`: older copies of Fret-works would read its plain numbers as
millimetres, and they leave a newer version alone.

## A model

```json
{
  "id": 3,
  "name": "Fender Stratocaster Vintage (21 Fret)",
  "frets": 21,
  "scale": "25.5 in",
  "nutWidth": "1.65 in",
  "radius": "7.25 in",
  "nutSpread": 35.56,
  "bridgeSpread": "2.22 in",
  "source": "Fender American Vintage II '57"
}
```

| Field | Required | What it is |
| --- | --- | --- |
| `id` | yes | Unique across the whole catalogue, and never changed or reused. |
| `name` | yes | Unique within its family. |
| `units` | | `in` or `mm`: the units the maker quotes, in which plain numbers are read. |
| `frets` | yes | 1 to 36. |
| `scale` | one scale or both fanned scales | Nut to saddle, for a single-scale model. |
| `bassScale`, `trebleScale` | | The two outer strings' scales on a multi-scale (fanned) model; the bass is the longer. |
| `neutralFret` | | On a fanned model, the fret that's square to the neck; 0 means the nut. |
| `pattern` | | `chromatic` (the default), `diatonic`, or `diatonicPlus` (a dulcimer with 6+ and 13+ frets). |
| `strings` | | When the model's name or family doesn't say, e.g. a 6-string bass. |
| `headless` | | `true` for a headless instrument. |
| `nutWidth` | | Board width at the nut. |
| `twelfthFretWidth` | | Board width at the 12th fret, as makers often quote it. |
| `endWidth` | | Board width at its end. |
| `radius` | | `"flat"`, one radius (`"12 in"`), or nut to end for a compound radius (`"9.5 in - 14 in"`). |
| `nutSpread` | | Centre to centre across the outer strings at the nut. |
| `bridgeSpread` | | Centre to centre across the outer strings at the bridge (the "string spacing" makers quote). |
| `shortStringFret` | | Where a short drone string starts, e.g. 5 for a 5-string banjo. |
| `stringSet` | | A string set by name, when the model isn't strung with its family's usual set. |
| `note` | | How the model varies by year or version, shown with it in the app. |
| `source` | | Where the figures come from. |

The app checks every model when it loads the file. A model with a mistake is left out, and the problem is reported by
family, model and field, e.g. `Guitar › Gibson SG: radius "12 ft" isn't a radius`.

## A family

```json
{ "id": 1, "name": "Guitar", "sources": ["Bridges: Fender's own parts …"], "models": [ … ] }
```

`sources` are notes on where the figures shared by the family's models come from.
