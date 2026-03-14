# Wyzwania DAX — część 2

Poziomy trudności: ⭐ początkujący · ⭐⭐ średni · ⭐⭐⭐ średniozaawansowany

---

# 4. Funkcje iteracyjne

---

## ⭐ SUMX kontra SUM — gdzie jest różnica?

`SUM(kolumna)` sumuje gotową kolumnę. `SUMX(tabela, wyrażenie)` oblicza wyrażenie dla każdego wiersza z osobna, a potem sumuje wyniki. Gdy wyrażenie to po prostu `kolumna`, obie formuły dają ten sam wynik — ale `SUMX` robi to wolniej. Różnica wychodzi dopiero, gdy wyrażenie jest złożone.

**Zadanie**

Stwórz trzy miary i porównaj je na kartach (*Card*):

```dax
Suma comp (SUM) =
SUM(f_Respondents[ConvertedCompYearly])

Suma comp (SUMX kolumna) =
SUMX(f_Respondents, f_Respondents[ConvertedCompYearly])

Suma comp × staż (SUMX wyrażenie) =
SUMX(
    f_Respondents,
    f_Respondents[ConvertedCompYearly] * f_Respondents[WorkExp]
)
```

Wyświetl pierwsze dwie miary — czy dają ten sam wynik? Następnie dodaj do raportu slicer `d_Country[Country]` i zaznacz Polskę. Czy proporcje się utrzymują?

**Pytania do przemyślenia**

1. `Suma comp (SUM)` i `Suma comp (SUMX kolumna)` są równe — ale czym się różnią wewnętrznie? Kiedy `SUMX` jest *niezbędne*, a kiedy jest jedynie wolniejszym odpowiednikiem `SUM`?
2. `Suma comp × staż` mnoży wynagrodzenie przez staż per wiersz. Co się dzieje z wierszami, gdzie `WorkExp` to `BLANK`? Sprawdź — czy BLANK × liczba = 0, czy BLANK?
3. Zastąp `f_Respondents` w `SUMX` przez `FILTER(f_Respondents, f_Respondents[WorkExp] > 0)`. Jak zmienia się wynik? Dlaczego?

---

## ⭐ AVERAGEX — średnia ważona

`AVERAGE` daje wszystkim respondentom równy głos. Jeśli chcesz, żeby osoby z dłuższym stażem ważyły więcej przy obliczaniu średniego wynagrodzenia, musisz iterować.

**Zadanie**

Stwórz dwie miary i porównaj je w tabeli z `d_Country[Country]`:

```dax
Śr. wynagrodzenie (zwykłe) =
AVERAGE(f_Respondents[ConvertedCompYearly])

Śr. wynagrodzenie ważone stażem =
DIVIDE(
    SUMX(
        f_Respondents,
        f_Respondents[ConvertedCompYearly] * f_Respondents[WorkExp]
    ),
    SUMX(
        f_Respondents,
        IF(
            NOT(ISBLANK(f_Respondents[ConvertedCompYearly])),
            f_Respondents[WorkExp]
        )
    )
)
```

**Pytania do przemyślenia**

1. Dla jakiego kraju różnica między zwykłą średnią a ważoną stażem jest największa? Co to może oznaczać — że tamtejsi juniorzy zarabiają relatywnie dobrze (obniżają wagę), czy odwrotnie?
2. Dlaczego mianownik nie jest po prostu `SUM(f_Respondents[WorkExp])`? Co się stanie, jeśli go zastąpisz?
3. `AVERAGEX(f_Respondents, f_Respondents[ConvertedCompYearly])` da ten sam wynik co `AVERAGE(f_Respondents[ConvertedCompYearly])` — ale jest wolniejszy. Kiedy `AVERAGEX` ma przewagę nad `AVERAGE`?

---

## ⭐⭐ MAXX i MINX — ekstrema per wymiar

`MAX` i `MIN` działają na całej kolumnie. `MAXX` i `MINX` ewaluują wyrażenie per wiersz w podanej tabeli — co pozwala obliczać ekstrema dla wyrażeń złożonych.

**Zadanie**

Stwórz miary:

```dax
Maks. narzędzi w pracy =
MAXX(f_Respondents, f_Respondents[ToolCountWork])

Min. narzędzi (>0) =
MINX(
    FILTER(f_Respondents, f_Respondents[ToolCountWork] > 0),
    f_Respondents[ToolCountWork]
)

Rozstęp narzędzi =
[Maks. narzędzi w pracy] - [Min. narzędzi (>0)]
```

