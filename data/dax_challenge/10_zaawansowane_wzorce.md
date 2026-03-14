---
type: teoria
version: 2
---

# Zaawansowane wzorce analityczne

## Miary, które wiedzą, gdzie są

W poprzednich rozdziałach każda miara była kontekstowo obojętna — liczyła to samo niezależnie od tego, co użytkownik zaznaczył na stronie raportu. `ALLSELECTED` z rozdziału o `CALCULATE` był pierwszym krokiem w innym kierunku.

Zaawansowane wzorce analityczne to miary kontekstowo-świadome: wiedzą, czy użytkownik wybrał jeden kraj czy wiele, na którym poziomie hierarchii działa wizualizacja, czy slicer jest aktywny. Pozwala to budować raporty reagujące na selekcję bez powielania miar — jeden `SELECTEDVALUE` zastępuje dziesiąt wariantów tej samej logiki.

To ostatni rozdział wyzwania. Nie dlatego, że tutaj kończy się DAX — ale dlatego, że wzorce z tego rozdziału są sensowne dopiero po opanowaniu wszystkiego, co było wcześniej.

---

## Wzorce kontekstowo-świadome

### Odczyt selekcji użytkownika

| Funkcja | Działanie |
|---|---|
| `SELECTEDVALUE(kolumna, [jeśli_wiele])` | Zwraca wartość jeśli wybrano dokładnie jedną — inaczej wartość domyślną |
| `HASONEVALUE(kolumna)` | `TRUE` jeśli w kontekście filtru jest dokładnie jedna wartość |
| `ISINSCOPE(kolumna)` | `TRUE` jeśli kolumna jest aktywnym poziomem grupowania w wizualizacji |
| `VALUES(kolumna)` | Tabela unikalnych wartości w bieżącym kontekście filtru |

### Nakładanie filtrów

| Funkcja | Działanie |
|---|---|
| `KEEPFILTERS(wyrażenie)` | Dodaje filtr zamiast go zastępować — filtry się kumulują |

> `CALCULATE` z `FILTER(ALL(...))` zastępuje istniejący filtr nowym. `KEEPFILTERS` nakłada nowy filtr na istniejący — różnica widoczna dopiero gdy na raporcie jest aktywny slicer.

### Wzorzec dynamicznego tytułu

```dax
Tytuł wykresu =
IF(
    HASONEVALUE(survey[Country]),
    "Wynagrodzenia — " & SELECTEDVALUE(survey[Country]),
    "Wynagrodzenia — wszystkie kraje"
)
```

### Wzorzec semi-additive z ISINSCOPE

```dax
Wynagrodzenie kontekstowe =
IF(
    ISINSCOPE(survey[Country]),
    MEDIAN(survey[ConvertedCompYearly]),
    CALCULATE(MEDIAN(survey[ConvertedCompYearly]), ALL(survey[Country]))
)
```

---

## Kolumny kluczowe

| Kolumna | Zastosowanie |
|---|---|
| `Country` | `SELECTEDVALUE` dla dynamicznych tytułów i etykiet |
| `DevType` | `HASONEVALUE` do warunkowego wyświetlania szczegółów |
| `Age` | `ISINSCOPE` przy hierarchiach demograficznych |
| `ConvertedCompYearly` | Metryka we wzorcach semi-additive |
| `Employment` | Filtr nakładany przez `KEEPFILTERS` |