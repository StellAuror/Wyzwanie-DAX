---
type: teoria
version: 2
---

# Kontekst filtru i CALCULATE

## Dlaczego większość miar to niekompletna odpowiedź?

Masz już segmenty. Wiesz, że junior zarabia średnio X, a senior Y. Ale teraz pojawia się trudniejsze pytanie: jaki procent polskich respondentów zarabia powyżej średniej globalnej? Albo: jak wygląda rozkład wynagrodzeń w USA w porównaniu do całego zbioru?

To pytania, które wymagają jednoczesnego obliczenia w dwóch różnych kontekstach filtru — i właśnie tutaj DAX robi coś, czego Excel nie potrafi w prosty sposób.

`CALCULATE` jest najważniejszą funkcją w DAX. Nie dlatego, że jest skomplikowana, ale dlatego, że bez niej nie możesz zrobić nic, co wykracza poza prostą agregację na aktualnie widocznych danych. Każda poważna miara — udział procentowy, porównanie do całości, obliczenie YoY — używa `CALCULATE` albo czegoś, co `CALCULATE` wywołuje wewnętrznie.

---

## Modyfikacja kontekstu filtru

`CALCULATE(wyrażenie, filtr1, filtr2, ...)` ewaluuje wyrażenie w zmodyfikowanym kontekście filtru. Modyfikatory filtrów to sedno tego rozdziału.

### Usuwanie filtrów

| Funkcja | Efekt |
|---|---|
| `ALL(tabela_lub_kolumna)` | Usuwa wszystkie filtry z tabeli lub kolumny |
| `ALLEXCEPT(tabela, kolumna1, ...)` | Usuwa filtry ze wszystkich kolumn poza wymienionymi |
| `ALLSELECTED(kolumna)` | Usuwa filtry wewnętrzne, zachowuje selekcję ze slicerów i filtrów strony |
| `REMOVEFILTERS(kolumna)` | Alias `ALL` — bardziej opisowy w intencji |

> `ALLSELECTED` jest subtelnie inny niż `ALL`. Jeśli użytkownik zaznaczył konkretne kraje na slicerze, `ALL` zignoruje tę selekcję — `ALLSELECTED` ją zachowa. Różnica, która zmienia wynik liczbowy miary.

### Typowy wzorzec — udział procentowy

```dax
% respondentów z kraju =
DIVIDE(
    COUNTROWS(survey),
    CALCULATE(COUNTROWS(survey), ALL(survey[Country]))
)
```

### Filtr dodający warunki

```dax
Seniorzy =
CALCULATE(
    COUNTROWS(survey),
    survey[WorkExp] >= 10
)
```

---

## Kolumny kluczowe

| Kolumna | Zastosowanie |
|---|---|
| `Country` | Porównanie krajów do globalnej bazy |
| `DevType` | Udział konkretnych ról w całości |
| `Employment` | Odsetek zatrudnionych na etacie vs freelancerów |
| `ConvertedCompYearly` | Wynagrodzenie powyżej/poniżej średniej globalnej |
| `RemoteWork` | Struktura trybów pracy z i bez filtru |

---