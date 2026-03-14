---
type: teoria
version: 2
---

# Funkcje iteracyjne

## Kiedy kolumna nie wystarczy

W rozdziałach o agregacjach, klasyfikacji i kontekście filtru wszystkie obliczenia działały na kolumnach. To wystarcza do większości raportów. Ale czasem pojawia się pytanie, które wymaga przejścia przez każdy wiersz osobno i policzenia czegoś na poziomie pojedynczego rekordu — zanim cokolwiek zostanie zagregowane.

Klasyczny przykład: chcesz obliczyć średnie wynagrodzenie ważone stażem pracy. `AVERAGE(ConvertedCompYearly)` tego nie zrobi — traktuje każdą osobę równo. Potrzebujesz przemnożyć wynagrodzenie przez staż dla każdego wiersza z osobna, zsumować te iloczyny, a dopiero potem podzielić. To nie jest operacja na kolumnie. To iteracja po tabeli.

X-funkcje to `SUM`, `AVERAGE`, `COUNT`, `MAX`, `MIN` z dopiskiem `X` — co oznacza, że zamiast kolumny przyjmują tabelę i wyrażenie ewaluowane wiersz po wierszu.

---

## Iteracja wiersz po wierszu

### Podstawowe X-funkcje

| Funkcja | Odpowiednik bez X | Różnica |
|---|---|---|
| `SUMX(tabela, wyrażenie)` | `SUM(kolumna)` | Sumuje wynik wyrażenia per wiersz |
| `AVERAGEX(tabela, wyrażenie)` | `AVERAGE(kolumna)` | Uśrednia wynik wyrażenia per wiersz |
| `COUNTX(tabela, wyrażenie)` | `COUNT(kolumna)` | Zlicza niepuste wyniki wyrażenia |
| `MAXX(tabela, wyrażenie)` | `MAX(kolumna)` | Zwraca maksymalny wynik wyrażenia |
| `MINX(tabela, wyrażenie)` | `MIN(kolumna)` | Zwraca minimalny wynik wyrażenia |

> Każda X-funkcja tworzy wewnętrzny kontekst wiersza — podczas iteracji możesz odwoływać się do wartości z bieżącego wiersza. To kontekst wiersza (*row context*), który różni się od kontekstu filtru omawianego w rozdziale o `CALCULATE`.

### RANKX

`RANKX` przyjmuje tabelę, wyrażenie i opcjonalnie kolejność — zwracając pozycję bieżącego elementu w rankingu wyliczonym dla całej tabeli.

```dax
Pozycja kraju wg mediany zarobków =
RANKX(
    ALL(survey[Country]),
    CALCULATE(MEDIAN(survey[ConvertedCompYearly])),
    ,
    DESC
)
```

---

## Kolumny kluczowe

| Kolumna | Zastosowanie |
|---|---|
| `ConvertedCompYearly` | Podstawa wyrażeń w `SUMX` / `AVERAGEX` |
| `WorkExp` | Wagi w obliczeniach ważonych |
| `YearsCode` | Alternatywna miara doświadczenia |
| `Country` | Kontekst do `RANKX` |
| `DevType` | Ranking ról zawodowych |

---