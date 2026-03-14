# Wyzwania DAX — część 3

Poziomy trudności: ⭐ początkujący · ⭐⭐ średni · ⭐⭐⭐ średniozaawansowany

---

# 7. Funkcje tabel

---

## ⭐ VALUES kontra DISTINCT — kontekst ma znaczenie

`VALUES(kolumna)` zwraca unikalne wartości w **bieżącym kontekście filtru**. `DISTINCT(kolumna)` zawsze ignoruje kontekst filtru i zwraca unikalne wartości z całej tabeli. Różnica wychodzi dopiero, gdy na stronie działa slicer lub filtr.

**Zadanie**

Stwórz dwie miary i wyświetl je w tabeli z `d_Country[Country]`:

```dax
Branże w kontekście =
COUNTROWS(VALUES(f_Respondents[Industry]))

Branże globalnie =
COUNTROWS(DISTINCT(f_Respondents[Industry]))
```

Dodaj slicer `d_Country[Country]` i zaznacz Polskę.

**Pytania do przemyślenia**

1. `Branże globalnie` jest taka sama dla każdego kraju w tabeli — dlaczego? Ile wynosi?
2. `Branże w kontekście` zmienia się per kraj. Który kraj ma najmniej unikalnych branż? Co to oznacza?
3. Usuń slicer i posortuj tabelę po `Branże w kontekście` rosnąco. Czy jest jakaś korelacja między liczbą unikalnych branż a liczbą respondentów? Sprawdź przez dodanie miary `Respondenci = COUNTROWS(f_Respondents)`.

---

## ⭐ FILTER — wirtualny podzbiór jako argument

`FILTER(tabela, warunek)` nie modyfikuje modelu — tworzy tymczasową tabelę istniejącą tylko podczas ewaluacji. Jest często używana jako argument dla innych funkcji zamiast dodawania filtrów do `CALCULATE`.

**Zadanie**

Stwórz miary porównujące dwa podejścia do zliczania respondentów z wysokim wynagrodzeniem:

```dax
Top earners (CALCULATE) =
CALCULATE(
    COUNTROWS(f_Respondents),
    f_Respondents[ConvertedCompYearly] >= 150000
)

Top earners (FILTER) =
COUNTROWS(
    FILTER(
        f_Respondents,
        f_Respondents[ConvertedCompYearly] >= 150000
    )
)

% top earners =
DIVIDE([Top earners (CALCULATE)], COUNTROWS(f_Respondents))
```

Wyświetl wszystkie trzy w tabeli z `d_Country[Country]`.

**Pytania do przemyślenia**

1. `Top earners (CALCULATE)` i `Top earners (FILTER)` powinny dawać ten sam wynik — czy dają? W jakich sytuacjach te dwa podejścia mogą się różnić?
2. `FILTER` wewnątrz `COUNTROWS` vs `FILTER` jako argument `CALCULATE` — który zapis jest czytelniejszy? Który jest zalecany jako dobra praktyka?
3. Zmień próg z `150000` na `MEDIAN(f_Respondents[ConvertedCompYearly])` w wersji z `FILTER`. Co to oznacza dla ewaluacji — czy mediana jest obliczana raz czy per wiersz?

---

## ⭐⭐ TOPN — top kraje jako zbiór

`TOPN(n, tabela, wyrażenie, kolejność)` zwraca tabelę n wierszy o najwyższej wartości wyrażenia. Użyta wewnątrz miary pozwala sprawdzić, czy bieżący element należy do top N, albo policzyć respondentów skupionych w najlepszych krajach.

**Zadanie**

Stwórz trzy miary:

```dax
Mediana wynagrodzenia =
MEDIAN(f_Respondents[ConvertedCompYearly])

Czy top 15 wg mediany =
VAR Top15 =
    TOPN(
        15,
        FILTER(ALL(d_Country), CALCULATE(COUNTROWS(f_Respondents)) >= 50),
        CALCULATE(MEDIAN(f_Respondents[ConvertedCompYearly])),
        DESC
    )
RETURN
IF(COUNTROWS(INTERSECT(VALUES(d_Country[Country]), Top15)) > 0, "Top 15", BLANK())

Respondenci w top 15 =
VAR Top15 =
    TOPN(
        15,
        FILTER(ALL(d_Country), CALCULATE(COUNTROWS(f_Respondents)) >= 50),
        CALCULATE(MEDIAN(f_Respondents[ConvertedCompYearly])),
        DESC
    )
RETURN
CALCULATE(COUNTROWS(f_Respondents), KEEPFILTERS(d_Country[Country] IN Top15))
```

