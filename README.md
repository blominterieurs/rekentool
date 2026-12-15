# Blom Rekentool

Losse rekentool van Blom. Eén pagina (`index.html`), zonder inlog en zonder database.

## Stoflengte op een rol

Berekent hoeveel strekkende meter stof er nog op een rol zit, zonder de rol af te wikkelen.

Invoer:

- Buitendiameter stofrol (cm)
- Buitendiameter kartonnen koker (cm)
- Gemeten stofdikte (mm) en het aantal lagen waarover is gemeten (standaard 10)

Formule, met D en d in cm en t (dikte van één laag) in mm:

```
L = π × (D² − d²) / (40 × t)
```

In Excel: `=PI()*(A2^2-B2^2)/(40*C2)`

De breedte van de rol doet er niet toe. De uitkomst is een schatting vanwege rolspanning en samendrukking van de stof.

## Gebruiken

Open `index.html` in een browser. Er is niets te installeren.
