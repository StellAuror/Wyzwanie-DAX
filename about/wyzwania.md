# Wyzwania DAX

Plik zawiera treści wyzwań do poszczególnych obszarów tematycznych.
Każde wyzwanie jest samodzielne — można je rozwiązać w Power BI Desktop w pliku `DAX-Sandbox.pbip`.

Poziomy trudności: ⭐ początkujący · ⭐⭐ średni · ⭐⭐⭐ średniozaawansowany

---

# 1. Funkcje agregujące

---

## ⭐ Ile osób wzięło udział w ankiecie?

Tabela `f_Respondents` ma jeden wiersz na każdego respondenta. Żadna kolumna nie przechowuje liczby odpowiedzi — tę wartość trzeba wyliczyć.

**Zadanie**

W tabeli `_Measures` stwórz cztery miary i wyświetl je na kartach (*Card*):

```dax
Liczba respondentów =
COUNTROWS(f_Respondents)

Respondenci z wynagrodzeniem =
COUNT(f_Respondents[ConvertedCompYearly])

Respondenci ze stażem =
COUNT(f_Respondents[WorkExp])

Unikalne kraje =
DISTINCTCOUNT(f_Respondents[Country])
```

**Pytania do przemyślenia**

1. `COUNTROWS` vs `COUNT` — dlaczego te dwie miary dają różny wynik? Co oznacza różnica między nimi w kontekście `ConvertedCompYearly`?
2. Ile respondentów *nie podało* wynagrodzenia? Czy potrzebujesz nowej miary, czy wystarczy matematyka?
3. `DISTINCTCOUNT(f_Respondents[Country])` daje 178 — ale `d_Country` też ma 178 wierszy. Czy `DISTINCTCOUNT` na tabeli faktów zawsze da taki sam wynik jak `COUNTROWS` na wymiarze?

---

## ⭐ Statystyki wynagrodzeń

Kolumna `f_Respondents[ConvertedCompYearly]` zawiera roczne zarobki przeliczone na USD (dla respondentów, którzy je ujawnili). To główna metryka liczbowa całego datasetu.

**Zadanie**

Stwórz miary agregujące wynagrodzenia i porównaj je na jednej stronie raportu:

```dax
Śr. wynagrodzenie =
AVERAGE(f_Respondents[ConvertedCompYearly])

Maks. wynagrodzenie =
MAX(f_Respondents[ConvertedCompYearly])

Min. wynagrodzenie =
MIN(f_Respondents[ConvertedCompYearly])

Suma wynagrodzeń =
SUM(f_Respondents[ConvertedCompYearly])
```

Dodaj do raportu slicer `d_Country[Country]` i zaznacz Polskę. Obserwuj jak zmieniają się wartości.

**Pytania do przemyślenia**

1. Śr. wynagrodzenie globalne wynosi ~$86k. A ile wynosi środkowe (mediana)? Jak je policzyć? Która wartość lepiej reprezentuje "typowe" zarobki — i dlaczego?
2. `MAX` i `MIN` wynagrodzenia — czy te wartości wyglądają wiarygodnie? Jak duże jest maksimum? Co może je powodować?
3. Czy `SUM(ConvertedCompYearly)` ma sens jako miara biznesowa w tym datasecie? W jakim kontekście byłaby użyteczna, a kiedy myląca?

---

## ⭐ Bezpieczne dzielenie — DIVIDE

Dzielenie przez zero w DAX powoduje błąd lub `BLANK`. `DIVIDE` obsługuje ten przypadek bez `IFERROR`.

**Zadanie**

Porównaj trzy sposoby obliczenia średniego wynagrodzenia per respondent z wynagrodzeniem:

```dax
Avg (operator) =
SUM(f_Respondents[ConvertedCompYearly]) / COUNT(f_Respondents[ConvertedCompYearly])

Avg (DIVIDE) =
DIVIDE(
    SUM(f_Respondents[ConvertedCompYearly]),
    COUNT(f_Respondents[ConvertedCompYearly])
)

Avg (zero fallback) =
DIVIDE(
    SUM(f_Respondents[ConvertedCompYearly]),
    COUNT(f_Respondents[ConvertedCompYearly]),
    0
)
```

Wyświetl w tabeli z `d_Country[Country]`. Znajdź kraj, w którym żaden respondent nie podał wynagrodzenia — co zwróci każda z miar?

**Pytania do przemyślenia**