Wyświetl w tabeli z `d_OrgSize[OrgSize]`. Posortuj po `Maks. narzędzi w pracy` malejąco.

**Pytania do przemyślenia**

1. Czy `MAXX(f_Respondents, f_Respondents[ToolCountWork])` da ten sam wynik co `MAX(f_Respondents[ToolCountWork])`? W jakim przypadku wyniki mogłyby się różnić?
2. Dlaczego `Min. narzędzi (>0)` filtruje wiersze z zerem — co oznaczałby wynik 0 bez tego filtra?
3. Największe organizacje (10 000+ pracowników) — czy ich pracownicy używają więcej czy mniej narzędzi niż freelancerzy? Czy wynik Cię zaskakuje?

---

## ⭐⭐ RANKX — ranking krajów

`RANKX` oblicza pozycję bieżącego elementu w rankingu całej tabeli. Wymaga jawnego podania tabeli wszystkich elementów (`ALL`), bo bez tego rankinguje tylko to, co jest w bieżącym kontekście filtru.

**Zadanie**

Stwórz miarę rankingującą kraje według mediany wynagrodzenia:

```dax
Ranking kraju (mediana comp) =
RANKX(
    ALL(d_Country),
    CALCULATE(MEDIAN(f_Respondents[ConvertedCompYearly])),
    ,
    DESC,
    DENSE
)
```

Wyświetl w tabeli z `d_Country[Country]` i `MEDIAN(f_Respondents[ConvertedCompYearly])`. Posortuj po medianie malejąco i sprawdź, czy rankingi się zgadzają.

**Pytania do przemyślenia**

1. Co oznacza argument `DENSE` jako piąty parametr? Zmień go na `SKIP` — jak zmienią się wartości rankingowe, gdy dwa kraje mają tę samą medianę?
2. Usuń `ALL(d_Country)` i zastąp przez `VALUES(d_Country[Country])` — jak zmienia się zachowanie miary, gdy na stronie jest aktywny slicer krajów?
3. Ile krajów ma medianę `BLANK` (brak respondentów z wynagrodzeniem)? Jaka pozycja rankingowa im odpowiada?

---

## ⭐⭐⭐ RANKX z filtrem — ranking w segmencie

Globalny ranking mówi mało, jeśli porównujesz kraje z bardzo różną reprezentacją. Sensowniejszy jest ranking *w segmencie* — np. wśród krajów z co najmniej 100 respondentami.

**Zadanie**

Stwórz miarę rankingującą kraje *wyłącznie w obrębie krajów z ≥ 100 respondentami*:

```dax
Ranking (≥100 respondentów) =
VAR KrajeZMinima =
    FILTER(
        ALL(d_Country),
        CALCULATE(COUNTROWS(f_Respondents)) >= 100
    )
VAR MedianaBiezacego =
    CALCULATE(MEDIAN(f_Respondents[ConvertedCompYearly]))
RETURN
IF(
    CALCULATE(COUNTROWS(f_Respondents)) >= 100,
    RANKX(KrajeZMinima, CALCULATE(MEDIAN(f_Respondents[ConvertedCompYearly])), MedianaBiezacego, DESC, DENSE)
)
```

Wyświetl w tabeli z `d_Country[Country]`. Kraje poniżej progu powinny pokazywać `BLANK`.

**Pytania do przemyślenia**

1. Ile krajów spełnia warunek ≥ 100 respondentów? Ile krajów ma BLANK w kolumnie rankingu?
2. Dlaczego `MedianaBiezacego` jest zdefiniowane jako VAR *przed* `RANKX`, a nie bezpośrednio jako trzeci argument? Co oznacza trzeci argument `RANKX`?
3. Zmień próg z 100 na 500. Jak zmienił się ranking Polski?

---

# 5. Zmienne i dekompozycja miar

---

## ⭐ Pierwsze VAR — podgląd wartości pośredniej

Najszybszy powód, żeby zacząć pisać `VAR`, to możliwość podejrzenia wartości pośredniej przez tymczasową zamianę `RETURN`. Bez zmiennych każde debugowanie wymaga przepisywania formuły.

**Zadanie**

Stwórz miarę obliczającą różnicę między medianą wynagrodzenia w bieżącym kontekście a globalną:

