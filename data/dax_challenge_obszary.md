# DAX Challenge — Wstępy do obszarów 2–10

---

# Obszar 2 — Logika warunkowa i klasyfikacja

## Strona 1 — Jedna liczba ukrywa całą historię

W Obszarze 1 policzyłeś respondentów, uśredniłeś wynagrodzenia, znalazłeś wartości
skrajne. To dobry punkt wyjścia — ale jedna średnia dla 53 000 osób z całego świata,
w różnym wieku, z różnym stażem i w różnych rolach, nie mówi prawie nic.
Analityk, który poprzestaje na jednej liczbie dla całego zbioru, dostarcza raport,
którego nikt nie użyje.

Następny krok to segmentacja — podzielenie respondentów na grupy o sensownych
granicach. Ile osób to juniorzy, a ile seniorzy? Kto zarabia poniżej mediany,
a kto powyżej? Które kraje odpowiadają za outlierów w kolumnie `CompTotal`?
Żeby odpowiedzieć na te pytania, potrzebujesz logiki warunkowej: jeśli X, to Y,
w przeciwnym razie Z.

DAX dostarcza do tego `IF` i `SWITCH` — odpowiedniki konstrukcji znanych z Excela
i SQL, ale działające w kontekście modelu kolumnowego i miar.

---

## Strona 2 — Warunki, przełączniki i obsługa błędów

### Logika warunkowa

| Funkcja | Działanie |
|---|---|
| `IF(warunek, jeśli_prawda, jeśli_fałsz)` | Klasyczny warunek binarny |
| `SWITCH(wyrażenie, wartość1, wynik1, ...)` | Wielowariantowy odpowiednik IF — czytelniejszy przy więcej niż dwóch przypadkach |
| `AND(warunek1, warunek2)` | Oba warunki muszą być spełnione |
| `OR(warunek1, warunek2)` | Wystarczy jeden z warunków |

> `SWITCH` z wyrażeniem `TRUE()` jako pierwszym argumentem działa jak
> elif-chain w Pythonie — każda gałąź to osobny warunek logiczny.
> To jeden z najczęściej używanych wzorców w praktyce.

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

> W datasecie z ankiety braki (`BLANK`) to norma, nie wyjątek.
> `ISBLANK` pojawi się przy każdej kolumnie, która miała odpowiedź opcjonalną —
> jak `CompTotal` czy `WorkExp`.

---

## Strona 3 — Kolumny kluczowe dla tego obszaru

Klasyfikacja ma sens tam, gdzie kolumna jest liczbowa lub ma ograniczoną liczbę
kategorii. Poniżej kolumny, na których będziesz budować segmenty.

| Kolumna | Typ | Zastosowanie |
|---|---|---|
| `Age` | Kategoria | Grupowanie przedziałów wiekowych |
| `WorkExp` | Liczba | Podział na juniorów / midów / seniorów |
| `ConvertedCompYearly` | Liczba | Segmentacja płacowa |
| `Employment` | Kategoria | Filtrowanie po formie zatrudnienia |
| `DevType` | Tekst (multi) | Klasyfikacja ról — uwaga: wielowartościowa |
| `RemoteWork` | Kategoria | Tryb pracy (zdalny / hybrydowy / stacjonarny) |

---

# Obszar 3 — Kontekst filtru i CALCULATE

## Strona 1 — Dlaczego większość miar to kłamstwo bez kontekstu?

Masz już segmenty. Wiesz, że junior zarabia średnio X, a senior Y. Ale teraz pojawia
się trudniejsze pytanie: jaki procent polskich respondentów zarabia powyżej średniej
globalnej? Albo: jak wygląda rozkład wynagrodzeń w USA w porównaniu do całego zbioru?

To pytania, które wymagają jednoczesnego obliczenia w dwóch różnych kontekstach
filtru — i właśnie tutaj DAX robi coś, czego Excel nie potrafi w prosty sposób.

