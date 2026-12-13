# Value chain, 28 oktober 2026

Aangevuld op 13 december 2026: uurkost van €30 naar €10, alles herrekend, modellen verduidelijkt en omslagpunt toegevoegd.

| Schakel | Waarde | Bron |
|---|---|---|
| Zonder tool | Ingrediënten zelf bekijken en recepten vergelijken: ongeveer 5 min (300 s) per keer | eigen schatting, niet gemeten |
| Score | 3 op 5; foutmarge 3–3 op 5, n = 5, 3 runs, GPT-6 Instant | `build/foutmarge.md` |
| Met tool | 10 s draaien + 5 s nakijken + 40% fouten × 300 s herstellen = 135 s = 2 min 15 s | eigen schatting; foutmarge |
| Winst per taak | 300 s − 135 s = 165 s = 2 min 45 s | berekening |
| Volume | 3 keer per week × 52 weken = 156 taken per jaar | eigen aanname |
| Uren gewonnen | 156 × 165 s = 429 min = 7,15 uur per jaar | berekening |
| Uurkost | €10 per uur | eigen aanname; in week 5 was dit €30 |
| Waarde | 7,15 × €10 = €71,50 per jaar | berekening |
| Kost van de tool | 156 × €0,02496 (afgerond €0,025) = €3,89 per jaar | `build/kosten.md`; GPT-5.6 Terra, medium |
| Netto | €71,50 − €3,89 = €67,61 per jaar | berekening |
| Bereik | Bij de laagste én hoogste score (3/5): €67,61 per jaar | foutmarge is 3–3/5 |
| Zwakste cijfer | De 5 minuten zonder tool is geschat. Als dit maar 2 min 30 s is, wordt het netto €28,61 per jaar. | berekening hieronder |
| Omslagpunt | De tool loont vanaf ongeveer 40 s zonder tool. | berekening hieronder |

## Als het zwakste cijfer fout is

Bij 2 min 30 s (150 s) zonder tool:

- Met tool: 10 s + 5 s + 40% × 150 s = 75 s.
- Winst: 150 s − 75 s = 75 s per keer. Dat is 156 × 75 s = 3,25 uur per jaar.
- Netto: 3,25 × €10 − €3,89 = €32,50 − €3,89 = €28,61 per jaar.

## Omslagpunt

- De tool spaart 60% van de tijd zonder tool uit, want bij 40% fouten moet ik opnieuw zoeken.
- Daar gaat 15 s af (draaien en nakijken) en 9 s toolkost: €0,025 aan €10 per uur is 9 s werk.
- 0,6 × tijd zonder tool > 24 s, dus tijd zonder tool > 40 s.

Mijn schatting van 5 minuten is 7,5 keer zo lang als dit omslagpunt.

## Twee modellen

De score is gemeten op GPT-6 Instant, de kost op GPT-5.6 Terra, medium. Het netto bedrag combineert dus twee modellen. De kost op GPT-6 Instant is niet gemeten.
