---
typ: decyzja
data: 2026-12-01
status: zaakceptowana
obszar: organizacja
uczestnicy:
  - ekipa
tags:
  - decyzja
  - proces
---

# 001 — Dokumentacja projektu w Obsidianie i Gicie

## Kontekst

Potrzebujemy prostego miejsca na notatki o funkcjonalnościach i decyzjach przy tworzeniu **Last Lake**, żeby ustalenia nie ginęły na Discordzie.

## Decyzja

Trzymamy dokumentację jako pliki Markdown w repozytorium `last-lake-design-document` skonfigurowanym jako Obsidian Vault, z linkami w standardowym formacie Markdown.

## Dlaczego

- Niski próg wejścia (szybkie notatki z szablonów).
- Pełna historia zmian w Gicie — widać kto i kiedy coś zmienił.
- Linki działają jednocześnie w Obsidianie (Graph View, backlinki) i w przeglądarce na GitHubie.

## Odrzucone alternatywy

- **Jeden długi dokument GDD w Wordzie / Google Docs:** szybko staje się nieaktualny i źle się po nim nawiguje.
- **Trzymanie ustaleń tylko na Discordzie:** niemożliwe do ogarnięcia po kilku tygodniach.

## Konsekwencje

- Każdy w ekipie musi robić `git pull` przed pracą i `git push` po zmianach (albo używać wtyczki `obsidian-git`).
- Ignorujemy w `.gitignore` lokalne pliki stanu Obsidiana (np. `workspace.json`), żeby uniknąć konfliktów merge.
