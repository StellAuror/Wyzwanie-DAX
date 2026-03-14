---
type: teoria
version: 2
---

# DAX Challenge

## Skąd pochodzi ten dataset?

Każdego roku Stack Overflow przeprowadza ankietę wśród programistów z całego świata. Stack Overflow to największa platforma Q&A dla programistów — miejsce, do którego trafia większość pytań technicznych i gdzie buduje się duża część wiedzy branżowej. Ich coroczna ankieta to jeden z niewielu zbiorów danych, który próbuje uchwycić przekrojowy obraz całej profesji: kto pisze kod, w czym pisze, ile zarabia, jak pracuje i co myśli o najbliższych zmianach w branży.

Edycja z 2025 roku zebrała odpowiedzi ponad **53 000 respondentów** ze 180 krajów, w 172 kolumnach. To dane realne — z brakami, outlierami, wielowartościowymi polami i rozkładami, które nie są symetryczne. Dokładnie takie, z jakimi pracujesz w praktyce.

---

## Dlaczego ten dataset?

Dane ankietowe mają kilka własności, które czynią je dobrym materiałem do nauki DAX.

Po pierwsze, są **zrozumiałe bez kontekstu domenowego**. Nie musisz znać specyfiki branży finansowej ani logistyki, żeby rozumieć, co znaczy wynagrodzenie, staż pracy czy kraj zamieszkania. Możesz skupić się na DAX-ie, nie na danych.

Po drugie, są **realistycznie niekompletne**. Część respondentów pomijała pytania o wynagrodzenie. Inne kolumny zawierają wartości niemożliwe do zinterpretowania bez dodatkowego czyszczenia. To zmusza do świadomego podejścia do braków — a nie do udawania, że dane zawsze są czyste.

Po trzecie, mają **zróżnicowane typy kolumn**. Liczby, kategorie, daty, wolny tekst, a przede wszystkim kolumny wielowartościowe — gdzie jedna komórka zawiera listę odpowiedzi oddzielonych średnikiem. Ten ostatni typ pojawia się regularnie w danych z systemów ankietowych i formularzy, i jest jednym z bardziej wymagających zagadnień w całym zbiorze.

---

## Czego dotyczą kolejne rozdziały?

Każdy rozdział skupia się na jednym zagadnieniu DAX — od najprostszych agregacji, przez logikę warunkową i kontekst filtru, aż po zaawansowane wzorce analityczne. Wszystkie zadania operują na tym samym datasecie. Oznacza to, że nie tracisz czasu na rozumienie nowych danych przy każdym rozdziale — skupiasz się na funkcjach.

Rozdziały ułożone są w kolejności rosnącej złożoności, ale nie są od siebie ściśle zależne. Jeśli znasz podstawy agregacji, możesz zacząć od `CALCULATE`. Jeśli nie masz pewności co do kontekstu filtru, wróć do wcześniejszego rozdziału — większość błędów w DAX sprowadza się do nierozumienia właśnie tego mechanizmu.

> Zadania w każdym rozdziale są oznaczone poziomem trudności. Nie ma powodu, żeby rozwiązywać wszystkie — warto zatrzymać się tam, gdzie zaczyna boleć.

---

## Struktura datasetu

Dane podzielone są na pięć plików CSV, każdy zawiera ten sam zestaw kolumn. Poniżej kolumny, które będą pojawiać się najczęściej przez wszystkie rozdziały.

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
| `DevType` | Tekst (multi) | Role zawodowe — wartości rozdzielane średnikiem |
| `RemoteWork` | Kategoria | Tryb pracy |
| `EdLevel` | Kategoria | Poziom wykształcenia |
| `LanguageHaveWorkedWith` | Tekst (multi) | Języki programowania używane w ostatnim roku |
| `AIModelsHaveWorkedWith` | Tekst (multi) | Modele AI używane w pracy |

Kolumny oznaczone jako *multi* zawierają wiele wartości w jednej komórce, oddzielonych średnikiem — np. `Python;JavaScript;TypeScript`. Parsowanie tych kolumn to osobny temat, któremu poświęcony jest rozdział o kolumnach wielowartościowych.