Wyświetl `Czy top 15 wg mediany` i `Mediana wynagrodzenia` w tabeli z `d_Country[Country]`. Dodaj `Respondenci w top 15` na karcie.

**Pytania do przemyślenia**

1. Dlaczego `TOPN` filtruje wyłącznie kraje z ≥ 50 respondentami przed wybraniem top 15? Co stałoby się bez tego filtru?
2. `Respondenci w top 15` jako globalna karta — jaki procent respondentów mieszka w tych 15 krajach? Czy to > 50%?
3. Zmień 15 na 5. Czy Polska wchodzi do top 5?

---

## ⭐⭐ ADDCOLUMNS + SUMMARIZE — bezpieczny wzorzec grupowania

`SUMMARIZE(tabela, kol_grupująca, ...)` tworzy tabelę ze zdeduplikowanymi wartościami. Wyrażenia agregujące **wewnątrz** `SUMMARIZE` działają w niewłaściwym kontekście. Bezpieczny wzorzec to `ADDCOLUMNS(SUMMARIZE(...), "Metryka", CALCULATE(...))`.

**Zadanie**

Stwórz miarę zliczającą, ile krajów ma medianę wynagrodzenia powyżej globalnej mediany:

```dax
Krajów powyżej globalnej mediany =
VAR MedianaGlobalna =
    CALCULATE(
        MEDIAN(f_Respondents[ConvertedCompYearly]),
        ALL(f_Respondents)
    )
VAR TabelaKrajow =
    ADDCOLUMNS(
        FILTER(ALL(d_Country), CALCULATE(COUNTROWS(f_Respondents)) >= 30),
        "Mediana", CALCULATE(MEDIAN(f_Respondents[ConvertedCompYearly]))
    )
VAR KrajePowyżej =
    FILTER(TabelaKrajow, [Mediana] > MedianaGlobalna)
RETURN
    COUNTROWS(KrajePowyżej)
```

Wyświetl na karcie (*Card*). Następnie zmień `RETURN` na `RETURN COUNTROWS(TabelaKrajow)` — ile krajów spełnia próg 30 respondentów?

**Pytania do przemyślenia**

1. Dlaczego `CALCULATE(MEDIAN(...))` jest potrzebne wewnątrz `ADDCOLUMNS`, a nie samo `MEDIAN(...)`? Co oznacza "kontekst wiersza" w tabeli wirtualnej?
2. Usuń `FILTER(..., COUNTROWS >= 30)` — jak bardzo zmienia się wynik? Co go zaburza?
3. Zastąp `ADDCOLUMNS(FILTER(ALL(d_Country), ...), ...)` przez `ADDCOLUMNS(ALL(d_Country), ...)` — czy wynik się zmienia po dodaniu slicera `d_Country[Country]` na stronie?

---

## ⭐⭐⭐ Tabela kalkulowana — zestawienie krajów

Funkcje tabel mogą być użyte do tworzenia **tabeli kalkulowanej** — trwałej tabeli w modelu, obliczanej raz przy odświeżeniu, widocznej jak każda inna tabela. To odpowiednik wirtualnej tabeli, ale zapisany w modelu.

**Zadanie**

Stwórz tabelę kalkulowaną `Zestawienie krajów` (w Power BI: *Wprowadź dane* → *Nowa tabela*):

```dax
Zestawienie krajów =
ADDCOLUMNS(
    FILTER(
        ALL(d_Country),
        CALCULATE(COUNTROWS(f_Respondents)) >= 100
    ),
    "Liczba respondentów",  CALCULATE(COUNTROWS(f_Respondents)),
    "Mediana comp",         CALCULATE(MEDIAN(f_Respondents[ConvertedCompYearly])),
    "Śr. staż",             CALCULATE(AVERAGE(f_Respondents[WorkExp])),
    "% zatrudnionych",      DIVIDE(
                                CALCULATE(COUNTROWS(f_Respondents), d_Employment[Employment] = "Employed"),
                                CALCULATE(COUNTROWS(f_Respondents))
                            )
)
```

Wyświetl nową tabelę w wizualizacji *Tabela* posortowanej po `Mediana comp` malejąco.

**Pytania do przemyślenia**

