---
type: teoria
version: 2
---

# Zmienne i dekompozycja miar

## Kiedy formuła staje się nieczytelna

Po rozdziale o X-funkcjach miary zaczęły wyglądać jak jedno długie wyrażenie zagnieżdżone w kolejnym. `CALCULATE` wewnątrz `AVERAGEX` wewnątrz `DIVIDE` — i gdzieś w tym wszystkim ta sama wartość wyliczana trzy razy, bo nie ma gdzie jej zapamiętać.

To nie jest problem z DAX-em. To problem z tym, jak formuły są pisane bez zmiennych.

`VAR / RETURN` pozwala nazwać wyniki pośrednie i użyć ich wielokrotnie w tej samej mierze. To nie tylko kwestia czytelności — DAX ewaluuje zmienną dokładnie raz, co ma znaczenie dla wydajności w złożonych obliczeniach.

---

## Wzorzec VAR / RETURN

Każda miara ze zmiennymi ma tę samą strukturę: definicje zmiennych, a na końcu jedno wyrażenie `RETURN`, które zwraca wynik. Zmienne mogą odwoływać się do siebie nawzajem — każda kolejna może używać wcześniej zdefiniowanych.

```dax
% powyżej średniej globalnej =
VAR ŚredniaGlobalna =
    CALCULATE(
        AVERAGE(survey[ConvertedCompYearly]),
        ALL(survey)
    )
VAR ŚredniaBieżąca =
    AVERAGE(survey[ConvertedCompYearly])
VAR Różnica =
    ŚredniaBieżąca - ŚredniaGlobalna
RETURN
    DIVIDE(Różnica, ŚredniaGlobalna)
```

> Zmienne mają zakres lokalny — nie są widoczne poza miarą, w której zostały zdefiniowane. Nie można ich użyć jako kolumn w innej mierze.

Tymczasowa zmiana `RETURN` na `RETURN ŚredniaGlobalna` pozwala podejrzeć wartość pośrednią bez przepisywania całej formuły. To najszybszy sposób debugowania złożonych miar w Power BI.

---

## Kolumny kluczowe

| Scenariusz | Zmienne, które warto zdefiniować |
|---|---|
| % powyżej średniej globalnej | Średnia bieżąca, średnia globalna, różnica |
| Wynagrodzenie ważone stażem | Suma iloczynów, suma wag |
| Ranking kraju z formatowaniem | Pozycja, maksymalna pozycja, etykieta |
| Odsetek seniorów w roli | Liczba seniorów, liczba ogółem |

---