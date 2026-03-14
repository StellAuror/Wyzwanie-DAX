---
type: teoria
version: 2
---

# Modelowanie i relacje

## Tabela z 172 kolumnami to nie model danych

Przez poprzednie rozdziały pracowałeś na płaskiej tabeli — jeden wiersz to jeden respondent, 172 kolumny, wszystko w jednym miejscu. To wygodne na etapie eksploracji, ale nieefektywne jako model produkcyjny.

Kolumna `Country` powtarza tę samą wartość dziesiątki tysięcy razy. `DevType` to string wielowartościowy, który trudno filtrować. `Age` to tekst z przedziałami, który nie sortuje się naturalnie. Każda z tych rzeczy to problem, który model gwiazdy rozwiązuje raz, zamiast obchodzić go w każdej mierze osobno.

Model gwiazdy w Power BI to tabela faktów otoczona tabelami wymiarów. Relacje między nimi pozwalają `RELATED` i `RELATEDTABLE` przenosić wartości między tabelami bez pisania `FILTER` w każdej mierze z osobna.

---

## Nawigacja po relacjach

| Funkcja | Kierunek | Działanie |
|---|---|---|
| `RELATED(kolumna)` | Wiele → jeden | Pobiera wartość z tabeli po stronie jeden |
| `RELATEDTABLE(tabela)` | Jeden → wiele | Zwraca tabelę powiązanych wierszy po stronie wiele |
| `USERELATIONSHIP(kol1, kol2)` | Modyfikator w `CALCULATE` | Aktywuje nieaktywną relację na czas ewaluacji |

> Power BI pozwala na tylko jedną aktywną relację między dwiema tabelami. Jeśli potrzebujesz dwóch ścieżek, jedna musi być nieaktywna i aktywowana przez `USERELATIONSHIP` wewnątrz `CALCULATE`.

### Przykładowy model dla tego datasetu

```
DimCountry (CountryKey, CountryName, Region)
    ↓ (1:N)
FactSurvey (ResponseId, CountryKey, RoleKey, WorkExp, CompTotal, ...)
    ↑ (N:1)
DimRole (RoleKey, RoleName, RoleCategory)
```

---

## Kolumny do wydzielenia w wymiary

| Kolumna źródłowa | Tabela docelowa | Klucz |
|---|---|---|
| `Country` | `DimCountry` | `CountryKey` |
| `DevType` | `DimRole` | `RoleKey` |
| `Age` | `DimDemographic` | `AgeKey` |
| `EdLevel` | `DimDemographic` | `EdLevelKey` |
| `Employment` | `DimEmployment` | `EmploymentKey` |

---