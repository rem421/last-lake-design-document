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
2. **Warstwowa budowa jeziora:** Zbiornik jest bardzo głęboki i odsłania kolejne poziomy — opis warstw w [Zbiornik-i-Tajemnica-Dna.md](../03_Swiat-i-Fabula/Zbiornik-i-Tajemnica-Dna.md).
3. **Mechanika „znajdź igłę w stogu siana”:**
   - Na odsłoniętym dnie ukryte są konkretne obiekty/tajemnice („igły”), które gracze muszą odnaleźć w terenie.
   - Im głębiej schodzi poziom wody, tym głębsze tajemnice się pojawiają — na końcu układają się w jedną całość.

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
