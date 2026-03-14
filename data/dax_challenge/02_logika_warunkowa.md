---
type: teoria
version: 2
---

# Logika warunkowa i klasyfikacja

## Jedna liczba ukrywa całą historię

Kiedy masz już podstawowe agregacje — sumę, średnią, wartości skrajne — szybko okazuje się, że jedna liczba dla 53 000 respondentów z całego świata, w różnym wieku, z różnym stażem i w różnych rolach, nie mówi prawie nic. Analityk, który poprzestaje na jednej średniej dla całego zbioru, dostarcza raport, którego nikt nie użyje.

Następny krok to segmentacja. Ile osób to juniorzy, a ile seniorzy? Kto zarabia poniżej mediany, a kto powyżej? Które kraje odpowiadają za outliery w kolumnie `CompTotal`? Żeby odpowiedzieć na te pytania, potrzebujesz logiki warunkowej: jeśli X, to Y, w przeciwnym razie Z.

DAX dostarcza do tego `IF` i `SWITCH` — odpowiedniki konstrukcji znanych z Excela i SQL, ale działające w kontekście modelu kolumnowego i miar.

---

## Warunki, przełączniki i obsługa błędów

Funkcje logiki warunkowej przyjmują wyrażenie logiczne i zwracają jedną z dwóch lub więcej wartości w zależności od jego wyniku.

### Logika warunkowa

| Funkcja | Działanie |
|---|---|
| `IF(warunek, jeśli_prawda, jeśli_fałsz)` | Klasyczny warunek binarny |
| `SWITCH(wyrażenie, wartość1, wynik1, ...)` | Wielowariantowy odpowiednik `IF` — czytelniejszy przy więcej niż dwóch przypadkach |
| `AND(warunek1, warunek2)` | Oba warunki muszą być spełnione |
| `OR(warunek1, warunek2)` | Wystarczy jeden z warunków |

> `SWITCH` z wyrażeniem `TRUE()` jako pierwszym argumentem działa jak elif-chain w Pythonie — każda gałąź to osobny warunek logiczny. To jeden z najczęściej używanych wzorców w praktyce.

```dax
Segment wynagrodzenia =
SWITCH(
    TRUE(),
    [ConvertedCompYearly] < 30000, "Low",
    [ConvertedCompYearly] < 80000, "Mid",
    [ConvertedCompYearly] < 150000, "High",
    "Top"
)
```

### Obsługa braków i błędów

| Funkcja | Zastosowanie |
|---|---|
| `ISBLANK(wartość)` | Sprawdza, czy wartość jest pusta lub NULL |
| `IFERROR(wyrażenie, jeśli_błąd)` | Przechwytuje błędy — np. dzielenie przez zero |

> W datasecie z ankiety braki (`BLANK`) to norma, nie wyjątek. `ISBLANK` pojawi się przy każdej kolumnie, która miała odpowiedź opcjonalną — jak `CompTotal` czy `WorkExp`.

---

## Kolumny kluczowe

| Kolumna | Typ | Zastosowanie |
|---|---|---|
| `Age` | Kategoria | Grupowanie przedziałów wiekowych |
| `WorkExp` | Liczba | Podział na juniorów / midów / seniorów |
| `ConvertedCompYearly` | Liczba | Segmentacja płacowa |
| `Employment` | Kategoria | Filtrowanie po formie zatrudnienia |
| `DevType` | Tekst (multi) | Klasyfikacja ról — uwaga: wielowartościowa |
| `RemoteWork` | Kategoria | Tryb pracy (zdalny / hybrydowy / stacjonarny) |

---