1. Kiedy `DIVIDE` bez trzeciego argumentu zwraca `BLANK`, a kiedy `0`? Dlaczego `BLANK` jest lepszą domyślną wartością niż `0` w większości wizualizacji Power BI?
2. Czy `Avg (operator)` i `Avg (DIVIDE)` zawsze dają ten sam wynik (tam gdzie mianownik > 0)? Sprawdź na kilku krajach.
3. Zaproponuj sytuację, w której trzeci argument `DIVIDE` powinien być `0`, a nie `BLANK`.

---

## ⭐⭐ Agregacje w przekroju wielu wymiarów

Agregacje nabierają sensu dopiero w kontekście. Średni staż zawodowy wynosi ~13 lat globalnie — ale jak wygląda per poziom wykształcenia i per tryb pracy?

**Zadanie**

Stwórz miary:

```dax
Śr. staż (lata) =
AVERAGE(f_Respondents[WorkExp])

Śr. lata kodowania =
AVERAGE(f_Respondents[YearsCode])

Mediana wynagrodzenia =
MEDIAN(f_Respondents[ConvertedCompYearly])
```

Umieść wszystkie trzy w wizualizacji *Matrix*:
- Wiersze: `d_EdLevel[EdLevel]`
- Kolumny: `d_RemoteWork[RemoteWork]`
- Włącz sumy wierszy i kolumn

**Pytania do przemyślenia**

1. Który poziom wykształcenia ma najwyższą medianę wynagrodzenia? Czy wynik jest intuicyjny?
2. Sumy w wierszach i kolumnach — są to proste sumy wartości z komórek, czy ponowne obliczenie agregacji na całym przedziale danych? Skąd wiesz?
3. Komórki z `NA` w `d_RemoteWork` — dlaczego nie są puste? Co reprezentuje `NA` w tym wymiarze?

---

## ⭐⭐⭐ COUNTROWS vs DISTINCTCOUNT — respondenci a różnorodność

`COUNTROWS` liczy wiersze. `DISTINCTCOUNT` liczy unikalne wartości kolumny. Oba działają na tej samej tabeli, ale odpowiadają na zupełnie inne pytania — i łatwo je pomylić, gdy wynikiem jest ta sama liczba.

**Zadanie**

Stwórz miary:

```dax
Respondenci ogółem =
COUNTROWS(f_Respondents)

Unikalne kraje =
DISTINCTCOUNT(f_Respondents[Country])

Unikalne branże =
DISTINCTCOUNT(f_Respondents[Industry])

Współczynnik różnorodności krajów =
DIVIDE(
    DISTINCTCOUNT(f_Respondents[Country]),
    COUNTROWS(f_Respondents)
)
```

Wyświetl wszystkie cztery miary w wizualizacji *Matrix*:
- Wiersze: `d_OrgSize[OrgSize]`
- Wartości: wszystkie cztery miary

**Pytania do przemyślenia**

1. Dla największych organizacji (10 000+): ile respondentów i ile unikalnych krajów? Czy `Współczynnik różnorodności krajów` rośnie czy maleje wraz z wielkością organizacji?
2. Globalna wartość `Unikalne kraje` to 178. Uruchom `COUNTROWS(d_Country)` jako miarę — czy wynik jest taki sam? Dlaczego `d_Country` ma dokładnie tyle wierszy co `DISTINCTCOUNT` z tabeli faktów?
3. Zmień oś wierszy na `d_EdLevel[EdLevel]`. Który poziom wykształcenia ma najwyższy `Współczynnik różnorodności krajów`? Co to może oznaczać?

---

# 2. Logika warunkowa i klasyfikacja

---

## ⭐ Segment stażowy

Kolumna `f_Respondents[WorkExp]` zawiera liczbę lat doświadczenia zawodowego (typ `int`). Duża część respondentów nie udzieliła odpowiedzi — kolumna ma wartość `BLANK`.

**Zadanie**

W tabeli `f_Respondents` stwórz kolumnę kalkulowaną `Seniority` według poniższego schematu:

| WorkExp | Segment |
|---|---|
| BLANK | `"Nie podano"` |
| 0–1 | `"Junior"` |
| 2–5 | `"Mid"` |
| 6–10 | `"Senior"` |
| ≥ 11 | `"Lead"` |

Użyj `SWITCH(TRUE(), ...)`. Obsłuż `BLANK` **jako pierwszy warunek** — przed porównaniami numerycznymi.

Następnie stwórz miarę zliczającą respondentów per segment i wyświetl wyniki w *Bar Chart*.

**Pytania do przemyślenia**