1. Ile wierszy ma `Zestawienie krajów`? Czy to zgodne z wynikiem wyzwania ADDCOLUMNS (kraje ≥ 30 respondentów)?
2. Tabela kalkulowana a tabela wirtualna w mierze — co je różni? Kiedy warto stworzyć tabelę kalkulowaną zamiast powtarzać tę samą logikę w miarach?
3. Kolumna `% zatrudnionych` w tabeli kalkulowanej — czy jej wartości są zgodne z miarą `% zatrudnionych` z obszaru 3? Dlaczego mogą się różnić, jeśli tabela kalkulowana jest przeliczana przy odświeżeniu, a miara na żywo?

---

# 8. Ranking i percentyle

---

## ⭐ Kwartyle wynagrodzenia — PERCENTILE.INC

Mediana to 50. percentyl. `PERCENTILE.INC` pozwala obliczyć dowolny percentyl — Q1 (25.), Q3 (75.) — i zobaczyć, jak szeroki jest rozrzut zarobków.

**Zadanie**

Stwórz cztery miary i wyświetl je w tabeli z `d_Country[Country]`:

```dax
Q1 comp =
PERCENTILE.INC(f_Respondents[ConvertedCompYearly], 0.25)

Mediana comp =
MEDIAN(f_Respondents[ConvertedCompYearly])

Q3 comp =
PERCENTILE.INC(f_Respondents[ConvertedCompYearly], 0.75)

Rozstęp międzykwartylowy (IQR) =
[Q3 comp] - [Q1 comp]
```

**Pytania do przemyślenia**

1. `PERCENTILE.INC(kolumna, 0.5)` i `MEDIAN(kolumna)` — czy dają zawsze ten sam wynik? Sprawdź dla Polski i USA. Co mówi dokumentacja?
2. Który kraj ma najwyższe IQR? Co duże IQR oznacza dla struktury wynagrodzeń w tym kraju?
3. Dodaj slicer `d_EdLevel[EdLevel]` i zaznacz "Master's degree". Jak zmieniają się kwartyle globalnie? Czy rozrzut maleje czy rośnie?

---

## ⭐ PERCENTILE.INC kontra PERCENTILE.EXC

`PERCENTILE.INC` włącza wartości brzegowe (0 i 1 są prawidłowe). `PERCENTILE.EXC` wyklucza brzegi. Przy dużych zbiorach różnica jest minimalna — ale widoczna przy małych populacjach i przy k bliskim 0 lub 1.

**Zadanie**

Stwórz miary i porównaj je w tabeli z `d_EdLevel[EdLevel]`:

```dax
P10 (INC) =
PERCENTILE.INC(f_Respondents[ConvertedCompYearly], 0.10)

P10 (EXC) =
PERCENTILE.EXC(f_Respondents[ConvertedCompYearly], 0.10)

P90 (INC) =
PERCENTILE.INC(f_Respondents[ConvertedCompYearly], 0.90)

P90 (EXC) =
PERCENTILE.EXC(f_Respondents[ConvertedCompYearly], 0.90)

Różnica P10 =
[P10 (INC)] - [P10 (EXC)]
```

**Pytania do przemyślenia**

1. Globalnie (bez filtra) — czy `P10 (INC)` i `P10 (EXC)` różnią się? O ile? Przy jakiej liczności zbioru różnica przestaje być zauważalna?
2. Dla `"Primary/elementary school"` (najmniejsza grupa — 582 respondentów) — czy różnica między `INC` a `EXC` jest większa niż dla `"Bachelor's degree"` (20 000+)?
3. Kiedy w praktyce raportowej wybrałbyś `EXC` zamiast `INC`? Czy ma to znaczenie dla odbiorcy raportu?

---

## ⭐⭐ MEDIANX — mediana warunkowa przez filtrowaną tabelę

`MEDIANX(tabela, wyrażenie)` oblicza medianę wyrażenia ewaluowanego per wiersz w podanej tabeli. Pozwala obliczyć medianę na podziorze definiowanym dowolnym warunkiem — bez zagnieżdżania `CALCULATE`.

**Zadanie**

Porównaj medianę wynagrodzenia dla różnych filtrowań przy użyciu `MEDIANX`:

```dax
Mediana (wszyscy) =
MEDIAN(f_Respondents[ConvertedCompYearly])

Mediana (staż ≥ 5 lat) =
MEDIANX(
    FILTER(f_Respondents, f_Respondents[WorkExp] >= 5),
    f_Respondents[ConvertedCompYearly]
)

Mediana (zdalny, staż ≥ 5 lat) =
MEDIANX(
    FILTER(
        f_Respondents,
        f_Respondents[WorkExp] >= 5
            && f_Respondents[RemoteWork] = "Remote"
    ),
    f_Respondents[ConvertedCompYearly]
)
```