`CALCULATE` jest najważniejszą funkcją w DAX. Nie dlatego, że jest skomplikowana,
ale dlatego, że bez niej nie możesz zrobić nic, co wykracza poza prostą agregację
na aktualnie widocznych danych. Każda poważna miara — udział procentowy, porównanie
do całości, obliczenie YoY — używa `CALCULATE` albo czegoś, co `CALCULATE` wywołuje
wewnętrznie.

---

## Strona 2 — Modyfikacja kontekstu filtru

`CALCULATE(wyrażenie, filtr1, filtr2, ...)` ewaluuje wyrażenie w zmodyfikowanym
kontekście filtru. Modyfikatory filtrów to sedno tego obszaru.

### Usuwanie filtrów

| Funkcja | Efekt |
|---|---|
| `ALL(tabela_lub_kolumna)` | Usuwa wszystkie filtry z tabeli lub kolumny |
| `ALLEXCEPT(tabela, kolumna1, ...)` | Usuwa filtry ze wszystkich kolumn poza wymienionymi |
| `ALLSELECTED(kolumna)` | Usuwa filtry wewnętrzne, zachowuje selekcję z poziomów wyżej (slicer, strona) |
| `REMOVEFILTERS(kolumna)` | Alias `ALL` — bardziej opisowy w intencji |

> `ALLSELECTED` jest subtelnie inny niż `ALL`. Jeśli użytkownik zaznaczył
> konkretne kraje na slicerze, `ALL` zignoruje tę selekcję — `ALLSELECTED` ją zachowa.
> Różnica, która zmienia wynik liczbowy miary.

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

## Strona 3 — Kolumny kluczowe dla tego obszaru

Kontekst filtru ma znaczenie wszędzie tam, gdzie porównujesz podzbiór do całości
lub obliczasz udziały procentowe.

| Kolumna | Zastosowanie |
|---|---|
| `Country` | Porównanie krajów do globalnej bazy |
| `DevType` | Udział konkretnych ról w całości |
| `Employment` | Odsetek zatrudnionych na etacie vs freelancerów |
| `ConvertedCompYearly` | Wynagrodzenie powyżej/poniżej średniej globalnej |
| `RemoteWork` | Struktura trybów pracy z i bez filtru |

---

# Obszar 4 — Funkcje iteracyjne (X-funkcje)

## Strona 1 — Kiedy kolumna nie wystarczy

W Obszarach 1–3 wszystkie obliczenia działały na kolumnach i kontekście filtru.
To wystarcza do większości raportów. Ale czasem pojawia się pytanie, które wymaga
przejścia przez każdy wiersz osobno i policzenia czegoś na poziomie pojedynczego
rekordu — zanim cokolwiek zostanie zagregowane.

Klasyczny przykład: chcesz obliczyć średnie wynagrodzenie ważone stażem pracy.
`AVERAGE(ConvertedCompYearly)` tego nie zrobi — ona traktuje każdą osobę równo.
Potrzebujesz przemnożyć wynagrodzenie przez staż dla każdego wiersza z osobna,
zsumować te iloczyny, a dopiero potem podzielić. To nie jest operacja na kolumnie.
To iteracja po tabeli.

X-funkcje to `SUM`, `AVERAGE`, `COUNT`, `MAX`, `MIN` z dopiskiem `X` — co oznacza,
że zamiast kolumny przyjmują tabelę i wyrażenie, które jest ewaluowane wiersz po wierszu.

---

## Strona 2 — Iteracja wiersz po wierszu

### Podstawowe X-funkcje

| Funkcja | Odpowiednik bez X | Różnica |
|---|---|---|
| `SUMX(tabela, wyrażenie)` | `SUM(kolumna)` | Sumuje wynik wyrażenia per wiersz |
| `AVERAGEX(tabela, wyrażenie)` | `AVERAGE(kolumna)` | Uśrednia wynik wyrażenia per wiersz |
| `COUNTX(tabela, wyrażenie)` | `COUNT(kolumna)` | Zlicza niepuste wyniki wyrażenia |
| `MAXX(tabela, wyrażenie)` | `MAX(kolumna)` | Zwraca maksymalny wynik wyrażenia |
| `MINX(tabela, wyrażenie)` | `MIN(kolumna)` | Zwraca minimalny wynik wyrażenia |

