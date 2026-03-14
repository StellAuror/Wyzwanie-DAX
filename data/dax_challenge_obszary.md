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

# Funkcje iteracyjne

## Kiedy kolumna nie wystarczy

W rozdziałach o agregacjach, klasyfikacji i kontekście filtru wszystkie obliczenia działały na kolumnach. To wystarcza do większości raportów. Ale czasem pojawia się pytanie, które wymaga przejścia przez każdy wiersz osobno i policzenia czegoś na poziomie pojedynczego rekordu — zanim cokolwiek zostanie zagregowane.

Klasyczny przykład: chcesz obliczyć średnie wynagrodzenie ważone stażem pracy. `AVERAGE(ConvertedCompYearly)` tego nie zrobi — traktuje każdą osobę równo. Potrzebujesz przemnożyć wynagrodzenie przez staż dla każdego wiersza z osobna, zsumować te iloczyny, a dopiero potem podzielić. To nie jest operacja na kolumnie. To iteracja po tabeli.

X-funkcje to `SUM`, `AVERAGE`, `COUNT`, `MAX`, `MIN` z dopiskiem `X` — co oznacza, że zamiast kolumny przyjmują tabelę i wyrażenie ewaluowane wiersz po wierszu.

---

## Iteracja wiersz po wierszu

### Podstawowe X-funkcje

| Funkcja | Odpowiednik bez X | Różnica |
|---|---|---|
| `SUMX(tabela, wyrażenie)` | `SUM(kolumna)` | Sumuje wynik wyrażenia per wiersz |
| `AVERAGEX(tabela, wyrażenie)` | `AVERAGE(kolumna)` | Uśrednia wynik wyrażenia per wiersz |
| `COUNTX(tabela, wyrażenie)` | `COUNT(kolumna)` | Zlicza niepuste wyniki wyrażenia |
| `MAXX(tabela, wyrażenie)` | `MAX(kolumna)` | Zwraca maksymalny wynik wyrażenia |
| `MINX(tabela, wyrażenie)` | `MIN(kolumna)` | Zwraca minimalny wynik wyrażenia |

> Każda X-funkcja tworzy wewnętrzny kontekst wiersza — podczas iteracji możesz odwoływać się do wartości z bieżącego wiersza. To kontekst wiersza (*row context*), który różni się od kontekstu filtru omawianego w rozdziale o `CALCULATE`.

### RANKX

`RANKX` przyjmuje tabelę, wyrażenie i opcjonalnie kolejność — zwracając pozycję bieżącego elementu w rankingu wyliczonym dla całej tabeli.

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

## Kolumny kluczowe

| Kolumna | Zastosowanie |
|---|---|
| `ConvertedCompYearly` | Podstawa wyrażeń w `SUMX` / `AVERAGEX` |
| `WorkExp` | Wagi w obliczeniach ważonych |
| `YearsCode` | Alternatywna miara doświadczenia |
| `Country` | Kontekst do `RANKX` |
| `DevType` | Ranking ról zawodowych |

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

# Parsowanie kolumn wielowartościowych

## Rzeczywistość danych ankietowych

Ankiety mają cechę, która odróżnia je od danych transakcyjnych: pytania z wielokrotnym wyborem. *Jakich języków programowania używałeś w ciągu ostatniego roku?* — respondent zaznacza pięć odpowiedzi, a w datasecie ląduje to tak:

```
Python;JavaScript;TypeScript;Rust;Go
```

Jedna komórka. Pięć wartości. Żadnego klucza obcego, żadnej tabeli pomocniczej. I tak wygląda ponad 40 kolumn w tym zbiorze — `LanguageHaveWorkedWith`, `DatabaseHaveWorkedWith`, `AIModelsHaveWorkedWith`, `DevEnvsHaveWorkedWith` i dziesiątki innych.

To jeden z powodów, dla których wiele analiz Stack Overflow Survey zatrzymuje się na pytaniach z pojedynczym wyborem. DAX oferuje narzędzia do pracy z takimi danymi — ale wymagają zrozumienia, jak łączyć funkcje tekstowe z logiką warunkową.

---

## Narzędzia do pracy z tekstem

### Wykrywanie wartości w stringu

