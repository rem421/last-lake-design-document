---
typ: funkcjonalnosc
status: zatwierdzone
priorytet: krytyczny
obszar: gameplay
autor: ""
utworzono: 2026-12-01
tags:
  - feature
  - logistyka
  - automatyzacja
---

# Transport Wody i Automatyzacja

## Po co to jest?

To główne źródło komedii na początku gry (noszenie wody rękami i łopatą na pakę ciężarówki) oraz satysfakcji w mid/late game, kiedy budujecie infrastrukturę wykonującą tę robotę za was.

## Progresja (Tiery sprzętu)

### Tier 0 — Absurd i slapstick (Start)
- **Gołe ręce:** nabierasz minimalną ilość wody i biegniesz zanim przecieknie przez palce.
- **Łopata:** komediowo nieefektywne nabieranie wody i rzucanie jej na pakę ciężarówki.
- **Wiaderko:** pierwszy „sensowny” sprzęt — można się potknąć, wylać wodę na kolegę albo na pakę.
- **Paka ciężarówki (stary pickup / gruz):** woda wlewana bezpośrednio na otwartą pakę; przy ostrych zakrętach i wybojach część wody chlupie i się wylewa (wspólny chaos w [Co-op-i-Friend-Slop.md](Co-op-i-Friend-Slop.md)).

### Tier 1 — Lepsze narzędzia ręczne i transport
- Większe pojemniki / beczki / kanistry (np. ciężkie — lepiej nieść we dwóch).
- Ulepszenia paki ciężarówki (szczelniejsze burty, zbiornik / cysterna na pace, lepsze zawieszenie).
- Wąż / ręczna pompka do szybszego napełniania ciężarówki z brzegu.

### Tier 2 — Pół-automatyzacja
- Przenośne pompy spalinowe / elektryczne (wymagają paliwa, konserwacji lub przesuwania w dół, gdy poziom wody spada!).
- Stacja przeładunkowa / zbiornik buforowy nad brzegiem.

### Tier 3 — Pełna automatyzacja
- Rurociągi i stacje pompujące łączące jezioro bezpośrednio z Ancient Data Centre.
- Maszyny pracują same, uwalniając graczy do **eksploracji głębszego dna** i **obrony infrastruktury** przed zmutowaną fauną i florą (mutanty mogą uszkadzać pompy i rury!).

## Czego NIE robimy w MVP

- Pełnej symulacji cieczy (CFD / cząsteczki) — zamiast tego stylizowana objętość / poziom cieczy na pace + efekty chlapania i ubytek % przy wstrząsach.
- Skomplikowanej logiki elektrycznej z napięciem i fazami jak w Factorio — automatyzacja ma być prosta, fizyczna i namacalna.

## Przypadki brzegowe

- Poziom wody spada → pompy ustawione na górnym brzegu tracą zasięg i trzeba je przesuwać / przedłużać rury głębiej w dół niecki jeziora! (Świetny powód, żeby ciągle schodzić niżej).
- Ciężarówka wpada do jeziora lub przewraca się do góry kołami — potrzebny prosty mechanizm wyciągania / resetu.

## Otwarte pytania

- [ ] Jak dokładnie reprezentujemy „wodę na pace” w silniku (mesh powierzchni wody z pochyleniem + licznik litrów)?
- [ ] Czy zmutowane stwory potrafią niszczyć rurociągi/pompy, wymuszając naprawy w terenie?
- [ ] Czy gracze mogą niechcący wylać wodę na siebie nawzajem (np. żeby ugasić/spłukać coś z mutacji albo po prostu dla beki)?

## Powiązane dokumenty

- [Core-Loop-i-Ekonomia.md](Core-Loop-i-Ekonomia.md)
- [Poziom-Wody-i-Eksploracja-Jeziora.md](Poziom-Wody-i-Eksploracja-Jeziora.md)
- [Co-op-i-Friend-Slop.md](Co-op-i-Friend-Slop.md)