> Każda X-funkcja tworzy wewnętrzny kontekst wiersza — podczas iteracji
> możesz odwoływać się do wartości z bieżącego wiersza. To jest kontekst wiersza
> (*row context*), który różni się od kontekstu filtru z Obszaru 3.

### RANKX — ranking jako wyrażenie

`RANKX` zasługuje na osobne omówienie: przyjmuje tabelę, wyrażenie i opcjonalnie
kolejność, zwracając pozycję bieżącego elementu w rankingu.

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

## Strona 3 — Kolumny kluczowe dla tego obszaru

X-funkcje są szczególnie przydatne tam, gdzie chcesz obliczyć coś złożonego
per wiersz przed agregacją.

| Kolumna | Zastosowanie |
|---|---|
| `ConvertedCompYearly` | Podstawa wyrażeń w SUMX / AVERAGEX |
| `WorkExp` | Wagi w obliczeniach ważonych |
| `YearsCode` | Alternatywna miara doświadczenia |
| `Country` | Kontekst do RANKX |
| `DevType` | Ranking ról zawodowych |

---

# Obszar 5 — Zmienne i dekompozycja miar

## Strona 1 — Kiedy formuła staje się nieczytelna

Po Obszarze 4 Twoje miary zaczęły wyglądać jak jedno długie wyrażenie zagnieżdżone
w kolejnym. `CALCULATE` wewnątrz `AVERAGEX` wewnątrz `DIVIDE` — i gdzieś w tym
wszystkim ta sama wartość wyliczana trzy razy, bo nie ma gdzie jej zapamiętać.

To nie jest problem z DAX-em. To problem z tym, jak formuły są pisane bez zmiennych.

`VAR / RETURN` pozwala nazwać wyniki pośrednie i użyć ich wielokrotnie w tej samej
mierze. To nie tylko kwestia czytelności — DAX ewaluuje zmienną dokładnie raz,
co ma znaczenie dla wydajności w złożonych obliczeniach.

---

## Strona 2 — Wzorzec VAR / RETURN

Każda miara ze zmiennymi ma tę samą strukturę: definicje zmiennych, a na końcu
jedno wyrażenie `RETURN`, które zwraca wynik. Zmienne mogą odwoływać się do siebie
nawzajem — każda kolejna może używać wcześniej zdefiniowanych.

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

> Zmienne mają zakres lokalny — nie są widoczne poza miarą, w której zostały
> zdefiniowane. Nie można ich użyć jako kolumn obliczeniowych w innej mierze.

### Co zyskujesz

- **Czytelność** — każdy krok ma nazwę, intencja jest jasna
- **Brak redundancji** — wartość wyliczana raz, używana wielokrotnie
- **Debugowalność** — możesz tymczasowo zmienić `RETURN` na `RETURN ŚredniaGlobalna`,
  żeby sprawdzić wartość pośrednią

---

## Strona 3 — Kolumny kluczowe dla tego obszaru

Zmienne sprawdzają się wszędzie tam, gdzie miara ma więcej niż jeden krok pośredni.
Przykładowe obliczenia złożone z tego datasetu:

| Scenariusz | Zmienne, które warto zdefiniować |
|---|---|
| % powyżej średniej globalnej | Średnia bieżąca, średnia globalna, różnica |
| Wynagrodzenie ważone stażem | Suma iloczynów, suma wag |
| Ranking kraju z formatowaniem | Pozycja, maksymalna pozycja, etykieta |
| Odsetek seniorów w roli | Liczba seniorów, liczba ogółem |

---

# Obszar 6 — Funkcje tabel

## Strona 1 — Kiedy wynik to nie liczba, tylko tabela