Wyświetl trzy miary na kartach (*Card*). Dodaj slicer `d_Country[Country]` i obserwuj zmiany.

**Pytania do przemyślenia**

1. Globalna `Mediana (staż ≥ 5 lat)` jest wyższa od `Mediana (wszyscy)` — o ile? Czy to zaskakujące?
2. `MEDIANX(FILTER(f_Respondents, warunek), kolumna)` vs `CALCULATE(MEDIAN(kolumna), FILTER(f_Respondents, warunek))` — czy dają ten sam wynik? Kiedy MEDIANX jest potrzebne, a kiedy CALCULATE wystarczy?
3. Dla jakiego kraju różnica między `Mediana (wszyscy)` a `Mediana (zdalny, staż ≥ 5 lat)` jest największa? Co o tym wniosek?

---

## ⭐⭐ Kolumna kalkulowana — kwartyl respondenta

Percentyle miary działają w kontekście filtru. Kolumna kalkulowana oblicza wartość raz per wiersz — możemy sprawdzić, do którego kwartylu należy każdy respondent względem globalnego rozkładu.

**Zadanie**

W `f_Respondents` stwórz kolumnę kalkulowaną `Kwartyl comp`:

```dax
Kwartyl comp =
VAR Comp = f_Respondents[ConvertedCompYearly]
VAR Q1 =
    CALCULATE(
        PERCENTILE.INC(f_Respondents[ConvertedCompYearly], 0.25),
        ALL(f_Respondents)
    )
VAR Q3 =
    CALCULATE(
        PERCENTILE.INC(f_Respondents[ConvertedCompYearly], 0.75),
        ALL(f_Respondents)
    )
RETURN
SWITCH(
    TRUE(),
    ISBLANK(Comp),          BLANK(),
    Comp <= Q1,             "Q1 — dolny kwartyl",
    Comp <= CALCULATE(MEDIAN(f_Respondents[ConvertedCompYearly]), ALL(f_Respondents)), "Q2",
    Comp <= Q3,             "Q3",
    "Q4 — górny kwartyl"
)
```

Wyświetl rozkład `Kwartyl comp` w *Bar Chart*. Czy liczba respondentów per kwartyl jest równa?

**Pytania do przemyślenia**

1. Dlaczego `Q1` i `Q3` są obliczane z `CALCULATE(..., ALL(f_Respondents))` zamiast bezpośrednio z `PERCENTILE.INC(f_Respondents[ConvertedCompYearly], 0.25)`? Co stałoby się bez `ALL`?
2. Ilu respondentów trafia do `BLANK()` (brak wynagrodzenia)? Czy to zgodne z miarą `% bez wynagrodzenia` z obszaru 2?
3. Wyświetl `Kwartyl comp` w tabeli z `d_Country[Country]`. Czy Polska ma więcej respondentów w Q1 czy Q4?

---

## ⭐⭐⭐ Ranking per segment — kraje w tym samym kwartylu stażu

Obliczenie rankingu *wewnątrz* segmentu (np. wśród krajów z dominującym udziałem juniorów) wymaga połączenia `RANKX`, `FILTER` i `VAR`.

**Zadanie**

Stwórz miarę rankingującą kraje według mediany wynagrodzenia, ale **wyłącznie wśród krajów, w których odsetek respondentów z < 5-letnim stażem przekracza 50%**:

```dax
Ranking (kraje z dominacją juniorów) =
VAR KrajeJuniorskie =
    FILTER(
        FILTER(ALL(d_Country), CALCULATE(COUNTROWS(f_Respondents)) >= 50),
        DIVIDE(
            CALCULATE(COUNTROWS(f_Respondents), f_Respondents[WorkExp] < 5),
            CALCULATE(COUNTROWS(f_Respondents))
        ) > 0.5
    )
VAR BiezacyKraj =
    VALUES(d_Country[Country])
VAR BiezacaMediana =
    CALCULATE(MEDIAN(f_Respondents[ConvertedCompYearly]))
RETURN
IF(
    COUNTROWS(INTERSECT(BiezacyKraj, KrajeJuniorskie)) > 0,
    RANKX(KrajeJuniorskie, CALCULATE(MEDIAN(f_Respondents[ConvertedCompYearly])), BiezacaMediana, DESC, DENSE),
    BLANK()
)
```

Wyświetl w tabeli z `d_Country[Country]` i `Mediana comp`.

**Pytania do przemyślenia**

