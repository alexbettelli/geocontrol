# Gruppo 16

**Voto progetto (somma 4 task):** 30.71

## Punteggi Task 1
Criteri di valutazione:
- Business model: 2 %
- Stakeholders: 1 %
- Context diagram: 9 %
- Interfaces: 7 %
- Personas: 2 %
- Stories: 2 %
- Functional requirements (FR): 15 %
- Non‑functional requirements (NFR): 10 %
- Use cases: 10 %
- UCD (User‑Centered Design): 10 %
- Glossario: 10 %
- System design: 5 %
- Deployment diagram: 5 %
- Estimate by size: 3 %
- Product decomposition: 3 %
- Activity decomposition: 3 %
- Summary: 1 %
- Timesheet: 2 %

|   Gruppo |   Business model |   Stakeholders |   Context diagram |   Interfaces |   Personas |   Stories |   FR |   NFR |   Use cases |   UCD |   Glossario |   System design |   Deployment diagram |   est by size |   product decomposition |   activity decomposition |   summary |   timesheet | 8   |   punti |
|---------:|-----------------:|---------------:|------------------:|-------------:|-----------:|----------:|-----:|------:|------------:|------:|------------:|----------------:|---------------------:|--------------:|------------------------:|-------------------------:|----------:|------------:|:----|--------:|
|       16 |              100 |            100 |               100 |          100 |          0 |        50 |   95 |   100 |          80 |    95 |          25 |              50 |                   90 |           100 |                     100 |                      100 |       100 |         100 |     |    6.66 |

## Commenti Task 1
|   Gruppo | Commento Business model   | Commento Stakeholders   | Commento Context diagram   | Commento Interfaces   | Commento Personas                              | Commento Stories                                                       | Commento FR                                                                                           | Commento NFR   | Commento Use cases                                                                                                                                                        | Commento UCD                | Commento Glossario                         | Commento System design                                               | Commento Deployment diagram                                                     | Commento est by size   | Commento product decomposition   | Commento activity decomposition   | Commento summary   |
|---------:|:--------------------------|:------------------------|:---------------------------|:----------------------|:-----------------------------------------------|:-----------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------|:---------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------|:-------------------------------------------|:---------------------------------------------------------------------|:--------------------------------------------------------------------------------|:-----------------------|:---------------------------------|:----------------------------------|:-------------------|
|       16 |                           |                         |                            |                       | nessuna caratterizzazione reale delle personas | lacunose, non ci sono cenni a tutte le possibilita offerte dal sistema | il sistema non converte in timezone locale, normalizza solo quello che ricve in utc e restituisce utc |                | poco dettaglio sugli errori, non c e differenza tra invio automatico e manuale delle misure, usa sepre lo stesso endpoint (non e previsto un inserimento manuale di dati) | gateway e un operator/admin | relazioni errate e circolari, confusissimo | manca db, server? Stiamo sviluppando li back end, dove lo trovo qui? | front end non esplicitamente citato e messo in opera, non fa parte del back end |                        |                                  |                                   |                    |

## Punteggi Task 2
**Griglia valutazione Acceptance Test:**

| Failure | Percentuale |
|:-------|:-----------|
| 0       | 100% |
| 1‑5     | 95%  |
| 6‑20    | 90%  |
| 21‑40   | 80%  |
| 41‑60   | 70%  |
| 61‑80   | 60%  |
| 81‑100  | 50%  |
| 101‑149 | 30%  |
| 150‑200 | 20%  |

|   Gruppo |   Statement Coverage |   Branch Coverage |   Function Coverage |   Line Coverage |   #Fails Acceptance |   pt_Statement Cov |   pt_Branch Coverage |   pt_Function Coverage |   pt_Line Coverage |   fail_pct |   pt_acceptances |   punti |
|---------:|---------------------:|------------------:|--------------------:|----------------:|--------------------:|-------------------:|---------------------:|-----------------------:|-------------------:|-----------:|-----------------:|--------:|
|       16 |                 99.2 |             91.66 |                98.8 |           99.18 |                   2 |               1.69 |                 1.56 |                   1.68 |               1.69 |       0.95 |             9.69 |    16.3 |

