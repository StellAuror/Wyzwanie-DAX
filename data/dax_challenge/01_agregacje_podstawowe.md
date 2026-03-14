---
type: teoria
version: 2
---

# Agregacje podstawowe

## Od czego zaczyna się każdy raport?

Analityka biznesowa kojarzy się z zaawansowanymi modelami i złożonymi metrykami, ale większość raportów, które realnie wpływają na decyzje, sprowadza się do kilku liczb: ile, ile średnio, ile maksymalnie. To nie uproszczenie — to statystyka opisowa jako fundament, na którym działa BI.

DAX dostarcza do tego dedykowany zestaw funkcji agregujących. Działają szybko, mają przewidywalne zachowanie i kilka nieoczywistych niuansów — szczególnie w kwestii obsługi wartości pustych — które warto znać zanim zacznie się budować bardziej złożone miary na ich podstawie.

---

## Osiem funkcji i jeden niuans, który często gryzie

Funkcje tego rozdziału przyjmują **kolumnę** jako argument. Odróżnia je to od funkcji iteracyjnych (`SUMX`, `AVERAGEX`), które przyjmują **wyrażenie** i ewaluują je dla każdego wiersza — do tych wrócimy w rozdziale o funkcjach iteracyjnych.

### Zliczanie

| Funkcja | Co zlicza |
|---|---|
| `COUNT(kolumna)` | Wartości **liczbowe** — ignoruje tekst i puste |
| `COUNTA(kolumna)` | Wszystkie **niepuste** wartości — liczby, tekst, daty |
| `COUNTROWS(tabela)` | Wiersze tabeli, niezależnie od zawartości |
| `COUNTBLANK(kolumna)` | Komórki puste lub NULL |

> `COUNTROWS` jest w praktyce preferowany nad `COUNT` i `COUNTA` — operuje na poziomie tabeli, co przekłada się na czytelniejszy kod i lepszą wydajność.

### Suma, średnia, wartości skrajne

| Funkcja | Znaczenie |
|---|---|
| `SUM(kolumna)` | Suma wartości liczbowych |
| `AVERAGE(kolumna)` | Średnia arytmetyczna |
| `MIN(kolumna)` | Wartość minimalna — działa też na tekście i datach |
| `MAX(kolumna)` | Wartość maksymalna — działa też na tekście i datach |

> `AVERAGE` pomija `BLANK` — traktuje je jako brak danych, nie zero. W datasecie z lukami w odpowiedziach (jak `CompTotal`) robi to istotną różnicę w wyniku.

---

## 53 000 programistów jako materiał ćwiczeniowy

Zadania tego rozdziału opierają się na Stack Overflow Developer Survey 2025 — odpowiedziach ponad **53 000 programistów** z całego świata, zebranych w 172 kolumnach. Dane są realne, zawierają braki i nie wymagają znajomości domeny — wynagrodzenia, staż pracy, kraj zamieszkania są zrozumiałe bez kontekstu branżowego.

### Kolumny kluczowe dla tego rozdziału

| Kolumna | Typ | Opis |
|---|---|---|
| `ResponseId` | Tekst | Unikalny identyfikator respondenta |
| `Age` | Kategoria | Przedział wiekowy |
| `Country` | Tekst | Kraj zamieszkania |
| `WorkExp` | Liczba | Lata doświadczenia zawodowego |
| `YearsCode` | Liczba | Lata pisania kodu ogółem |
| `CompTotal` | Liczba | Wynagrodzenie w lokalnej walucie |
| `ConvertedCompYearly` | Liczba | Wynagrodzenie przeliczone na USD rocznie |
| `Employment` | Kategoria | Forma zatrudnienia |

`CompTotal` i `ConvertedCompYearly` to główne pola liczbowe. `WorkExp` i `YearsCode` — podstawa miar opartych na stażu. `ResponseId` — punkt wyjścia do zliczania respondentów przez `COUNTROWS`.
