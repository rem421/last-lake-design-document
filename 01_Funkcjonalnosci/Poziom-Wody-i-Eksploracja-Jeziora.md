---
typ: funkcjonalnosc
status: zatwierdzone
priorytet: krytyczny
obszar: eksploracja
autor: ""
utworzono: 2026-12-01
tags:
  - feature
  - eksploracja
  - tajemnica
---

# Poziom Wody i Eksploracja Jeziora („Igła w stogu siana”)

## Po co to jest?

To główna nagroda za wypompowywanie wody i serce tajemnicy gry. Zamiast otwierać sztuczne „drzwi za level”, obniżacie fizycznie poziom wody w niezwykle głębokim jeziorze i odkrywacie to, co kryło się pod spodem.

## Jak działa (konkrety)

1. **Dynamiczny poziom lustra wody:** Każda dostarczona porcja wody do Data Centre obniża poziom zbiornika (płynnie albo z wyraźnymi progami odsłaniającymi kolejne półki/warstwy dna).
2. **Warstwowa budowa jeziora:** Zbiornik ma nietypową, bardzo głęboką strukturę (skarpy, zatopione półki, jaskinie, sztuczne struktury na dnie) — opis szczegółowy w [Zbiornik-i-Tajemnica-Dna.md](../03_Swiat-i-Fabula/Zbiornik-i-Tajemnica-Dna.md).
3. **Mechanika „znajdź igłę w stogu siana”:**
   - Na odsłoniętym, pełnym mułu, śmieci, wraków i dziwnych formacji dnie ukryte są konkretne obiekty/poszlaki („igły”).
   - Nie są oznaczone wielkim neonowym znacznikiem z HUD-a — gracze muszą przeszukiwać teren, obserwować anomalie, ewentualnie używać prostych narzędzi (latarka, wykrywacz, łopata do odkopania).
   - Znaleziska zabiera się z powrotem (np. na pakę ciężarówki albo do tablicy/terminala w Data Centre), gdzie powoli układają się w jedną spójną historię finałową.

## Czego NIE robimy w MVP

- Pełnego nurkowania z rozbudowanym systemem tlenu i walką pod wodą — główna eksploracja dzieje się na **już odsłoniętym** dnie po wypompowaniu wody (ew. brodzenie w płytkiej wodzie przy brzegu).
- Losowej generacji całego terenu jeziora — ręcznie zaprojektowana, zapadająca w pamięć niecka jeziora znacznie lepiej buduje tajemnicę i „igły w stogu siana”.

## Przypadki brzegowe

- Jak gracze schodzą i wjeżdżają ciężarówką coraz głębiej, gdy brzegi są strome? (Potrzebna spiralna droga / naturalne półki / budowalne rampy lub wyciągarki).
- Co jeśli gracz przegapi poszlakę na wyższej warstwie? (Możliwość powrotu na wyższe półki w dowolnym momencie + ewentualny radar/wskazówka w Data Centre, ile tajemnic zostało na danej głębokości).

## Otwarte pytania

- [ ] Ile jest głównych warstw głębokości (np. 4–5 wyraźnych stref aż do samego dna)?
- [ ] Czy „igły w stogu siana” mają stałe miejsca na mapie, czy losują się spośród kilku wariantów per run (dla regrywalności)?
- [ ] Jak dokładnie gracz składa odkryte poszlaki w „jedną całość na końcu” (tablica śledcza w Data Centre, terminal odkodowujący logi, fizyczne artefakty wkładane w mechanizm)?

## Powiązane dokumenty

- [Zbiornik-i-Tajemnica-Dna.md](../03_Swiat-i-Fabula/Zbiornik-i-Tajemnica-Dna.md)
- [Mutacje-Fauny-i-Flory.md](Mutacje-Fauny-i-Flory.md)
- [Transport-Wody-i-Automatyzacja.md](Transport-Wody-i-Automatyzacja.md)