1. Ile krajów kwalifikuje się do rankingu (nie ma `BLANK`)? Czy to kraje rozwinięte czy rozwijające się?
2. Dlaczego `BiezacaMediana` jest zdefiniowana jako VAR przed `RANKX`, a nie bezpośrednio jako trzeci argument `RANKX`? Przetestuj przepisanie bez tej zmiennej.
3. Zmień warunek `> 0.5` na `> 0.4` — jak zmienia się liczba krajów w rankingu i czy Polska się pojawia?

---

# 9. Modelowanie i relacje

---

## ⭐ Propagacja filtrów — relacja niewidoczna w formule

Model gwiazdy filtruje `f_Respondents` przez wymiary automatycznie — bez żadnego `FILTER` w formule. Relacja `d_Country → f_Respondents` sprawia, że slicer na kraju zmienia wynik miary bez jednej linii kodu.

**Zadanie**

W tabeli `_Measures` stwórz miarę:

```dax
Respondenci =
COUNTROWS(f_Respondents)
```

Umieść ją w wizualizacji *Tabela* razem z kolumną `d_Country[Country]`. Posortuj malejąco po `Respondenci`.

**Pytania do przemyślenia**

1. Formuła `COUNTROWS(f_Respondents)` nie zawiera żadnego odwołania do kraju — jak to możliwe, że zwraca poprawne wartości per kraj? Co jest odpowiedzialne za filtrowanie?
2. Na dole tabeli pojawi się wiersz z liczbą respondentów, ale **pustą** etykietą kraju. Dlaczego? Ilu respondentów to dotyczy?
3. Kliknij na relację `d_Country → f_Respondents` w widoku *Model* i zmień kierunek filtrowania z jednostronnego na dwustronny. Jak wpływa to na miarę? Czy coś się zmienia?

---

## ⭐ RELATEDTABLE — metryki obliczone po stronie wymiaru

`RELATEDTABLE(tabela)` wywołana w kolumnie kalkulowanej **wymiaru** przechodzi relację w kierunku jeden → wiele i zwraca tabelę powiązanych wierszy faktów. Pozwala obliczać statystyki bezpośrednio na poziomie wiersza wymiaru.

**Zadanie**

W tabeli `d_Age` stwórz kolumnę kalkulowaną:

```dax
Liczba respondentów =
COUNTROWS(RELATEDTABLE(f_Respondents))
```

Następnie dodaj drugą kolumnę:

```dax
Mediana wynagrodzenia =
MEDIANX(RELATEDTABLE(f_Respondents), f_Respondents[ConvertedCompYearly])
```

Wyświetl obie w wizualizacji *Tabela* z `d_Age[Age]` posortowaną po `Age_Sort`.

**Pytania do przemyślenia**

1. Porównaj `Liczba respondentów` z tabelą w pliku `about/dimensions.md` (sekcja `d_Age`). Czy wartości się zgadzają?
2. `MEDIANX(RELATEDTABLE(f_Respondents), ...)` vs miara `MEDIAN(f_Respondents[ConvertedCompYearly])` wyświetlona w tabeli z `d_Age[Age]` — czy dają ten sam wynik? Jaka jest fundamentalna różnica między kolumną kalkulowaną a miarą?
3. Które grupy wiekowe mają najwyższe mediany wynagrodzeń? Czy zależność jest monotonична do pewnego wieku?

---

## ⭐⭐ RELATED — nowa kolumna w wymiarze, użyta z powrotem w faktach

`RELATED(kolumna)` wywołana w tabeli faktów przechodzi relację w kierunku wiele → jeden i pobiera wartość z powiązanego wymiaru. To sensowne, gdy wymiar ma **dodatkowe kolumny**, które chcemy mieć dostępne w tabeli faktów.

**Zadanie**

**Krok 1.** W tabeli `d_Country` dodaj kolumnę kalkulowaną `Długość nazwy`:

```dax
Długość nazwy =
LEN(d_Country[Country])
```

**Krok 2.** W tabeli `f_Respondents` dodaj kolumnę kalkulowaną pobierającą tę wartość przez relację:

```dax
Długość nazwy kraju =
RELATED(d_Country[Długość nazwy])
```

**Krok 3.** Stwórz miarę i wyświetl w tabeli z `d_OrgSize[OrgSize]`:

```dax
Śr. długość nazwy kraju (respondenci) =
AVERAGE(f_Respondents[Długość nazwy kraju])
```

**Pytania do przemyślenia**

