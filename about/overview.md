# Przegląd danych — Stack Overflow Developer Survey

## Źródło danych

- **Ankieta:** Stack Overflow Annual Developer Survey
- **Pliki źródłowe:** `data/survey_results_public_part1-5.csv` (5 plików CSV), `data/survey_results_schema.csv`
- **Tabela fakt. (oryginalna):** łączona w Power Query jako `OriginalData`

## Statystyki ogólne

| Miara | Wartość |
|---|---|
| Liczba respondentów | **49 186** |
| Liczba kolumn w f_Respondents | 45 |
| Śr. staż zawodowy | ~13,4 roku |
| Śr. lata kodowania (w tym edukacja) | ~16,6 roku |
| Odsetek używających narzędzi AI | ~68,5% |
| Liczba krajów | 178 |

---

## Struktura modelu semantycznego

```
d_Country      ─┐
d_Age          ─┤
d_EdLevel      ─┤
d_Employment   ─┤
d_OrgSize      ─┤
d_RemoteWork   ─┼─── (Many:One, 1 kierunek) ───► f_Respondents ◄─── _Measures
d_Industry     ─┤
d_JobSat       ─┤
d_ICorPM       ─┤
d_MainBranch   ─┤
d_AIThreat     ─┘

bf_Technologies ─┐
bf_MultiSelect  ─┤─── (Many:One, oba kierunki) ───► f_Respondents
bf_AITool       ─┤
bf_Rankings     ─┘
```

### Tabele w modelu

| Tabela | Typ | Opis |
|---|---|---|
| `f_Respondents` | Fakty | 1 wiersz na respondenta; 45 kolumn demograficznych i dotyczących pracy |
| `d_Country` | Wymiar | 178 unikalnych krajów |
| `d_Age` | Wymiar | Przedziały wiekowe (7 wartości) |
| `d_EdLevel` | Wymiar | Poziom wykształcenia (9 wartości) |
| `d_Employment` | Wymiar | Status zatrudnienia (7 wartości) |
| `d_OrgSize` | Wymiar | Wielkość organizacji (10 wartości) |
| `d_RemoteWork` | Wymiar | Tryb pracy (6 wartości) |
| `d_Industry` | Wymiar | Branża (16 wartości) |
| `d_JobSat` | Wymiar | Satysfakcja z pracy (skala 0–10) |
| `d_ICorPM` | Wymiar | Individual contributor vs People manager (3 wartości) |
| `d_MainBranch` | Wymiar | Główna rola respondenta (6 wartości) |
| `d_AIThreat` | Wymiar | Postrzeganie AI jako zagrożenia (4 wartości) |
| `bf_Technologies` | Bridge | ~3 mln wierszy; technologie × kategoria × status (HaveWorked / WantToWork / Admired) |
| `bf_MultiSelect` | Bridge | ~1,15 mln wierszy; pytania wielokrotnego wyboru (DevType, LearnCode, AI, itp.) |
| `bf_AITool` | Bridge | ~547 tys. wierszy; adopcja AI per zadanie (currently / plan / don't plan) |
| `bf_Rankings` | Bridge | ~2,2 mln wierszy; odpowiedzi rankingowe (TechEndorse, TechOppose, JobSat, SO_Actions) |
| `_Measures` | Miary | Tabela pomocnicza na miary DAX |

### Uwagi projektowe
- Tabele `bf_*` są **ukryte** w widoku raportu — służą wyłącznie jako mosty dla DAX.
- Wymiary `d_*` są **obliczane (DAX)** na podstawie DISTINCT z `f_Respondents` — brak ETL w Power Query.
- Kolumny `*_Sort` w wymiarach (`Age_Sort`, `EdLevel_Sort`, `OrgSize_Sort`, `RemoteWork_Sort`, `JobSat_Sort`) służą do logicznego sortowania i są ukryte przed użytkownikiem raportu.
- `JobSat` to **skala numeryczna 0–10** (nie tekst opisowy).