1. Co stanie się, jeśli pominiesz obsługę `BLANK` i wpiszesz ją jako ostatni przypadek? Przetestuj.
2. Zamień kolejność gałęzi — wstaw warunek `"Lead"` przed `"Junior"`. Czy wynik się zmienia? Dlaczego kolejność ma znaczenie w `SWITCH(TRUE(), ...)`?
3. Ile osób trafia do kategorii `"Lead"` (> 10 lat stażu)? Czy to więcej, czy mniej niż spodziewałeś się?

---

## ⭐ Odsetek respondentów bez podanego wynagrodzenia

Kolumna `f_Respondents[ConvertedCompYearly]` zawiera roczne wynagrodzenie przeliczone na USD. Duża część respondentów nie ujawniła zarobków — kolumna ma wartość `BLANK`.

**Zadanie**

Stwórz dwie miary w `_Measures`:

```dax
Bez wynagrodzenia =
CALCULATE(
    COUNTROWS(f_Respondents),
    ISBLANK(f_Respondents[ConvertedCompYearly])
)

% bez wynagrodzenia =
DIVIDE([Bez wynagrodzenia], COUNTROWS(f_Respondents))
```

Wyświetl obie na kartach (*Card*). Jaki procent respondentów nie podał wynagrodzenia?

**Pytania do przemyślenia**

1. Czy `ISBLANK(f_Respondents[ConvertedCompYearly])` jako argument filtra w `CALCULATE` działa tak samo jak `f_Respondents[ConvertedCompYearly] = BLANK()`? Sprawdź.
2. Dodaj do raportu slicer `d_Country[Country]` i zaznacz Polskę. Jak zmienił się `% bez wynagrodzenia`? Czy to zaskakujące?
3. Napisz analogiczną miarę dla `WorkExp`. Który wymiar ma wyższy odsetek braków?

---

## ⭐⭐ Klasyfikacja wielowymiarowa (AND)

Samo doświadczenie zawodowe (`WorkExp`) nie odróżnia specjalisty od managera. Kolumna `f_Respondents[ICorPM]` rozróżnia *Individual Contributor* od *People Manager* (i kilku pominiętych w ankiecie).

**Zadanie**

W `f_Respondents` stwórz kolumnę kalkulowaną `Profil respondenta` łączącą dwa wymiary:

| WorkExp | ICorPM | Profil |
|---|---|---|
| ≥ 10 lat | `"Individual contributor"` | `"Senior IC"` |
| ≥ 10 lat | `"People manager"` | `"Senior PM"` |
| 2–9 lat | `"Individual contributor"` | `"Mid IC"` |
| 2–9 lat | `"People manager"` | `"Mid PM"` |
| < 2 lata | *dowolny* | `"Junior"` |
| BLANK w którymkolwiek | — | `"Nie dotyczy"` |

Użyj `SWITCH(TRUE(), ...)` z `AND()` lub operatora `&&`. Pamiętaj: sprawdzaj `BLANK` *przed* porównaniami.

Wyświetl rozkład w *Bar Chart* posortowanym malejąco.

**Pytania do przemyślenia**

1. Ile osób trafia do `"Senior PM"`? Sprawdź proporcje: czy managerów jest więcej wśród juniorów czy seniorów?
2. Czy kolejność gałęzi ma znaczenie, gdy warunki wzajemnie się wykluczają? A co jeśli nakładasz je celowo (np. `WorkExp >= 10` przed `WorkExp >= 2`)?

---

## ⭐⭐ Miara dinamiczna z IF — kontekst zarobkowy

Kolumna kalkulowana ma stały wynik dla każdego wiersza. Miara obliczana jest w bieżącym kontekście filtru — gdy użytkownik zmienia slicer, miara zmienia się razem z nim.

**Zadanie**

Stwórz miarę `Kontekst zarobkowy`, która porównuje medianę wynagrodzenia w bieżącym kontekście filtru z medianą globalną:

```dax
Kontekst zarobkowy =
VAR MedianaBiezaca =
    MEDIAN(f_Respondents[ConvertedCompYearly])
VAR MedianaGlobalna =
    CALCULATE(
        MEDIAN(f_Respondents[ConvertedCompYearly]),
        ALL(f_Respondents)
    )
RETURN
IF(
    ISBLANK(MedianaBiezaca),
    "Brak danych",
    IF(
        MedianaBiezaca > MedianaGlobalna,
        "Powyżej mediany globalnej",
        "Poniżej mediany globalnej"
    )
)
```