```dax
Δ mediana vs globalny =
VAR MedianaGlobalna =
    CALCULATE(
        MEDIAN(f_Respondents[ConvertedCompYearly]),
        ALL(f_Respondents)
    )
VAR MedianaBiezaca =
    MEDIAN(f_Respondents[ConvertedCompYearly])
VAR Roznica =
    MedianaBiezaca - MedianaGlobalna
RETURN
    Roznica
```

Wyświetl w tabeli z `d_Country[Country]`.

**Pytania do przemyślenia**

1. Zamień ostatnią linię na `RETURN MedianaGlobalna` — czy wartość jest stała we wszystkich wierszach tabeli? Dlaczego?
2. Następnie zmień na `RETURN MedianaBiezaca` — czy teraz wartości różnią się per kraj? Co to oznacza w kontekście ewaluacji zmiennych?
3. Polska: czy `Δ mediana vs globalny` jest dodatnia czy ujemna? Co o tym mówi wykres słupkowy tej miary z `d_Country[Country]`?

---

## ⭐ VAR jako zabezpieczenie przed podwójną ewaluacją

Gdy to samo podwyrażenie pojawia się w mierze wielokrotnie, DAX może je obliczać za każdym razem na nowo. `VAR` oblicza je raz i zapamiętuje wynik — co upraszcza logikę i poprawia wydajność.

**Zadanie**

Porównaj dwie wersje tej samej miary — bez i ze zmienną:

```dax
% seniorów (bez VAR) =
DIVIDE(
    CALCULATE(COUNTROWS(f_Respondents), f_Respondents[WorkExp] >= 10),
    COUNTROWS(f_Respondents)
)

% seniorów (z VAR) =
VAR Wszyscy = COUNTROWS(f_Respondents)
VAR Seniorzy =
    CALCULATE(COUNTROWS(f_Respondents), f_Respondents[WorkExp] >= 10)
RETURN
    DIVIDE(Seniorzy, Wszyscy)
```

Wyświetl obie miary w tabeli z `d_Country[Country]`. Sprawdź, czy dają ten sam wynik.

**Pytania do przemyślenia**

1. Oba wyniki są identyczne — po co więc pisać wersję z VAR?
2. Zmień definicję `Seniorzy` tak, żeby VAR `Wszyscy` była użyta w mianowniku WEWNĄTRZ `CALCULATE`. Co się stanie? Dlaczego `VAR` ma zakres leksykalny, a nie dynamiczny?
3. Napisz analogiczną miarę `% juniorów` (WorkExp < 2) reużywając wzorca z VAR.

---

## ⭐⭐ Dekompozycja złożonej miary

Miara obliczająca procentową zmianę satysfakcji z pracy między dwiema grupami wiekowymi wymaga kilku kroków pośrednich. Bez zmiennych staje się nieczytelna.

**Zadanie**

Stwórz miarę porównującą średnią satysfakcję z pracy (`JobSat` jako liczba) grupy 25–34 lat z grupą 45–54 lat:

```dax
Δ% JobSat (25-34 vs 45-54) =
VAR Grupa_2534 =
    CALCULATE(
        AVERAGE(f_Respondents[JobSat]),
        d_Age[Age] = "25-34 years old"
    )
VAR Grupa_4554 =
    CALCULATE(
        AVERAGE(f_Respondents[JobSat]),
        d_Age[Age] = "45-54 years old"
    )
VAR Roznica =
    Grupa_2534 - Grupa_4554
RETURN
    IF(
        ISBLANK(Grupa_2534) || ISBLANK(Grupa_4554),
        BLANK(),
        DIVIDE(Roznica, Grupa_4554)
    )
```

Wyświetl na karcie (*Card*). Następnie zmień `RETURN` na `RETURN Grupa_2534` i `RETURN Grupa_4554` żeby zweryfikować wartości pośrednie.

**Pytania do przemyślenia**

1. Który przedział wiekowy ma wyższą średnią satysfakcję? Czy różnica jest zaskakująca?
2. Miara używa filtra `d_Age[Age] = "25-34 years old"` wewnątrz `CALCULATE`. Czy ta miara poprawnie zignoruje slicer na `d_Age[Age]` postawiony na stronie? Sprawdź.
3. Przepisz miarę tak, żeby obliczała tę samą różnicę, ale dla dowolnych dwóch grup wybranych przez użytkownika (podpowiedź: `SELECTEDVALUE`). Kiedy miara zwróci `BLANK`?

---

## ⭐⭐ VAR z tabelą wirtualną

