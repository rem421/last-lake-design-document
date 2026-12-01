---
typ: kompas
status: zywy-dokument
aktualizacja: 2026-12-01
tags:
  - gdd
  - wizja
---

# Last Lake — Kompas Gry

> Krótki dokument (1–2 strony), który trzyma całą ekipę w jednej wizji.

## Elevator Pitch

**Last Lake** to kooperacyjny *friend slop* (multiplayer) łączący slapstickową logistykę, automatyzację, obronę przed mutującą przyrodą i tajemnicę w stylu „znajdź igłę w stogu siana”.

Ekipa trafia nad nienaturalnie głębokie, pradawne jezioro obok opuszczonego **Ancient Data Centre**. Zaczynacie od absurdalnego noszenia wody **rękami, wiaderkami i łopatami na pakę ciężarówki**, żeby zasilić/schłodzić serwerownię i sprzedawać jej moc obliczeniową wielkiemu providerowi. Za zarobioną kasę kupujecie coraz lepszy sprzęt i maszyny automatyzujące drenaż — ale im więcej wody wypompujecie, tym bardziej Data Centre mutuje lokalną faunę i florę (która zaczyna was atakować) oraz tym głębsze, niepokojące tajemnice odsłania dno zbiornika, układając się w jedną całość na końcu.

## Rdzeń rozgrywki (Core Loop)

```
Pobieranie wody z jeziora (ręcznie -> maszyny)
        ↓
Transport i dostarczenie do Ancient Data Centre
        ↓
Sprzedaż mocy obliczeniowej dużemu providerowi -> Kasa ($)
        ↓
Zakup ulepszeń, maszyn i obrony
        ↓
Poziom wody spada ->
  1. Odsłania głębsze warstwy jeziora i fragmenty tajemnicy („igła w stogu siana”)
  2. Data Centre mocniej mutuje lokalną faunę i florę -> coraz groźniejsze ataki
```

## Filary gry (Design Pillars)

1. **Friend-Slop Co-op & Fizyczny Chaos:** Ręczne przerzucanie wody łopatą na pakę ciężarówki, rozlewanie po drodze, krzyki podczas ataku zmutowanych stworów i dzielenie się robotą ze znajomymi.
2. **Od absurdu do automatyzacji:** Satysfakcjonująca krzywa progresu — zaczynasz jak nieporadny robol z wiaderkiem, kończysz z pompami, rurociągami i samoczynną infrastrukturą.
3. **Jeden wspólny zegar (Poziom wody):** Ubytek wody w jeziorze napędza jednocześnie **eksplorację**, **fabułę** i **poziom zagrożenia (mutacje)**.
4. **Znajdź igłę w stogu siana:** Im niżej schodzicie na odsłonięte dno, tym bardziej niepokojące, ukryte poszlaki znajdujecie — pozornie losowe elementy na końcu składają się w jeden spójny obraz.

## Czym ta gra NIE jest (Anti-goals)

- Nie robimy realistycznego symulatora hydrauliki z doktoratem z fizyki płynów (woda ma być zabawna, czytelna i dawać komediowy/co-opowy feedback).
- Nie robimy ogromnego otwartego świata — cała akcja kręci się wokół **jednego głębokiego jeziora**, **Ancient Data Centre** i otaczającej strefy.
- Nie robimy ciężkiej, przegadanej fabuły w cutscenkach — historia wynika ze środowiska, znalezisk na dnie i komunikatów providera/serwerowni.

## Klimat i kontrast

- **Początek:** lekki, głupkowaty co-op (wiaderka, paka ciężarówki, „robimy biznes na opuszczonej serwerowni”).
- **Środek:** przemysłowa satysfakcja + narastający niepokój (pierwsze dziwne znaleziska na dnie, coraz bardziej agresywne mutacje roślin i zwierząt).
- **Finał:** pełny *eldritch / sci-fi* twist na samym dnie zbiornika i obrona przed skrajnie zmutowaną naturą.

## Powiązane dokumenty

- [Indeks funkcjonalności](01_Funkcjonalnosci/_Indeks-Funkcjonalnosci.md)
- [Dziennik decyzji](02_Decyzje/000-Dziennik-Decyzji.md)
- [Świat i fabuła](03_Swiat-i-Fabula/_Indeks-Swiata.md)
- [Art i Audio](04_Art-i-Audio/_Indeks-Art-Audio.md)

## Zakres pierwszej grywalnej wersji (MVP / Vertical Slice)

- [ ] Multiplayer co-op (min. 2–4 graczy na jednej mapie)
- [ ] Głębokie jezioro z działającym mechanizmem obniżania poziomu wody (np. pierwsze 2–3 progi głębokości)
- [ ] Ręczny transport wody (ręce / wiaderko / łopata) + paka ciężarówki + zrzut do Data Centre
- [ ] Podstawowa pętla kasy: woda → moc → sprzedaż providerowi → sklep z pierwszym ulepszeniem i pierwszą prostą maszyną
- [ ] 1–2 typy zmutowanych przeciwników reagujących na spadek poziomu wody
- [ ] Pierwsze ukryte znaleziska („igły w stogu siana”) pojawiające się po odsłonięciu pierwszej warstwy dna