| Funkcja | Działanie |
|---|---|
| `CONTAINSSTRING(tekst, szukany)` | Zwraca `TRUE` jeśli tekst zawiera podciąg — niewrażliwa na wielkość liter |
| `SEARCH(szukany, tekst, [start], [jeśli_brak])` | Pozycja podciągu — błąd jeśli nie znaleziono |
| `FIND(szukany, tekst, [start], [jeśli_brak])` | Jak `SEARCH`, ale wrażliwa na wielkość liter |

### Transformacja tekstu

| Funkcja | Działanie |
|---|---|
| `SUBSTITUTE(tekst, stary, nowy)` | Zamiana podciągu — przydatna do normalizacji separatorów |
| `LEN(tekst)` | Długość stringa |
| `MID(tekst, start, długość)` | Wycinek stringa |
| `LEFT(tekst, n)` | Pierwsze n znaków |
| `RIGHT(tekst, n)` | Ostatnie n znaków |

> Natywne parsowanie listy rozdzielanej separatorem jest w DAX ograniczone — nie ma odpowiednika `SPLIT`. Złożone rozkładanie wartości na wiersze lepiej wykonać w Power Query przed załadowaniem do modelu. DAX jest właściwy do wykrywania obecności wartości (`CONTAINSSTRING`), nie do rozkładania listy.

---

## Kolumny kluczowe

| Kolumna | Przykładowe wartości |
|---|---|
| `LanguageHaveWorkedWith` | `Python;JavaScript;TypeScript` |
| `DatabaseHaveWorkedWith` | `PostgreSQL;MySQL;SQLite` |
| `AIModelsHaveWorkedWith` | `GPT-4o;Claude;Gemini` |
| `DevEnvsHaveWorkedWith` | `VS Code;JetBrains;Vim` |
| `PlatformHaveWorkedWith` | `AWS;Azure;Google Cloud` |

Typowe pytanie dla tego rozdziału: ilu respondentów używało Pythona i jednocześnie pracowało z PostgreSQL?

---

# Ranking i percentyle

## Kiedy średnia kłamie

Średnie wynagrodzenie programistów w USA według tego datasetu to okolice $150k. Brzmi dobrze. Ale jeśli spojrzysz na rozkład, zobaczysz, że ta średnia jest ciągnięta przez górny ogon — kilka tysięcy osób z wynagrodzeniami powyżej $300k, $500k, $1M. Mediana jest znacząco niższa. Górny decyl to inna planeta.

Analityk, który raportuje wyłącznie średnią w zbiorach z outlierami, wprowadza w błąd — nawet jeśli technicznie liczy poprawnie. Percentyle, mediana i ranking to narzędzia, które pokazują, gdzie rzeczywiście leży większość danych.

To też rozdział, gdzie DAX wymaga precyzji: `PERCENTILE.INC` i `PERCENTILE.EXC` dają różne wyniki na skończonych zbiorach, a `RANKX` ma kilka subtelnych zachowań przy remisach i wartościach pustych, które warto znać zanim trafi się na nie w produkcji.

---

## Percentyle, mediana i ranking

### Percentyle i mediana

| Funkcja | Działanie |
|---|---|
| `MEDIAN(kolumna)` | Mediana — odpowiednik 50. percentyla |
| `MEDIANX(tabela, wyrażenie)` | Mediana wyrażenia ewaluowanego per wiersz |
| `PERCENTILE.INC(kolumna, k)` | k-ty percentyl, włącznie z wartościami brzegowymi |
| `PERCENTILE.EXC(kolumna, k)` | k-ty percentyl, z wyłączeniem wartości brzegowych |

> `PERCENTILE.INC(kolumna, 0.5)` jest równoważne `MEDIAN(kolumna)`. Różnica między `INC` a `EXC` jest zauważalna przy małych zbiorach i wartościach k bliskich 0 lub 1.

### RANKX z obsługą remisów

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

Czwarty argument (`ASC`/`DESC`) — kierunek rankingu. Piąty argument (`DENSE`/`SKIP`) — zachowanie przy remisach: `DENSE` daje sekwencję 1, 2, 2, 3 — `SKIP` daje 1, 2, 2, 4.

---

## Kolumny kluczowe

| Kolumna | Zastosowanie |
|---|---|
| `ConvertedCompYearly` | Główna metryka do percentyli i rankingów |
| `Country` | Wymiar rankingu geograficznego |
| `DevType` | Wymiar rankingu ról zawodowych |
| `WorkExp` | Segmentacja przed obliczeniem percentyli |
| `EdLevel` | Rozkład zarobków wg wykształcenia |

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
