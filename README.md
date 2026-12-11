# Regneklynge (Python)

Skoleoppgave i objektorientert programmering: en modell av et datasenter med regneklynger, der hver regneklynge består av racks med noder. Programmet leser to regneklynger fra fil og skriver ut nøkkeltall om dem. Det finnes også en [Java-versjon](https://github.com/robertegelund/regnecluster-java).

## Filer

| Fil | Rolle |
|---|---|
| `hovedprogram.py` | Leser inn regneklyngene Abel og Saga og skriver ut informasjon om dem |
| `datasenter.py` | `Datasenter`: leser regneklynger fra fil og skriver ut statistikk |
| `regneklynge.py` | `Regneklynge`: holder racks og setter inn noder |
| `rack.py` | `Rack`: et rack med noder |
| `node.py` | `Node`: en node med minne og antall prosessorer |
| `abel.txt`, `saga.txt` | Inndata for de to regneklyngene |
| `datastrukturtegning.pdf` | Tegning av datastrukturen |

## Inndata

Første linje er hvor mange noder som får plass i ett rack. Hver av de neste linjene beskriver en gruppe like noder:

```
antallNoder minneGB antallProsessorer
```

`abel.txt` har for eksempel 12 noder per rack, 650 noder med 64 GB og 1 prosessor, og 16 noder med 1024 GB og 2 prosessorer.

## Kjøre programmet

Krever Python 3 og ingen andre pakker. Kjør fra repoets mappe, siden filene leses med relative stier:

```bash
python3 hovedprogram.py
```

Utskriften viser antall racks, antall prosessorer og hvor mange noder som har minst 32, 64 og 128 GB minne, for både Abel og Saga.
