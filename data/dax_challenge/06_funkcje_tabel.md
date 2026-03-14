---
type: teoria
version: 2
---

# Funkcje tabel

## Kiedy wynik to nie liczba, tylko lista

Do tej pory każda miara zwracała pojedynczą wartość. Ale niektóre pytania wymagają odpowiedzi w formie zestawienia: daj mi listę krajów z ich medianą wynagrodzenia i liczbą respondentów. Albo: pokaż mi top 10 ról zawodowych według średniego stażu.

DAX potrafi tworzyć tabele wirtualne — istniejące tylko podczas ewaluacji, nie przechowywane w modelu — i operować na nich jak na zwykłych tabelach. Funkcje tabel są też podstawą wielu wzorców z późniejszych rozdziałów, w tym rankingów i zaawansowanej modyfikacji kontekstu filtru.

---

## Tworzenie i transformacja tabel

### Agregacja i grupowanie

| Funkcja | Działanie |
|---|---|
| `SUMMARIZE(tabela, kol_grupująca, ..., nazwa, wyrażenie)` | Grupuje tabelę i dodaje kolumny agregatów |
| `ADDCOLUMNS(tabela, nazwa, wyrażenie, ...)` | Dodaje kolumny do istniejącej tabeli bez grupowania |
| `SELECTCOLUMNS(tabela, nazwa, wyrażenie, ...)` | Tworzy nową tabelę z wybranych lub obliczonych kolumn |

> `SUMMARIZE` ma znane ograniczenie: wyrażenia agregujące wewnątrz niej działają w kontekście wiersza, nie filtru. Bezpieczniejszy wzorzec to `ADDCOLUMNS(SUMMARIZE(...), nazwa, CALCULATE(...))`.

### Filtrowanie i selekcja

| Funkcja | Działanie |
|---|---|
| `FILTER(tabela, warunek)` | Podzbiór wierszy spełniających warunek |
| `TOPN(n, tabela, wyrażenie, kolejność)` | n wierszy o najwyższej wartości wyrażenia |
| `VALUES(kolumna)` | Unikalne wartości kolumny w aktualnym kontekście filtru |
| `DISTINCT(kolumna)` | Unikalne wartości — ignoruje kontekst filtru |

---

## Kolumny kluczowe

| Kolumna | Zastosowanie |
|---|---|
| `Country` | Grupowanie geograficzne |
| `DevType` | Grupowanie po rolach |
| `ConvertedCompYearly` | Metryka w tabelach zestawień |
| `WorkExp` | Drugi wymiar w zestawieniach |
| `Employment` | Filtr typu zatrudnienia |

Przykładowe pytanie dla `TOPN`: top 10 krajów według mediany rocznego wynagrodzenia wśród respondentów z co najmniej 5-letnim stażem.

---