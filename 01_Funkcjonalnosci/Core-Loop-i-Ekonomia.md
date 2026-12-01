---
typ: funkcjonalnosc
status: zatwierdzone
priorytet: krytyczny
obszar: ekonomia
autor: ""
utworzono: 2026-12-01
tags:
  - feature
  - core-loop
  - ekonomia
---

# Core Loop i Ekonomia (Sprzedaż Mocy)

## Po co to jest?

Nadaje sens przenoszeniu wody i napędza całą progresję — od absurdalnego biegania z wiaderkiem po budowę maszyn i odsłanianie kolejnych warstw jeziora.

## Jak działa (konkrety)

1. **Pobór wody:** Gracze zabierają wodę z [Jeziora](../03_Swiat-i-Fabula/Zbiornik-i-Tajemnica-Dna.md).
2. **Zasilenie / chłodzenie Data Centre:** Woda trafia do zbiornika wlotowego [Ancient Data Centre](../03_Swiat-i-Fabula/Ancient-Data-Centre.md), co pozwala serwerowni pracować na wyższej mocy.
3. **Sprzedaż mocy providerowi:** Moc obliczeniowa wyprodukowana przez serwerownię jest automatycznie (lub na żądanie w terminalu) sprzedawana zewnętrznemu, wielkiemu providerowi za kasę.
4. **Inwestycja kasy:** W terminalu / sklepie gracze kupują:
   - lepsze narzędzia do przenoszenia wody i ulepszenia ciężarówki,
   - maszyny do automatyzacji ([Transport-Wody-i-Automatyzacja.md](Transport-Wody-i-Automatyzacja.md)),
   - sprzęt do eksploracji głębszych warstw dna i szukania poszlak,
   - broń / obronę przed [Mutacjami](Mutacje-Fauny-i-Flory.md).

## Czego NIE robimy w MVP

- Skomplikowanej giełdy z wykresami cen i losowymi krachami — wystarczy prosta stawka za dostarczoną wodę / wygenerowane jednostki mocy (ew. kontrakty/progi jako cel).
- Osobnych walut premium / skomplikowanego drzewka technologii z 50 węzłami.

## Przypadki brzegowe

- Co się dzieje, gdy gracze wydadzą całą kasę i stracą narzędzia / ciężarówkę? (Powinno być zawsze możliwe nabranie wody rękami albo darmowy respawn podstawowego wiaderka i ciężarówki).
- Czy woda ze strefy głębszej daje więcej mocy/kasy, czy liczy się tylko objętość?

## Otwarte pytania

- [ ] Czy kasa jest wspólna dla całej drużyny, czy każdy ma własny portfel (w *friend slopie* wspólny budżet lub podział kasy daje fajne kłótnie)?
- [ ] Czy duży provider wysyła komunikaty / maile / kontrakty z korporacyjnym humorem, ignorując to, że okolica mutuje?
- [ ] Czy Data Centre potrzebuje stałego dopływu wody (inaczej moc spada), czy po prostu każda dostarczona porcja daje konkretny zastrzyk kasy i obniża jezioro?

## Powiązane dokumenty

- [00_Kompas-Gry.md](../00_Kompas-Gry.md)
- [Transport-Wody-i-Automatyzacja.md](Transport-Wody-i-Automatyzacja.md)
- [Ancient-Data-Centre.md](../03_Swiat-i-Fabula/Ancient-Data-Centre.md)
