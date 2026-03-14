# Wymiary modelu — wartości i rozkład

> Wszystkie liczniki pokazują liczbę respondentów (`COUNTROWS(f_Respondents)`) po filtrowaniu przez dany wymiar.
> `d_Country` pominięty (178 wartości > limit 50).

---

## d_Age — Przedział wiekowy

*SortByColumn: `Age_Sort`*

| Wartość | Liczba respondentów |
|---|--:|
| 18–24 years old | 9 209 |
| 25–34 years old | 16 518 |
| 35–44 years old | 13 241 |
| 45–54 years old | 6 274 |
| 55–64 years old | 2 625 |
| 65 years or older | 942 |
| Prefer not to say | 377 |

---

## d_EdLevel — Poziom wykształcenia

*SortByColumn: `EdLevel_Sort`*

| Wartość | Liczba respondentów |
|---|--:|
| Primary/elementary school | 582 |
| Secondary school (e.g. American high school) | 3 630 |
| Some college/university study without earning a degree | 6 182 |
| Associate degree (A.A., A.S., etc.) | 1 562 |
| Bachelor's degree (B.A., B.S., B.Eng., etc.) | 20 277 |
| Master's degree (M.A., M.S., M.Eng., MBA, etc.) | 12 588 |
| Professional degree (JD, MD, Ph.D, Ed.D, etc.) | 2 624 |
| Other (please specify) | 699 |
| NA | 1 042 |

---

## d_Employment — Status zatrudnienia

| Wartość | Liczba respondentów |
|---|--:|
| Employed | 33 749 |
| Independent contractor, freelancer, or self-employed | 6 707 |
| Student | 4 428 |
| Not employed | 2 227 |
| Retired | 708 |
| I prefer not to say | 515 |
| NA | 852 |

---

## d_RemoteWork — Tryb pracy

*SortByColumn: `RemoteWork_Sort`*

| Wartość | Liczba respondentów |
|---|--:|
| In-person | 6 042 |
| Hybrid (some remote, leans heavy to in-person) | 6 731 |
| Hybrid (some in-person, leans heavy to flexibility) | 5 831 |
| Your choice (very flexible) | 4 244 |
| Remote | 10 931 |
| NA | 15 407 |

---

## d_OrgSize — Wielkość organizacji

*SortByColumn: `OrgSize_Sort`*

| Wartość | Liczba respondentów |
|---|--:|
| Just me – freelancer, sole proprietor, etc. | 1 762 |
| Less than 20 employees | 5 600 |
| 20 to 99 employees | 6 688 |
| 100 to 499 employees | 6 108 |
| 500 to 999 employees | 2 361 |
| 1,000 to 4,999 employees | 4 156 |
| 5,000 to 9,999 employees | 1 604 |
| 10,000 or more employees | 4 965 |
| I don't know | 932 |
| NA | 15 010 |

---

## d_JobSat — Satysfakcja z pracy

*Skala numeryczna 0–10 (0 = brak satysfakcji, 10 = bardzo wysoka). SortByColumn: `JobSat_Sort`*

| Ocena | Liczba respondentów |
|---|--:|
| 0 | 241 |
| 1 | 165 |
| 2 | 439 |
| 3 | 811 |
| 4 | 803 |
| 5 | 1 896 |
| 6 | 3 229 |
| 7 | 5 589 |
| 8 | 6 972 |
| 9 | 3 598 |
| 10 | 2 924 |
| NA | 22 518 |

---

## d_ICorPM — Rola w organizacji

| Wartość | Liczba respondentów |
|---|--:|
| Individual contributor | 28 340 |
| People manager | 4 902 |
| NA | 15 944 |

---

## d_MainBranch — Główna rola respondenta

| Wartość | Liczba respondentów |
|---|--:|
| I am a developer by profession | 37 463 |
| I am not primarily a developer, but I write code sometimes as part of my work/studies | 4 894 |
| I am learning to code | 2 584 |
| I code primarily as a hobby | 1 924 |
| I used to be a developer by profession, but no longer am | 1 325 |
| I work with developers or my work supports developers but am not a developer by profession | 996 |

---

## d_AIThreat — AI jako zagrożenie dla pracy

| Wartość | Liczba respondentów |
|---|--:|
| No | 22 956 |
| I'm not sure | 7 700 |
| Yes | 5 417 |
| NA | 13 113 |

---

## d_Industry — Branża

| Wartość | Liczba respondentów |
|---|--:|
| Software Development | 16 281 |
| Other | 2 667 |
| Internet, Telecomm or Information Services | 1 698 |
| Fintech | 1 690 |
| Healthcare | 1 397 |
| Banking/Financial Services | 1 437 |
| Manufacturing | 1 314 |
| Government | 1 183 |
| Higher Education | 1 167 |
| Retail and Consumer Services | 1 053 |
| Transportation, or Supply Chain | 910 |
| Computer Systems Design and Services | 894 |
| Media & Advertising Services | 773 |
| Energy | 742 |
| Insurance | 434 |
| NA | 15 546 |

---

## d_Country — Kraj zamieszkania

**178 unikalnych wartości** — lista pominięta (> 50 wartości).

---

## Tabele pomostowe (bf_*)

> Ukryte w widoku raportu. Relacje Many:One z filtrowaniem w obu kierunkach do `f_Respondents`.

| Tabela | Wiersze | Dyst. respondentów | Opis |
|---|--:|--:|---|
| `bf_Technologies` | 3 006 828 | 49 191 | Technologie (Language, Database, Platform, Webframe, DevEnv, AIModel, OfficeStack, CommPlatform, SOTag) × status (HaveWorked / WantToWork / Admired) |
| `bf_MultiSelect` | 1 152 140 | 49 191 | Wielokrotny wybór: DevType, LearnCode, AILearnHow, SO_Dev_Content, AIFrustration, AIAgent_Uses i inne (14 pytań) |
| `bf_AITool` | 547 169 | 49 191 | Adopcja AI per zadanie: currently mostly/partially AI, plan to, don't plan to |
| `bf_Rankings` | 2 213 595 | 49 191 | Rankingi: TechEndorse (10 pozycji), TechOppose (10), JobSatPoints (15), SO_Actions (10) |
