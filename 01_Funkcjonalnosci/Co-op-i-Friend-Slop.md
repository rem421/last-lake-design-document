---
typ: funkcjonalnosc
status: zatwierdzone
priorytet: krytyczny
obszar: multiplayer
autor: ""
utworzono: 2026-12-01
tags:
  - feature
  - multiplayer
  - coop
---

# Co-op i „Friend Slop”

## Po co to jest?

To najważniejszy składnik frajdy w **Last Lake**. Gra jest projektowana przede wszystkim pod wspólną zabawę ze znajomymi — fizyczny chaos, niezdarną współpracę, podział ról i wspólne reagowanie na coraz dziwniejsze rzeczy dziejące się wokół jeziora.

## Jak działa (konkrety)

- **Naturalny podział ról (bez sztywnych klas):**
  - Jeden gracz kieruje ciężarówką, inni stoją na pace / ładują wodę łopatami i wiaderkami.
  - W mid-game: jedna osoba pilnuje pomp i broni sprzętu przed mutantami, podczas gdy reszta schodzi na odsłonięte dno szukać „igieł w stogu siana”.
- **Fizyczne interakcje i slapstick:**
  - Ciężkie przedmioty/pojemniki można przenosić szybciej we dwóch.
  - Ostre hamowanie ciężarówki rzuca graczami na pace i wylewa wodę.
  - Przekazywanie wiader w łańcuszku (bucket brigade!) jako zabawna i skuteczna taktyka na start.
- **Komunikacja:** Proximity voice chat (głos zanikający z odległością + echo w głębi jeziora / w Data Centre) ogromnie wzmacnia zarówno komedię, jak i klimat tajemnicy.

## Czego NIE robimy w MVP

- Publicznego matchmakingu z rankingami i systemem kont — na start wystarczy proste lobby ze znajomymi (np. Steam P2P / kod pokoju / LAN).
- Balansu pod 16 graczy — optymalizujemy doświadczenie pod paczkę **2–4 osób** (opcjonalnie możliwość gry solo jako tryb dodatkowy).

## Przypadki brzegowe

- Rozłączenie jednego gracza (host migration albo prosty rejoin w trakcie sesji + zapis postępu sesji po stronie hosta).
- Desynchronizacja fizyki ciężarówki i niesionych obiektów w sieci (warto wcześnie ustalić architekturę sieciową w [Dzienniku Decyzji](../02_Decyzje/000-Dziennik-Decyzji.md)).

## Otwarte pytania

- [ ] W jakim silniku robimy grę (Godot / Unity / Unreal) i jakiego rozwiązania sieciowego użyjemy?
- [ ] Jaki docelowy rozmiar drużyny (np. 1–4 czy 2–6 graczy)?
- [ ] Czy sesja ma być jedną dłuższą kampanią z zapisem stanu jeziora, czy krótszym runem na 1–2 wieczory ze znajomymi?

## Powiązane dokumenty

- [00_Kompas-Gry.md](../00_Kompas-Gry.md)
- [Transport-Wody-i-Automatyzacja.md](Transport-Wody-i-Automatyzacja.md)
- [Mutacje-Fauny-i-Flory.md](Mutacje-Fauny-i-Flory.md)