1. `RELATED(d_Country[Długość nazwy])` mogła być zastąpiona przez `LEN(f_Respondents[Country])` bezpośrednio w `f_Respondents`. Kiedy `RELATED` jest **niezbędne**, a kiedy jest tylko jednym z możliwych podejść?
2. Czy `Śr. długość nazwy kraju (respondenci)` różni się per wielość organizacji? Czy jest jakaś logiczna przyczyna?
3. Usuń kolumnę `Długość nazwy kraju` z `f_Respondents` i przepisz miarę tak, żeby używała `RELATED` bezpośrednio wewnątrz `AVERAGEX` zamiast w kolumnie kalkulowanej.

---

## ⭐⭐ USERELATIONSHIP — nieaktywna relacja do EmploymentAddl

Power BI pozwala na tylko jedną aktywną relację między dwoma tabelami. Gdy istnieje potrzeba drugiej ścieżki, można dodać **nieaktywną relację** i aktywować ją przez `USERELATIONSHIP` wewnątrz `CALCULATE`.

**Zadanie**

Kolumna `f_Respondents[EmploymentAddl]` zawiera dodatkowy status zatrudnienia (np. etatowiec, który jednocześnie freelancuje). Aktywna relacja łączy `d_Employment[Employment]` z `f_Respondents[Employment]`.

**Krok 1.** W widoku *Model* dodaj drugą relację: `d_Employment[Employment]` → `f_Respondents[EmploymentAddl]`. Power BI oznaczy ją jako nieaktywną (przerywana linia).

**Krok 2.** Stwórz miary:

```dax
Respondenci (główne zatrudnienie) =
COUNTROWS(f_Respondents)

Respondenci (dodatkowe zatrudnienie) =
CALCULATE(
    COUNTROWS(f_Respondents),
    USERELATIONSHIP(d_Employment[Employment], f_Respondents[EmploymentAddl])
)
```

Wyświetl obie miary w tabeli z `d_Employment[Employment]`.

**Pytania do przemyślenia**

1. Suma `Respondenci (dodatkowe zatrudnienie)` jest niższa niż 49 186 — dlaczego? Który status zatrudnienia ma największą liczbę jako *dodatkowy*?
2. Usuń `USERELATIONSHIP` z formuły — jak reaguje miara? Dlaczego nie korzysta automatycznie z nieaktywnej relacji?
3. Czy można jednocześnie korzystać z aktywnej i nieaktywnej relacji w jednej mierze? Jak to osiągnąć przy porównaniu obu wyników w jednej formule?

---

## ⭐⭐⭐ Dwupoziomowe agregacje przez relacje

Relacje w modelu gwiazdy umożliwiają agregacje na poziomie wymiaru bez pisania `FILTER` i bez znajomości kluczy. `RELATEDTABLE` zwraca całą powiązaną tabelę faktów — możesz na niej wywołać dowolną funkcję tabelaryczną.

**Zadanie**

Stwórz miarę obliczającą, ile wymiarów `d_Age` ma medianę wynagrodzenia wyższą od globalnej mediany (klasyczny wzorzec ADDCOLUMNS + iteracja przez wymiar):

```dax
Grup wiekowych powyżej globalnej mediany =
VAR MedianaGlobalna =
    CALCULATE(
        MEDIAN(f_Respondents[ConvertedCompYearly]),
        ALL(f_Respondents)
    )
VAR TabelaGrup =
    ADDCOLUMNS(
        ALL(d_Age),
        "Mediana grupy",
        CALCULATE(MEDIAN(f_Respondents[ConvertedCompYearly]))
    )
RETURN
COUNTROWS(
    FILTER(TabelaGrup, [Mediana grupy] > MedianaGlobalna)
)
```

Wyświetl na karcie. Następnie rozbuduj miarę, dodając do wyświetlenia: `RETURN CONCATENATEX(FILTER(TabelaGrup, [Mediana grupy] > MedianaGlobalna), [Age], ", ")` — listę grup wiekowych.

**Pytania do przemyślenia**

1. Ile grup wiekowych ma medianę powyżej globalnej? Jakie to grupy wiekowe?
2. `ADDCOLUMNS(ALL(d_Age), "Mediana grupy", CALCULATE(...))` — dlaczego `CALCULATE` jest needed tutaj? Co zwróciłoby samo `MEDIAN(f_Respondents[ConvertedCompYearly])` bez `CALCULATE`?
3. Zmień `MEDIAN` na `AVERAGE` i porównaj wyniki. Które grupy wiekowe "awansują" lub "spadają" po tej zmianie i dlaczego?