Umieść miarę w tabeli z `d_Country[Country]` i dodaj drugą kolumnę z `MEDIAN(f_Respondents[ConvertedCompYearly])` dla porównania.

**Pytania do przemyślenia**

1. Ile krajów wyświetla `"Powyżej mediany globalnej"`? Czy to ~50% z 178 krajów? Dlaczego może być mniej?
2. Co zwróci `Kontekst zarobkowy` dla wiersza *Total* tabeli (jeśli włączysz sumy)? Sprawdź.
3. Zastąp `ALL(f_Respondents)` przez `ALL(d_Country)` — czy mediana globalna się zmienia?

---

## ⭐⭐⭐ SWITCH zamiast łańcucha IF — tryb pracy × rola

Model zawiera tryby pracy (`d_RemoteWork`) z 6 wartościami i role (`d_ICorPM`) z 3 wartościami. Kombinacja obu tworzy 18 możliwych przypadków — `SWITCH(TRUE(), ...)` okazuje się czytelniejszy niż zagnieżdżone `IF`.

**Zadanie**

Stwórz kolumnę kalkulowaną `Tryb × Rola` w `f_Respondents` według poniższego mapowania (uproszczone — obie wersje hybrydowe traktuj jako `"Hybrydowy"`):

| RemoteWork | ICorPM | Wynik |
|---|---|---|
| `"Remote"` | `"Individual contributor"` | `"Zdalny IC"` |
| `"Remote"` | `"People manager"` | `"Zdalny PM"` |
| `"In-person"` | `"Individual contributor"` | `"Stacjonarny IC"` |
| `"In-person"` | `"People manager"` | `"Stacjonarny PM"` |
| zawiera `"Hybrid"` | `"Individual contributor"` | `"Hybrydowy IC"` |
| zawiera `"Hybrid"` | `"People manager"` | `"Hybrydowy PM"` |
| *pozostałe* | — | `"Inne / NA"` |

Dla warunku `"zawiera Hybrid"` użyj `CONTAINSSTRING(f_Respondents[RemoteWork], "Hybrid")` jako jednej z gałęzi `SWITCH(TRUE(), ...)`.

**Pytania do przemyślenia**

1. Który segment dominuje w danych? Czy wynik jest spójny z tabelą `d_RemoteWork` w pliku `about/dimensions.md`?
2. Jak duży jest segment `"Inne / NA"`? Co go wypełnia?
3. Czy można napisać tę samą logikę bez `CONTAINSSTRING` — wyłącznie przez literalne wartości? Kiedy `CONTAINSSTRING` jest tu potrzebne?

---

# 3. Kontekst filtru i CALCULATE

---

## ⭐ Procentowy udział kraju

Klasyczny i najczęściej pisany wzorzec `CALCULATE` — udział procentowy podzbioru w całości przez usunięcie filtra jednej kolumny.

**Zadanie**

Stwórz miarę `% respondentów`:

```dax
% respondentów =
DIVIDE(
    COUNTROWS(f_Respondents),
    CALCULATE(COUNTROWS(f_Respondents), ALL(d_Country))
)
```

Wyświetl w tabeli z `d_Country[Country]`. Sprawdź, czy kolumna sumuje się do 100%.

**Pytania do przemyślenia**

1. Dlaczego użyto `ALL(d_Country)` zamiast `ALL(f_Respondents[Country])`? Spróbuj obu wersji — czy dają ten sam wynik?
2. Dodaj na stronie slicer `d_Country[Country]` i zaznacz 5 krajów. Jak zmieniły się wartości procentowe? Czy nadal sumują się do 100%?

---

## ⭐ Filtr warunkowy w CALCULATE

`CALCULATE` nie tylko usuwa filtry — może też *dodawać* nowe, zawężając kontekst do wybranego podzbioru.

**Zadanie**

Stwórz dwie miary:

```dax
Zatrudnieni =
CALCULATE(
    COUNTROWS(f_Respondents),
    d_Employment[Employment] = "Employed"
)

% zatrudnionych =
DIVIDE([Zatrudnieni], COUNTROWS(f_Respondents))
```

Wyświetl obie w tabeli z `d_Country[Country]`. Posortuj malejąco po `% zatrudnionych`.

**Pytania do przemyślenia**