Zmienne mogą przechowywać nie tylko liczby, ale też tabele. To pozwala zbudować miarę, która najpierw filtruje dane do podzbioru, a potem agreguje — bez wielokrotnego powtarzania `FILTER`.

**Zadanie**

Stwórz miarę obliczającą liczbę i średnie wynagrodzenie respondentów z co najmniej 5-letnim stażem i wynagrodzeniem powyżej $50 000:

```dax
Śr. comp — doświadczeni i zarabiający =
VAR PodzbiorRespondentow =
    FILTER(
        f_Respondents,
        f_Respondents[WorkExp] >= 5
            && f_Respondents[ConvertedCompYearly] > 50000
    )
VAR LiczbaOsob =
    COUNTROWS(PodzbiorRespondentow)
VAR SredniComp =
    AVERAGEX(PodzbiorRespondentow, f_Respondents[ConvertedCompYearly])
RETURN
    IF(LiczbaOsob >= 10, SredniComp, BLANK())
```

Wyświetl w tabeli z `d_Country[Country]`. Kraje z mniej niż 10 kwalifikującymi respondentami powinny być puste.

**Pytania do przemyślenia**

1. `RETURN LiczbaOsob` — ile krajów ma ≥ 10 takich respondentów?
2. Czy `PodzbiorRespondentow` jest tworzona raz podczas ewaluacji miary, czy za każdym razem gdy jest użyta? Jaki to ma wpływ na wydajność?
3. Zmień próg minimalnej liczby respondentów z 10 na 50. Jak dużo krajów "znika" z tabeli?

---

## ⭐⭐⭐ Dekompozycja + debugowanie — ranking z etykietą

Miara zwracająca tekst, która agreguje wiele kroków: liczy pozycję kraju, sprawdza czy jest w top 10, formatuje wynik jako etykietę. Każdy krok jest osobną zmienną.

**Zadanie**

Stwórz miarę zwracającą etykietę w formacie `"#3 z 45"` dla krajów w top 10 według mediany wynagrodzenia wśród krajów z ≥ 100 respondentami, lub `BLANK` dla pozostałych:

```dax
Etykieta rankingu =
VAR MinRespondentow = 100
VAR KrajeKwalifikowane =
    FILTER(
        ALL(d_Country),
        CALCULATE(COUNTROWS(f_Respondents)) >= MinRespondentow
    )
VAR LiczbaKwalifikowanych =
    COUNTROWS(KrajeKwalifikowane)
VAR BiezacaLiczbaRespondentow =
    CALCULATE(COUNTROWS(f_Respondents))
VAR Pozycja =
    IF(
        BiezacaLiczbaRespondentow >= MinRespondentow,
        RANKX(
            KrajeKwalifikowane,
            CALCULATE(MEDIAN(f_Respondents[ConvertedCompYearly])),
            ,
            DESC,
            DENSE
        )
    )
RETURN
    IF(
        Pozycja <= 10,
        "#" & Pozycja & " z " & LiczbaKwalifikowanych,
        BLANK()
    )
```

Wyświetl w tabeli z `d_Country[Country]` i `MEDIAN(f_Respondents[ConvertedCompYearly])`.

**Pytania do przemyślenia**

1. Ile krajów wyświetla etykietę? Czy liczba odpowiada top 10?
2. Zamień kolejno `RETURN` na każdą zmienną pośrednią i zweryfikuj poprawność każdego kroku. Który krok jest najłatwiejszy do pomylenia?
3. Zmień `MinRespondentow = 100` na `MinRespondentow = 500` — jak zmienia się `LiczbaKwalifikowanych` i które kraje znikają z top 10?

---

# 6. Funkcje tekstowe i CONTAINSSTRING

---

## ⭐ CONTAINSSTRING — wykrywanie wartości w opisie

Niektóre wymiary mają bardzo opisowe wartości tekstowe. `CONTAINSSTRING` pozwala sprawdzić, czy konkretne słowo lub fraza pojawia się gdziekolwiek w tekście — bez konieczności podania pełnej, dokładnej wartości.

**Zadanie**

W tabeli `d_EdLevel` stwórz kolumnę kalkulowaną `Typ wykształcenia`:

```dax
Typ wykształcenia =
SWITCH(
    TRUE(),
    CONTAINSSTRING(d_EdLevel[EdLevel], "Bachelor"),   "Licencjat / inżynier",
    CONTAINSSTRING(d_EdLevel[EdLevel], "Master"),     "Magister",
    CONTAINSSTRING(d_EdLevel[EdLevel], "Ph.D")
        || CONTAINSSTRING(d_EdLevel[EdLevel], "Professional"), "Doktorat / tytuł zawodowy",
    CONTAINSSTRING(d_EdLevel[EdLevel], "school"),     "Szkoła średnia / niżej",
    CONTAINSSTRING(d_EdLevel[EdLevel], "college")
        || CONTAINSSTRING(d_EdLevel[EdLevel], "Associate"), "Nieukończone studia / associate",
    "Inne"
)
```

Stwórz miarę `Respondenci` i wyświetl ją w *Bar Chart* pogrupowanym po nowej kolumnie.

**Pytania do przemyślenia**

1. `CONTAINSSTRING` jest niewrażliwa na wielkość liter. Sprawdź: czy `CONTAINSSTRING(d_EdLevel[EdLevel], "bachelor")` i `CONTAINSSTRING(d_EdLevel[EdLevel], "Bachelor")` dają ten sam wynik?
2. Kategoria `"Inne"` — ile wierszy do niej trafia? Co to za wartości? Czy mapowanie jest kompletne?
3. Ile respondentów to magistrowie? Czy to zgodne z tabelą w `about/dimensions.md`?

---

## ⭐ LEN i LEFT — analiza długości tekstu

Kolumna `f_Respondents[Country]` zawiera pełne nazwy krajów. Długość nazwy kraju to przykład wyrażenia, które można obliczyć per wiersz i agregować — dobrze ilustruje jak `LEN` współpracuje z `AVERAGEX`.

**Zadanie**

Stwórz miary:

```dax
Śr. długość nazwy kraju =
AVERAGEX(
    VALUES(f_Respondents[Country]),
    LEN(f_Respondents[Country])
)

Najdłuższa nazwa kraju =
MAXX(
    VALUES(f_Respondents[Country]),
    LEN(f_Respondents[Country])
)

Kraj z najdłuższą nazwą =
MAXX(
    TOPN(
        1,
        VALUES(f_Respondents[Country]),
        LEN(f_Respondents[Country]),
        DESC
    ),
    f_Respondents[Country]
)
```

**Pytania do przemyślenia**

1. Jaki kraj ma najdłuższą nazwę i ile znaków liczy?
2. `AVERAGEX(VALUES(...), LEN(...))` a nie `AVERAGEX(f_Respondents, LEN(...))` — dlaczego używamy `VALUES`, żeby uniknąć liczenia tej samej nazwy wielokrotnie?
3. Dodaj slicer `d_OrgSize[OrgSize]` — czy `Śr. długość nazwy kraju` zmienia się per wielkość organizacji? Czy powinno?

---

## ⭐⭐ SUBSTITUTE i LEN — normalizacja tekstu wymiaru

Wartości w `d_OrgSize` zawierają tekst mieszany: cyfry, tekst, przecinki, myślniki. `SUBSTITUTE` pozwala usunąć niepotrzebne znaki, a `LEN` przez porównanie długości sprawdza, ile razy dany znak wystąpił.

**Zadanie**

W tabeli `d_OrgSize` stwórz kolumnę kalkulowaną `Etykieta skrócona`:

```dax
Etykieta skrócona =
SWITCH(
    TRUE(),
    CONTAINSSTRING(d_OrgSize[OrgSize], "Just me"),           "Sole",
    CONTAINSSTRING(d_OrgSize[OrgSize], "Less than 20"),      "< 20",
    CONTAINSSTRING(d_OrgSize[OrgSize], "20 to 99"),          "20–99",
    CONTAINSSTRING(d_OrgSize[OrgSize], "100 to 499"),        "100–499",
    CONTAINSSTRING(d_OrgSize[OrgSize], "500 to 999"),        "500–999",
    CONTAINSSTRING(d_OrgSize[OrgSize], "1,000 to 4,999"),    "1k–5k",
    CONTAINSSTRING(d_OrgSize[OrgSize], "5,000 to 9,999"),    "5k–10k",
    CONTAINSSTRING(d_OrgSize[OrgSize], "10,000 or more"),    "10k+",
    CONTAINSSTRING(d_OrgSize[OrgSize], "don't know"),        "Nie wiem",
    "NA"
)
```

Następnie stwórz miarę sprawdzającą, ile znaków zostało "zaoszczędzonych" w stosunku do oryginalnej etykiety:

```dax
Oszczędność znaków =
AVERAGEX(
    d_OrgSize,
    LEN(d_OrgSize[OrgSize]) - LEN(d_OrgSize[Etykieta skrócona])
)
```