Do tej pory każda miara zwracała pojedynczą wartość — liczbę, tekst, datę.
Ale niektóre pytania wymagają odpowiedzi w formie zestawienia: daj mi listę
krajów z ich medianą wynagrodzenia i liczbą respondentów. Albo: pokaż mi
top 10 ról zawodowych według średniego stażu.

To są pytania, na które odpowiada się tabelą. DAX potrafi tworzyć tabele
wirtualne — istniejące tylko podczas ewaluacji miary, nie przechowywane
w modelu — i operować na nich jak na zwykłych tabelach.

Funkcje tabel to podstawa zaawansowanego modelowania i źródło danych
dla wielu wzorców analitycznych, które pojawią się w Obszarach 8–10.

---

## Strona 2 — Tworzenie i transformacja tabel

### Agregacja i grupowanie

| Funkcja | Działanie |
|---|---|
| `SUMMARIZE(tabela, kolumna_grupująca, ..., nazwa, wyrażenie)` | Grupuje tabelę i dodaje kolumny agregatów |
| `ADDCOLUMNS(tabela, nazwa, wyrażenie, ...)` | Dodaje kolumny do istniejącej tabeli bez grupowania |
| `SELECTCOLUMNS(tabela, nazwa, wyrażenie, ...)` | Tworzy nową tabelę z wybranych lub obliczonych kolumn |

> `SUMMARIZE` ma znane ograniczenie: wyrażenia agregujące wewnątrz niej
> działają w kontekście wiersza, nie filtru. Bezpieczniejszy wzorzec to
> `ADDCOLUMNS(SUMMARIZE(...), nazwa, CALCULATE(...))`.

### Filtrowanie i selekcja

| Funkcja | Działanie |
|---|---|
| `FILTER(tabela, warunek)` | Zwraca podzbiór wierszy spełniających warunek |
| `TOPN(n, tabela, wyrażenie, kolejność)` | Zwraca n wierszy o najwyższej wartości wyrażenia |
| `VALUES(kolumna)` | Unikalne wartości kolumny z aktualnego kontekstu filtru |
| `DISTINCT(kolumna)` | Unikalne wartości — ignoruje kontekst filtru |

---

## Strona 3 — Kolumny kluczowe dla tego obszaru

| Kolumna | Zastosowanie |
|---|---|
| `Country` | Grupowanie geograficzne |
| `DevType` | Grupowanie po rolach |
| `ConvertedCompYearly` | Metryka w tabelach zestawień |
| `WorkExp` | Drugi wymiar w zestawieniach |
| `Employment` | Filtr typu zatrudnienia |

Przykładowe pytanie dla `TOPN`:
*top 10 krajów według mediany rocznego wynagrodzenia wśród respondentów
z co najmniej 5-letnim stażem.*

---

# Obszar 7 — Parsowanie kolumn wielowartościowych

## Strona 1 — Rzeczywistość danych ankietowych

Ankiety mają pewną cechę, która odróżnia je od danych transakcyjnych:
pytania z wielokrotnym wyborem. *Jakich języków programowania używałeś
w ciągu ostatniego roku?* — i respondent zaznacza pięć odpowiedzi.

W datasecie Stack Overflow wygląda to tak:

```
Python;JavaScript;TypeScript;Rust;Go
```

Jedna komórka. Pięć wartości. Żadnego klucza obcego, żadnej tabeli pomocniczej.
Po prostu string z separatorem. I tak wygląda 40+ kolumn w tym zbiorze —
`LanguageHaveWorkedWith`, `DatabaseHaveWorkedWith`, `AIModelsHaveWorkedWith`,
`DevEnvsHaveWorkedWith` i dziesiątki innych.

To jedno z najtrudniejszych zagadnień w tym datasecie i jeden z powodów,
dla których wiele analiz Stack Overflow Survey zatrzymuje się na pytaniach
z pojedynczym wyborem. DAX oferuje narzędzia do pracy z takimi danymi —
ale wymagają zrozumienia, jak łączyć funkcje tekstowe z logiką warunkową
i iteracją.

