---
type: teoria
version: 2
---

# Ranking i percentyle

## Kiedy średnia kłamie

Średnie wynagrodzenie programistów w USA według tego datasetu to okolice $150k. Brzmi dobrze. Ale jeśli spojrzysz na rozkład, zobaczysz, że ta średnia jest ciągnięta przez górny ogon — kilka tysięcy osób z wynagrodzeniami powyżej $300k, $500k, $1M. Mediana jest znacząco niższa. Górny decyl to inna planeta.

Analityk, który raportuje wyłącznie średnią w zbiorach z outlierami, wprowadza w błąd — nawet jeśli technicznie liczy poprawnie. Percentyle, mediana i ranking to narzędzia, które pokazują, gdzie rzeczywiście leży większość danych.

To też rozdział, gdzie DAX wymaga precyzji: `PERCENTILE.INC` i `PERCENTILE.EXC` dają różne wyniki na skończonych zbiorach, a `RANKX` ma kilka subtelnych zachowań przy remisach i wartościach pustych, które warto znać zanim trafi się na nie w produkcji.

---

## Percentyle, mediana i ranking

### Percentyle i mediana

| Funkcja | Działanie |
|---|---|
| `MEDIAN(kolumna)` | Mediana — odpowiednik 50. percentyla |
| `MEDIANX(tabela, wyrażenie)` | Mediana wyrażenia ewaluowanego per wiersz |
| `PERCENTILE.INC(kolumna, k)` | k-ty percentyl, włącznie z wartościami brzegowymi |
| `PERCENTILE.EXC(kolumna, k)` | k-ty percentyl, z wyłączeniem wartości brzegowych |

> `PERCENTILE.INC(kolumna, 0.5)` jest równoważne `MEDIAN(kolumna)`. Różnica między `INC` a `EXC` jest zauważalna przy małych zbiorach i wartościach k bliskich 0 lub 1.

### RANKX z obsługą remisów

```dax
Ranking kraju wg mediany =
RANKX(
    ALL(survey[Country]),
    CALCULATE(MEDIAN(survey[ConvertedCompYearly])),
    ,
    DESC,
    DENSE
)
```

Czwarty argument (`ASC`/`DESC`) — kierunek rankingu. Piąty argument (`DENSE`/`SKIP`) — zachowanie przy remisach: `DENSE` daje sekwencję 1, 2, 2, 3 — `SKIP` daje 1, 2, 2, 4.

---

## Kolumny kluczowe

| Kolumna | Zastosowanie |
|---|---|
| `ConvertedCompYearly` | Główna metryka do percentyli i rankingów |
| `Country` | Wymiar rankingu geograficznego |
| `DevType` | Wymiar rankingu ról zawodowych |
| `WorkExp` | Segmentacja przed obliczeniem percentyli |
| `EdLevel` | Rozkład zarobków wg wykształcenia |

---