**Pytania do przemyślenia**

1. Jaka jest średnia oszczędność znaków per kategoria? Która kategoria ma największą różnicę?
2. Użyj `SUBSTITUTE(d_OrgSize[OrgSize], ",", "")` — co zwróci dla wartości `"1,000 to 4,999 employees"`? Jak `SUBSTITUTE` zachowuje się przy wielu wystąpieniach szukanego znaku?
3. Ile wierszy `d_OrgSize` trafia do kategorii `"NA"` w `Etykieta skrócona`? Co oznacza taki wynik?

---

## ⭐⭐ SEARCH z wartością domyślną — bezpieczne szukanie pozycji

`SEARCH` zwraca pozycję pierwszego wystąpienia podciągu w tekście. Gdy podciąg nie istnieje, bez trzeciego argumentu rzuca błąd — dlatego zawsze podaje się argument `jeśli_brak`.

**Zadanie**

Kolumna `d_RemoteWork[RemoteWork]` zawiera wartości jak `"Hybrid (some remote, leans heavy to in-person)"`. Stwórz kolumnę kalkulowaną w `d_RemoteWork` wyciągającą opis w nawiasie (sam środek):

```dax
Opis w nawiasie =
VAR PozycjaOtwarcia =
    SEARCH("(", d_RemoteWork[RemoteWork], 1, 0)
VAR PozycjaZamkniecia =
    SEARCH(")", d_RemoteWork[RemoteWork], 1, 0)
VAR Dlugosc =
    PozycjaZamkniecia - PozycjaOtwarcia - 1
RETURN
IF(
    PozycjaOtwarcia > 0 && Dlugosc > 0,
    MID(d_RemoteWork[RemoteWork], PozycjaOtwarcia + 1, Dlugosc),
    BLANK()
)
```

**Pytania do przemyślenia**

1. Które wartości `d_RemoteWork[RemoteWork]` nie mają nawiasów? Co pojawi się w kolumnie `Opis w nawiasie` dla wartości `"Remote"` lub `"In-person"`?
2. `SEARCH` zwraca 0 zamiast błędu (trzeci argument `jeśli_brak = 0`). Dlaczego 0 jest lepszą wartością domyślną niż np. -1 w warunku `IF(PozycjaOtwarcia > 0, ...)`?
3. Zastąp `SEARCH` przez `FIND` — czy wynik się zmienił? Jaka jest berbatim różnica między tymi dwiema funkcjami i kiedy ma to znaczenie?

---

## ⭐⭐⭐ Łączenie funkcji tekstowych — dynamiczna etykieta miary

Miary mogą zwracać tekst. W połączeniu z `SELECTEDVALUE`, `FORMAT` i operatorem `&` (konkatenacja) można zbudować dynamiczną etykietę, która zmienia się w zależności od selekcji użytkownika.

**Zadanie**

Stwórz miarę tworzącą dynamiczny nagłówek karty z informacją o medianie wynagrodzenia:

```dax
Tytuł karty wynagrodzenia =
VAR WybranyKraj =
    SELECTEDVALUE(d_Country[Country], "wszystkie kraje")
VAR MedianaComp =
    MEDIAN(f_Respondents[ConvertedCompYearly])
VAR Etykieta =
    IF(
        ISBLANK(MedianaComp),
        "Brak danych — " & WybranyKraj,
        "Mediana: "
            & FORMAT(MedianaComp, "$#,##0")
            & " — "
            & WybranyKraj
    )
RETURN
    Etykieta
```

Wyświetl miarę na karcie (*Card*). Dodaj slicer `d_Country[Country]` i obserwuj jak etykieta się zmienia.

**Pytania do przemyślenia**

1. Co zwróci `SELECTEDVALUE` gdy zaznaczysz *dwa* kraje jednocześnie? Co oznacza drugi argument tej funkcji (`"wszystkie kraje"`)?
2. `FORMAT(MedianaComp, "$#,##0")` — sprawdź wynik dla Polski. Czy znak `$` jest właściwy dla polskiej waluty? Jak zmienić format, żeby wyświetlał się bez symbolu waluty?
3. Rozszerz miarę o liczbę respondentów: `"Mediana: $X — Kraj (N respondentów)"`. Użyj zmiennej `LiczbaRespondentow = COUNTROWS(f_Respondents)` i `FORMAT(LiczbaRespondentow, "#,##0")`.