---

## Strona 2 — Narzędzia do pracy z tekstem

### Wykrywanie wartości w stringu

| Funkcja | Działanie |
|---|---|
| `CONTAINSSTRING(tekst, szukany)` | Zwraca TRUE jeśli tekst zawiera podciąg — niewrażliwa na wielkość liter |
| `SEARCH(szukany, tekst, [start], [jeśli_brak])` | Pozycja podciągu — błąd jeśli nie znaleziono (obsłuż przez `IFERROR`) |
| `FIND(szukany, tekst, [start], [jeśli_brak])` | Jak `SEARCH`, ale wrażliwa na wielkość liter |

### Transformacja tekstu

| Funkcja | Działanie |
|---|---|
| `SUBSTITUTE(tekst, stary, nowy)` | Zamiana podciągu — przydatna do normalizacji separatorów |
| `LEN(tekst)` | Długość stringa |
| `MID(tekst, start, długość)` | Wycinek stringa |
| `LEFT(tekst, n)` | Pierwsze n znaków |
| `RIGHT(tekst, n)` | Ostatnie n znaków |

> Natywne parsowanie listy rozdzielanej separatorem jest w DAX ograniczone —
> nie ma odpowiednika `SPLIT`. Złożone parsowanie lepiej wykonać w Power Query
> (M) przed załadowaniem danych do modelu. DAX jest tutaj właściwy do wykrywania
> obecności wartości (`CONTAINSSTRING`), nie do rozkładania listy na wiersze.

---

## Strona 3 — Kolumny kluczowe dla tego obszaru

Wszystkie poniższe kolumny mają format `wartość1;wartość2;wartość3`.

| Kolumna | Przykładowe wartości |
|---|---|
| `LanguageHaveWorkedWith` | `Python;JavaScript;TypeScript` |
| `DatabaseHaveWorkedWith` | `PostgreSQL;MySQL;SQLite` |
| `AIModelsHaveWorkedWith` | `GPT-4o;Claude;Gemini` |
| `DevEnvsHaveWorkedWith` | `VS Code;JetBrains;Vim` |
| `PlatformHaveWorkedWith` | `AWS;Azure;Google Cloud` |

Typowe pytanie dla tego obszaru: *ilu respondentów używało Pythona
i jednocześnie pracowało z PostgreSQL?*

---

# Obszar 8 — Ranking i percentyle

## Strona 1 — Kiedy średnia kłamie

Średnie wynagrodzenie programistów w USA według tego datasetu to okolice $150k.
Brzmi dobrze. Ale jeśli spojrzysz na rozkład, zobaczysz, że ta średnia jest
ciągnięta przez górny ogon — kilka tysięcy osób z wynagrodzeniami powyżej $300k,
$500k, $1M. Mediana jest znacząco niższa. Górny percentyl to inna planeta.

Analityk, który raportuje wyłącznie średnią w zbiorach z outlierami, wprowadza
w błąd — nawet jeśli technicznie liczy poprawnie. Percentyle, mediana i ranking
to narzędzia, które pokazują, gdzie rzeczywiście leży większość danych.

To też obszar, gdzie DAX wymaga precyzji: `PERCENTILE.INC` i `PERCENTILE.EXC`
dają różne wyniki na skończonych zbiorach, a `RANKX` ma kilka subtelnych zachowań
przy remisach i wartościach pustych, które warto znać zanim trafi się na nie
w produkcji.

---

## Strona 2 — Funkcje percentyli i rankingu

### Percentyle i mediana

| Funkcja | Działanie |
|---|---|
| `MEDIAN(kolumna)` | Mediana — odpowiednik 50. percentyla |
| `MEDIANX(tabela, wyrażenie)` | Mediana wyrażenia ewaluowanego per wiersz |
| `PERCENTILE.INC(kolumna, k)` | k-ty percentyl, włącznie z wartościami brzegowymi |
| `PERCENTILE.EXC(kolumna, k)` | k-ty percentyl, z wyłączeniem wartości brzegowych |