1. Mianownik `% zatrudnionych` to `COUNTROWS(f_Respondents)` — ile wynosi dla Polski, gdy na stronie nie ma żadnego innego filtra? A gdy dodasz slicer na `d_EdLevel`?
2. Czy miara `Zatrudnieni` różni się od zwykłego filtrowania tabeli przez slicer na `d_Employment[Employment] = "Employed"`? Kiedy zachowują się inaczej?
3. Zmień filtr na `NOT(d_Employment[Employment] = "Employed")` — sprawdź składnię i wynik.

---

## ⭐⭐ ALL kontra ALLSELECTED

`ALL` ignoruje *wszystkie* zewnętrzne filtry, w tym selekcję ze slicerów. `ALLSELECTED` zachowuje filtry ze slicerów i filtrów strony, ale usuwa wewnętrzny kontekst wiersza wizualizacji.

**Zadanie**

Stwórz dwie miary:

```dax
% (ALL) =
DIVIDE(
    COUNTROWS(f_Respondents),
    CALCULATE(COUNTROWS(f_Respondents), ALL(d_Country))
)

% (ALLSELECTED) =
DIVIDE(
    COUNTROWS(f_Respondents),
    CALCULATE(COUNTROWS(f_Respondents), ALLSELECTED(d_Country))
)
```

Następnie:
1. Dodaj slicer `d_Country[Country]` i zaznacz **5 dowolnych krajów**.
2. Wyświetl obie miary w tabeli z `d_Country[Country]`.

**Pytania do przemyślenia**

1. Która miara sumuje się do 100% dla zaznaczonych 5 krajów? Dlaczego ta a nie tamta?
2. Usuń selekcję w slicerze (wszystkie kraje odznaczone). Czy obie miary dają teraz ten sam wynik?
3. W jakich sytuacjach raportowych `ALLSELECTED` jest właściwym wyborem, a kiedy `ALL`?

---

## ⭐⭐ Respondenci powyżej globalnej mediany wynagrodzeń

Mediana globalna musi być obliczona *poza* kontekstem filtra per kraj. Dopiero wtedy można porównać z nią wynagrodzenie każdego respondenta w kontekście bieżącego filtra.

**Zadanie**

Stwórz miarę zliczającą respondentów z wynagrodzeniem powyżej mediany globalnej:

```dax
Powyżej globalnej mediany =
VAR MedianaGlobalna =
    CALCULATE(
        MEDIAN(f_Respondents[ConvertedCompYearly]),
        ALL(f_Respondents)
    )
RETURN
    CALCULATE(
        COUNTROWS(f_Respondents),
        f_Respondents[ConvertedCompYearly] > MedianaGlobalna
    )
```

Wyświetl w tabeli z `d_Country[Country]` obok miary `Respondenci`. Dobierz kolumny by zobaczyć procent.

**Pytania do przemyślenia**

1. Dla ilu respondentów globalnie warunek jest spełniony? Czy to ~50%? Dlaczego może się różnić od połowy?
2. Dlaczego `MedianaGlobalna` jest zdefiniowana jako `VAR`, a nie bezpośrednio w `CALCULATE`? Spróbuj przepisać bez zmiennej — co się stanie z wydajnością i czytelnością?
3. Który kraj ma najwyższy *odsetek* respondentów powyżej globalnej mediany?

---

## ⭐⭐⭐ ALLEXCEPT — zachowaj jeden wymiar, usuń resztę

`ALLEXCEPT(tabela, kolumna)` usuwa wszystkie filtry z tabeli *poza* wymienionymi kolumnami. Pozwala to zbudować miarę, której mianownik zachowuje jeden wymiar i ignoruje wszystkie inne.

**Zadanie**

Stwórz miarę:

```dax
% w grupie zatrudnienia =
DIVIDE(
    COUNTROWS(f_Respondents),
    CALCULATE(
        COUNTROWS(f_Respondents),
        ALLEXCEPT(f_Respondents, f_Respondents[Employment])
    )
)
```

Wyświetl w wizualizacji *Matrix*:
- Wiersze: `d_Country[Country]`
- Kolumny: `d_Employment[Employment]`
- Wartości: `% w grupie zatrudnienia`

Włącz wiersz *Totals* dla kolumn.

**Pytania do przemyślenia**

1. Która oś — wiersze (kraje) czy kolumny (typy zatrudnienia) — sumuje się do 100%? Dlaczego?
2. Co zmienić w formule, by to *wiersze* (kraje) sumowały się do 100%?
3. Czym różni się `ALLEXCEPT(f_Respondents, f_Respondents[Employment])` od `ALL(d_Country)`? Kiedy dają ten sam wynik, a kiedy różny?
