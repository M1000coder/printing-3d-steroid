# 🖨️ 3D Printing Steroid

**Filament, time and print cost before you slice.**

Twelve calculators with real formulas, live results, favourites, copyable summaries and JSON import/export — in one file that runs entirely in your browser. Built for makers and 3D-printing hobbyists who want the number now, not another account.

![3D Printing Steroid](assets/hero.svg)

## Try it

Open `index.html`, or use the live page: https://m1000coder.github.io/printing-3d-steroid/

Pick a tool, type your numbers, read the result. Star your favourites; they are remembered on this device only.

## The 12 tools

- **Filament length** (metres)
- **Filament cost** (€)
- **Print cost total** (€)
- **Print time estimate** (hours)
- **Scale volume factor** (x volume)
- **Scaled weight** (g)
- **Spool prints left** (prints)
- **Layer count** (layers)
- **Infill weight saving** (g saved)
- **Nozzle flow max** (mm³/s)
- **Failure cost risk** (€ expected)
- **Sell price with margin** (€)

## Honest limits

- Estimates from standard formulas and the assumptions shown in each field — verify critical values (safety, health, money) before acting.
- Nothing is uploaded: no account, no tracking, works offline after first load.
- Data lives in your browser's localStorage; export JSON to keep a copy.

## Run the tests

```bash
node tests/test.js
```