> `PERCENTILE.INC(kolumna, 0.5)` jest równoważne `MEDIAN(kolumna)`.
> Różnica między `INC` a `EXC` jest zauważalna przy małych zbiorach
> i wartościach k bliskich 0 lub 1.

### Ranking

```dax
Ranking kraju wg mediany =
RANKX(
    ALL(survey[Country]),
    CALCULATE(MEDIAN(survey[ConvertedCompYearly])),
    ,
    DESC,
    DENSE
)
```

Czwarty argument (`ASC`/`DESC`) — kierunek rankingu.
Piąty argument (`DENSE`/`SKIP`) — zachowanie przy remisach.
`DENSE`: kolejne pozycje bez przerw (1, 2, 2, 3). `SKIP`: z przerwami (1, 2, 2, 4).

---

## Strona 3 — Kolumny kluczowe dla tego obszaru

| Kolumna | Zastosowanie |
|---|---|
| `ConvertedCompYearly` | Główna metryka do percentyli i rankingów |
| `Country` | Wymiar rankingu geograficznego |
| `DevType` | Wymiar rankingu ról zawodowych |
| `WorkExp` | Segmentacja przed obliczeniem percentyli |
| `EdLevel` | Analiza rozkładu zarobków wg wykształcenia |

---

# Obszar 9 — Modelowanie i relacje

## Strona 1 — Tabela z 172 kolumnami to nie model danych

Przez poprzednie osiem obszarów pracowałeś na płaskiej tabeli — jeden wiersz
to jeden respondent, 172 kolumny, wszystko w jednym miejscu. To wygodne
na etapie eksploracji, ale nieefektywne jako model produkcyjny.

Kolumna `Country` powtarza tę samą wartość dziesiątki tysięcy razy.
`DevType` to string wielowartościowy, który trudno filtrować. `Age` to tekst
z przedziałami, który nie sortuje się naturalnie. Każda z tych rzeczy
to problem, który model gwiazdy rozwiązuje raz, zamiast obchodzić go
w każdej mierze osobno.

Model gwiazdy w Power BI to tabela faktów (transakcje, zdarzenia — tutaj:
odpowiedzi respondentów) otoczona tabelami wymiarów (kraje, role, technologie).
Relacje między nimi pozwalają `RELATED` i `RELATEDTABLE` przenosić wartości
między tabelami bez pisania `FILTER` w każdej mierze.

---

## Strona 2 — Nawigacja po relacjach

### Funkcje relacyjne

| Funkcja | Kierunek | Działanie |
|---|---|---|
| `RELATED(kolumna)` | Wiele → jeden | Pobiera wartość z tabeli po stronie „jeden" |
| `RELATEDTABLE(tabela)` | Jeden → wiele | Zwraca tabelę powiązanych wierszy po stronie „wiele" |
| `USERELATIONSHIP(kol1, kol2)` | Modyfikator w CALCULATE | Aktywuje nieaktywną relację na czas ewaluacji |

> Power BI pozwala na tylko jedną aktywną relację między dwiema tabelami.
> Jeśli potrzebujesz dwóch ścieżek (np. data wysłania i data odpowiedzi),
> jedna z nich musi być nieaktywna — i aktywowana przez `USERELATIONSHIP`
> wewnątrz `CALCULATE`.

### Przykładowy model dla tego datasetu

```
DimCountry (CountryKey, CountryName, Region)
    ↓ (1:N)
FactSurvey (ResponseId, CountryKey, RoleKey, WorkExp, CompTotal, ...)
    ↓ (N:1)
DimRole (RoleKey, RoleName, RoleCategory)
```

---

## Strona 3 — Kolumny kluczowe dla tego obszaru

Budowanie modelu oznacza wydzielenie kolumn do osobnych tabel wymiarów.

