# Wyzwania DAX — część 4

Poziomy trudności: ⭐ początkujący · ⭐⭐ średni · ⭐⭐⭐ średniozaawansowany

---

# 10. Zaawansowane wzorce analityczne

---

## ⭐ SELECTEDVALUE — miara, która „wie", co wybrałeś

`SELECTEDVALUE(kolumna, [wartość_domyślna])` zwraca wartość, gdy w bieżącym kontekście filtru pozostaje dokładnie jedna unikalna wartość kolumny. Gdy wybranych wartości jest wiele (lub zero) — zwraca wartość domyślną. Najczęstsze zastosowanie to dynamiczne tytuły kart i etykiety.

**Zadanie**

Stwórz trzy miary:

```dax
Wybrany kraj =
SELECTEDVALUE(d_Country[Country], "wszystkie kraje")

Mediana comp =
MEDIAN(f_Respondents[ConvertedCompYearly])

Tytuł — mediana wynagrodzenia =
"Mediana wynagrodzenia — " & SELECTEDVALUE(d_Country[Country], "wszystkie kraje")
```

Umieść `Mediana comp` na karcie (*Card*), a `Tytuł — mediana wynagrodzenia` jako dynamiczny tytuł tej karty (zakładka *Format → Tytuł → Tekst tytułu → fx*). Dodaj slicer `d_Country[Country]`.

**Pytania do przemyślenia**

1. Zaznacz Polskę, a następnie jednocześnie Polskę i USA. Co wyświetla karta tytułu w każdym przypadku? Dlaczego `SELECTEDVALUE` zwraca wartość domyślną przy wielu selekcjach?
2. Zastąp `SELECTEDVALUE(d_Country[Country], "wszystkie kraje")` przez `VALUES(d_Country[Country])` wewnątrz `"... " & [...]`. Jaki błąd pojawi się w Power BI? Co to mówi o typach zwracanych przez `VALUES` a `SELECTEDVALUE`?
3. `SELECTEDVALUE(d_Country[Country])` bez wartości domyślnej — co zwraca, gdy wybrano wiele krajów? Sprawdź, wyświetlając miarę `Wybrany kraj` na karcie bez slicera.

---

## ⭐ HASONEVALUE — warunkowe wyświetlanie szczegółów

`HASONEVALUE(kolumna)` zwraca `TRUE`, gdy w kontekście filtru jest dokładnie jedna wartość kolumny. Używany w `IF`, pozwala wyświetlać różne metryki w zależności od poziomu szczegółowości — bez powielania miar.

**Zadanie**

Stwórz miarę zachowującą się inaczej przy jednej vs wielu selekcjach:

```dax
Wynagrodzenie kontekstowe =
IF(
    HASONEVALUE(d_Country[Country]),
    MEDIAN(f_Respondents[ConvertedCompYearly]),
    CALCULATE(
        MEDIAN(f_Respondents[ConvertedCompYearly]),
        ALL(d_Country)
    )
)
```

Umieść miarę na karcie. Przetestuj przy:
- braku slicera (powinna pokazać globalną medianę),
- jednym wybranym kraju,
- wielu wybranych krajach (globalną medianę).

Następnie utwórz tabelę z `d_Country[Country]` i `Wynagrodzenie kontekstowe` — obserwuj, jak miara zachowuje się per wiersz.

**Pytania do przemyślenia**

1. W tabeli z `d_Country[Country]` każdy wiersz ma jeden kraj w kontekście — czy `HASONEVALUE(d_Country[Country])` zwraca `TRUE` per wiersz? Sprawdź, dodając miarę `Czy jeden kraj = IF(HASONEVALUE(d_Country[Country]), "TAK", "NIE")`.
2. W wierszu *Łącznie* tabeli — co pokazuje `Wynagrodzenie kontekstowe`? `HASONEVALUE` jest tam `TRUE` czy `FALSE`?
3. Przepisz miarę używając `SELECTEDVALUE(d_Country[Country])` zamiast `HASONEVALUE`. Czy daje ten sam wynik? Który wzorzec jest czytelniejszy?

---

## ⭐⭐ KEEPFILTERS — filtry, które się kumulują

`CALCULATE` z `FILTER(ALL(kolumna), warunek)` **zastępuje** istniejący filtr na tej kolumnie nowym. `KEEPFILTERS` **nakłada** nowy filtr na istniejący — oba muszą być spełnione. Różnica jest niewidoczna bez aktywnego slicera, co czyni ją łatwą do przeoczenia.

**Zadanie**

Stwórz trzy miary i wyświetl je w tabeli z `d_Employment[Employment]`:

```dax
Respondenci (wszyscy) =
COUNTROWS(f_Respondents)

Respondenci (zastąp filtr — Employed) =
CALCULATE(
    COUNTROWS(f_Respondents),
    d_Employment[Employment] = "Employed, full-time"
)

Respondenci (kumuluj filtr — Employed) =
CALCULATE(
    COUNTROWS(f_Respondents),
    KEEPFILTERS(d_Employment[Employment] = "Employed, full-time")
)
```

Dodaj slicer `d_RemoteWork[RemoteWork]` i zaznacz "Remote". Obserwuj różnicę.

**Pytania do przemyślenia**

