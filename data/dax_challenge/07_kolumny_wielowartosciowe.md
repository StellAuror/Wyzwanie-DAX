---
type: teoria
version: 2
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