| Kolumna źródłowa | Tabela docelowa | Klucz |
|---|---|---|
| `Country` | `DimCountry` | `CountryKey` |
| `DevType` | `DimRole` | `RoleKey` |
| `Age` | `DimDemographic` | `AgeKey` |
| `EdLevel` | `DimDemographic` | `EdLevelKey` |
| `Employment` | `DimEmployment` | `EmploymentKey` |

---

# Obszar 10 — Zaawansowane wzorce analityczne

## Strona 1 — Miary, które wiedzą, gdzie są

W poprzednich dziewięciu obszarach każda miara była statyczna w sensie
kontekstowym — liczyła to samo niezależnie od tego, co użytkownik zaznaczył
na stronie raportu. Albo prawie — `ALLSELECTED` z Obszaru 3 był pierwszym
krokiem w tym kierunku.

Zaawansowane wzorce analityczne to miary kontekstowo-świadome: wiedzą,
czy użytkownik wybrał jeden kraj czy wiele, czy slicer jest aktywny, na którym
poziomie hierarchii działa wizualizacja. Pozwala to budować raporty, które
reagują na selekcję bez powielania miar — jeden `SELECTEDVALUE` zastępuje
dziesiąt wariantów tej samej logiki.

To ostatni obszar tego wyzwania. Nie dlatego, że tutaj kończy się DAX —
ale dlatego, że wzorce z tego obszaru są sensowne dopiero wtedy, gdy rozumiesz
wszystko, co było przed nimi.

---

## Strona 2 — Wzorce kontekstowo-świadome

### Odczyt selekcji użytkownika

| Funkcja | Działanie |
|---|---|
| `SELECTEDVALUE(kolumna, [jeśli_wiele])` | Zwraca wartość jeśli wybrano dokładnie jedną — inaczej wartość domyślną |
| `HASONEVALUE(kolumna)` | TRUE jeśli w kontekście filtru jest dokładnie jedna wartość |
| `ISINSCOPE(kolumna)` | TRUE jeśli kolumna jest aktywnym poziomem grupowania w wizualizacji |
| `VALUES(kolumna)` | Tabela unikalnych wartości w bieżącym kontekście filtru |

### Modyfikacja filtrów z zachowaniem kontekstu

| Funkcja | Działanie |
|---|---|
| `KEEPFILTERS(wyrażenie)` | Dodaje filtr zamiast go zastępować — filtry się nakładają |

> `CALCULATE(miara, FILTER(ALL(tabela), warunek))` zastępuje istniejący filtr.
> `CALCULATE(miara, KEEPFILTERS(FILTER(tabela, warunek)))` nakłada nowy filtr
> na istniejący. Różnica widoczna dopiero gdy na raporcie jest aktywny slicer.

### Wzorzec dynamicznego tytułu

```dax
Tytuł wykresu =
IF(
    HASONEVALUE(survey[Country]),
    "Wynagrodzenia — " & SELECTEDVALUE(survey[Country]),
    "Wynagrodzenia — wszystkie kraje"
)
```

### Wzorzec semi-additive (zachowanie przy agregacji po czasie / hierarchii)

Miara, która sumuje się wzdłuż jednego wymiaru, ale dla innego bierze ostatnią
wartość (np. stany końcowe kont, liczba aktywnych użytkowników). W tym datasecie
odpowiednikiem jest miara zachowująca się inaczej na poziomie kraju niż
na poziomie regionu — obsługiwana przez `ISINSCOPE`.

---

## Strona 3 — Kolumny kluczowe dla tego obszaru

| Kolumna | Zastosowanie |
|---|---|
| `Country` | `SELECTEDVALUE` dla dynamicznych tytułów i etykiet |
| `DevType` | `HASONEVALUE` do warunkowego wyświetlania szczegółów |
| `Age` | `ISINSCOPE` przy hierarchiach demograficznych |
| `ConvertedCompYearly` | Metryka we wzorcach semi-additive |
| `Employment` | Filtr nakładany przez `KEEPFILTERS` |