1. Bez slicera `d_RemoteWork` — obie miary `Respondenci (zastąp filtr)` i `Respondenci (kumuluj filtr)` wyglądają na identyczne dla wszystkich wierszy tabeli `d_Employment`. Dlaczego?
2. Po zaznaczeniu "Remote" w slicerze — co różni się w wierszu dla `"Employed, full-time"`? Która miara ignoruje slicer, a która go uwzględnia?
3. Dodaj slicer `d_Country[Country]` i zaznacz Niemcy. Teraz zaznacz jednocześnie "Remote" i Niemcy. Jak zachowują się obie miary w wierszu `"Employed, full-time"` — co jest teraz "aktualne filtrowanie", które `KEEPFILTERS` kumuluje?

---

## ⭐⭐ ISINSCOPE — miara świadoma poziomów macierzy

`ISINSCOPE(kolumna)` zwraca `TRUE`, gdy dana kolumna jest aktywnym wymiarem grupowania w wizualizacji (*Matrix*, *Table*). Pozwala kontrolować, co wyświetla się na poszczególnych poziomach hierarchii — inaczej na poziomie kraju, inaczej w wierszu zbiorczym.

**Zadanie**

Stwórz jedną miarę zachowującą się inaczej na różnych poziomach macierzy:

```dax
Mediana z opisem poziomu =
SWITCH(
    TRUE(),
    ISINSCOPE(d_Country[Country]) && ISINSCOPE(d_EdLevel[EdLevel]),
        FORMAT(MEDIAN(f_Respondents[ConvertedCompYearly]), "#,0") & " (kraj × wykształcenie)",
    ISINSCOPE(d_Country[Country]),
        FORMAT(MEDIAN(f_Respondents[ConvertedCompYearly]), "#,0") & " (kraj)",
    ISINSCOPE(d_EdLevel[EdLevel]),
        FORMAT(MEDIAN(f_Respondents[ConvertedCompYearly]), "#,0") & " (wykształcenie)",
    FORMAT(
        CALCULATE(MEDIAN(f_Respondents[ConvertedCompYearly]), ALL(f_Respondents)),
        "#,0"
    ) & " (globalnie)"
)
```

Umieść `d_Country[Country]` w *Wiersze* macierzy (*Matrix*), `d_EdLevel[EdLevel]` w *Kolumny*, a `Mediana z opisem poziomu` jako wartość.

**Pytania do przemyślenia**

1. Wiersz zbiorczy (*Grand Total*) macierzy — jaki sufiks pokazuje miara? Dlaczego `ISINSCOPE(d_Country[Country])` jest tam `FALSE`?
2. Rozwiń jeden kraj — wiersz z wartością kraju (przed rozwinięciem) vs wiersz ze skrzyżowaniem kraj × wykształcenie — czy etykiety się różnią? Jak?
3. Zastąp `SWITCH(TRUE(), ...)` logiką `IF(ISINSCOPE(...), ..., ...)`. Który wzorzec jest łatwiejszy do rozszerzenia o dodatkowe poziomy hierarchii?

---

## ⭐⭐⭐ Kompletna miara kontekstowo-świadoma

Łączenie `SELECTEDVALUE`, `HASONEVALUE`, `ISINSCOPE` i `KEEPFILTERS` w jednej mierze pozwala budować wskaźniki, które: (1) reagują na selekcję slicera, (2) pokazują właściwy poziom agregacji, (3) nie ignorują aktywnych filtrów użytkownika.

**Zadanie**

Stwórz miarę będącą **wskaźnikiem satysfakcji z pracy** — `JobSat` jest przechowywane jako tekst `"0"–"10"`. Miara powinna:
- globalnie (bez filtra na kraj) — liczyć % respondentów z `JobSat` ≥ 7,
- gdy slicer wybrał jeden kraj — pokazywać `"[kraj]: X% zadowolonych"`,
- gdy slicer wybrał wiele krajów — zachowywać się jak globalna, ale tylko dla wybranych krajów (KEEPFILTERS).

```dax
% zadowolonych z pracy =
VAR Zadowoleni =
    CALCULATE(
        COUNTROWS(f_Respondents),
        KEEPFILTERS(f_Respondents[JobSat] + 0 >= 7)
    )
VAR Wszyscy =
    COUNTROWS(f_Respondents)
VAR Odsetek =
    DIVIDE(Zadowoleni, Wszyscy)
VAR Kraj =
    SELECTEDVALUE(d_Country[Country])
RETURN
IF(
    HASONEVALUE(d_Country[Country]),
    Kraj & ": " & FORMAT(Odsetek, "0.0%") & " zadowolonych",
    FORMAT(Odsetek, "0.0%") & " zadowolonych"
    & IF(ISFILTERED(d_Country[Country]), " (filtr aktywny)", "")
)
```

Umieść miarę na karcie. Przetestuj: brak slicera → jeden kraj → wiele krajów.

**Pytania do przemyślenia**

1. `f_Respondents[JobSat] + 0 >= 7` — dlaczego `+ 0`? Co stałoby się z `f_Respondents[JobSat] >= 7` jeśli kolumna jest tekstowa? Jak inaczej można by dokonać tej konwersji?
2. `ISFILTERED(d_Country[Country])` zwraca `TRUE` nawet gdy wybrano wiele krajów. Jak różni się od `HASONEVALUE`? Kiedy przydałoby się `ISCROSSFILTERED` zamiast `ISFILTERED`?
3. `KEEPFILTERS(f_Respondents[JobSat] + 0 >= 7)` vs `f_Respondents[JobSat] + 0 >= 7` jako drugi argument `CALCULATE` bez `KEEPFILTERS` — czy wyniki się różnią? Kiedy `KEEPFILTERS` ma znaczenie dla filtru na `JobSat`?
