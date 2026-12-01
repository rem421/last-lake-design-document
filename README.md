# Last Lake — Design Document

Centralna baza wiedzy, funkcjonalności i decyzji projektowych dla gry **Last Lake**.  
Repozytorium jest skonfigurowane jako **Obsidian Vault**, ale wszystkie linki działają też bezpośrednio na GitHubie.

## Szybki dostęp

- [00_Kompas-Gry.md](00_Kompas-Gry.md) — wizja, filary gry, anti-goals i zakres MVP
- [01_Funkcjonalnosci/_Indeks-Funkcjonalnosci.md](01_Funkcjonalnosci/_Indeks-Funkcjonalnosci.md) — lista mechanik i ich statusy
- [02_Decyzje/000-Dziennik-Decyzji.md](02_Decyzje/000-Dziennik-Decyzji.md) — rejestr podjętych decyzji (*dlaczego tak robimy*)
- [03_Swiat-i-Fabula/_Indeks-Swiata.md](03_Swiat-i-Fabula/_Indeks-Swiata.md) — lore, lokacje, postacie
- [04_Art-i-Audio/_Indeks-Art-Audio.md](04_Art-i-Audio/_Indeks-Art-Audio.md) — styl wizualny, referencje, dźwięk
- [05_Spotkania/_Indeks-Spotkan.md](05_Spotkania/_Indeks-Spotkan.md) — krótkie podsumowania calli
- [06_Pomysly-i-Parking/Parking-Pomyslow.md](06_Pomysly-i-Parking/Parking-Pomyslow.md) — luźne pomysły na później

## Jak z tego korzystać w Obsidianie

1. Sklonuj repozytorium na dysk.
2. W Obsidianie wybierz **Open folder as vault** i wskaż folder `last-lake-design-document`.
3. Szablony są już podpięte (`90_Szablony/`): w nowej notatce naciśnij `Ctrl+P` → **Templates: Insert template**.
4. Wklejane obrazki i zrzuty ekranu automatycznie trafiają do `99_Assets/`.

### Wskazówka dla ekipy (synchronizacja z Gitem)
- Przed pisaniem zrób `git pull`, a po skończeniu `git add . && git commit -m "..." && git push`.
- Jeśli ktoś nie chce używać terminala, może zainstalować w Obsidianie wtyczkę społecznościową **Git** (`obsidian-git`) do automatycznego pull/push jednym kliknięciem.

## 3 zasady naszego zespołu

1. **Discord to poczekalnia, nie archiwum** — jeśli coś nie zostało wpisane tutaj, to nie jest jeszcze ustalone.
2. **Zapisujemy „dlaczego”, nie tylko „co”** — każda ważniejsza zmiana kierunku trafia do [Dziennika Decyzji](02_Decyzje/000-Dziennik-Decyzji.md).
3. **Nie kasujemy wyciętych pomysłów** — zmieniamy ich status na `wyciete` i dopisujemy 1 zdanie czemu odpadły.
