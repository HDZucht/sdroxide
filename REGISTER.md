# Gehört-Register — run your own / ein eigenes führen

A register of listening reports for broadcast stations, kept as GitHub issues:
one issue per station and frequency (its *station page*), one comment per
report. SDR Oxide (SPOTS → listening report) writes the reports; nothing in
the files below names this repository, so any repository can run a register.

Ein Register von Hörberichten für Rundfunksender auf GitHub-Issues: ein Issue
je Sender und Frequenz, ein Kommentar je Bericht. Die Dateien nennen kein
bestimmtes Repository; jedes Repository kann ein Register führen.

## Set up / Einrichten

1. New repository, public, Issues on. / Neues öffentliches Repository, Issues an.
2. Copy `.github/` from here into its default branch: the form
   (`ISSUE_TEMPLATE/sender.yml`, `config.yml`) and three workflows. /
   `.github/` von hier in den Standardzweig kopieren.
3. Actions → **Register setup** → *Run workflow*: makes the labels `sender`,
   `duplikat`, `prüfen`. / Legt die drei Labels an.
4. Settings → Actions → General → *Workflow permissions*: **Read and write**
   (the files are written to the branch `heard-data`). / Lese- und
   Schreibrechte, für den Zweig `heard-data`.
5. In SDR Oxide: Settings → Gehört-Register → on, repository `owner/name`. /
   In SDR Oxide einschalten und `owner/name` eintragen.

## What runs / Was läuft

| Workflow | Does |
|---|---|
| `register-guard.yml` | titles a new page from station and frequency, closes a second page for the same as a duplicate, puts back edits to station/frequency by anyone without write access, marks a comment without a report line 😕 (never deletes) |
| `heard-csv.yml` | rebuilds `pages.csv` and `heard.csv` on branch `heard-data` on every change; Mondays tags the week before `heard-YYYY-WW` |
| `register-setup.yml` | the labels, once |

## A report / Ein Bericht

One line, then the comment / Eine Zeile, darunter der Kommentar:

    `heard 2026-12-02T11:44Z JO31ng O4 S/N 32 sdroxide/1.8.0`
    leichtes Fading

Time UTC · pseudo-locator (~50 km, no callsign) · O = overall merit 1–5
(SINPO's O: 1 barely audible … 5 like a local station) · S/N in dB as measured.

## Read / Lesen

    https://raw.githubusercontent.com/<owner>/<repo>/heard-data/pages.csv
    https://raw.githubusercontent.com/<owner>/<repo>/heard-data/heard.csv