## Punteggi Task 3
**Griglia valutazione Task 3 (linee modificate → percentuale):**

| Intervallo | Percentuale |
|:-----------|:-----------|
| 0             | 100% |
| 1‑50          | 95%  |
| 51‑100        | 90%  |
| 101‑200       | 80%  |
| 201‑300       | 70%  |
| 301‑400       | 60%  |
| 401‑500       | 50%  |
| 501‑600       | 40%  |
| 601‑700       | 30%  |
| 801‑900       | 20%  |
| 901‑1000      | 10%  |

|   Gruppo |   Insertions |   Deletions |   Totale |   pct_total |   points5 |
|---------:|-------------:|------------:|---------:|------------:|----------:|
|       16 |            1 |           2 |        3 |        0.95 |      4.75 |

## Punteggi Task 4
|   Gruppo |   Docker |   punti |
|---------:|---------:|--------:|
|       16 |      100 |       3 |

## Contributo Studenti
Il coefficiente di contributo di ciascun studente si basa sulla percentuale di commit effettuati nel proprio gruppo (`commit / totale_commit`).
Gruppo di **4 persone** – soglie del coefficiente:
- oltre 75 % → 1.5
- 51‑75 % → 1.3
- 36‑50 % → 1.1
- 15‑35 % → 1.0
- 10‑14 % → 0.9
- 5‑9 % → 0.8
- 0‑4 % → 0.6

Gruppo di **3 persone** – soglie:
- oltre 75 % → 1.5
- 61‑75 % → 1.2
- 41‑60 % → 1.1
- 20‑40 % → 1.0
- 5‑9 % → 0.8
- 0‑4 % → 0.6

Il coefficiente catme pesa 0.8, quello dei commit 0.2, poi si scala in modo che il valore più alto del gruppo valga 1 e gli altri proporzionalmente.

|     ID | Cognome    | Nome           |   coefficiente catme |   commit |   coefficiente commit |   coefficiente progetto scalato |
|-------:|:-----------|:---------------|---------------------:|---------:|----------------------:|--------------------------------:|
| 338059 | BETTELLI   | ALEX           |                 1.05 |       26 |                   1   |                            1    |
| 339126 | VIGE       | ELIA FRANCESCO |                 0.83 |       49 |                   1.1 |                            0.85 |
| 304809 | ZITO       | MATTEO         |                 0.68 |       21 |                   1   |                            0.72 |
| 349024 | BECCIOLINI | RICCARDO       |                 1.04 |       31 |                   1   |                            0.99 |

## Calcolo voti individuali
Per ciascun appello: `0,6 × voto esame + 0,4 × voto progetto`.
- Se il voto esame è **< 18** il risultato è **INS** (insufficiente).
- Se il totale è **≥ 32,5** viene assegnato **30 L**.
- Gli studenti con `esperimento = 1` ricevono **+1 punto** sul voto finale dell’appello (senza superare 30).

## Voti Studenti
|     ID | Cognome    | Nome           |   voto progetto |   esperimento | voto primo appello   | voto finale primo appello   | voto secondo appello   | voto finale secondo appello   |
|-------:|:-----------|:---------------|----------------:|--------------:|:---------------------|:----------------------------|:-----------------------|:------------------------------|
| 338059 | BETTELLI   | ALEX           |           30.71 |             0 | 22,33                | 26                          |                        |                               |
| 339126 | VIGE       | ELIA FRANCESCO |           26.1  |             0 | 22,83                | 25                          |                        |                               |
| 304809 | ZITO       | MATTEO         |           22.11 |             1 | 28,97                | 28                          |                        |                               |
| 349024 | BECCIOLINI | RICCARDO       |           30.4  |             1 |                      |                             | 25,53                  | 29                            |