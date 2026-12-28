# useme - wtyczka do Claude Code dla freelancerów

🇬🇧 [English](README.md) · 🇵🇱 Polski · 🇩🇪 [Deutsch](README.de.md)

Wtyczka do [Claude Code](https://code.claude.com), która pomaga szukać zleceń na [Useme](https://useme.com), wycenia je, dobiera prawa autorskie i termin, pisze oferty i wypełnia formularz. **Nic nie wysyła bez Twojej zgody.**

> Projekt nieoficjalny, niezwiązany z Useme. Status: **wczesny, eksperymentalny**. Przetestowany na przeglądaniu zleceń, wycenie i szkicach ofert; wysyłka przez formularz zawsze przechodzi przez Twoje potwierdzenie.

## Co potrafi

- **Kryteria zmieniane rozmową.** Mówisz "szukaj tylko zleceń Python powyżej 800 zł", a Claude zapisuje to w `~/.claude/useme/criteria.json`.
- **Onboarding z CV i GitHuba.** Buduje katalog Twoich projektów (tylko fakty, z oznaczeniem pewności) i pokazuje go do akceptacji.
- **Wycena za całe zlecenie**, bo tak działa Useme: ocena złożoności, widełki rynkowe, cena, opcjonalna obniżka w granicach normy.
- **Prawa autorskie i liczba dni** dobierane według Twoich preferencji i treści zlecenia.
- **Oferty, które brzmią jak człowiek**: krótko, od problemu klienta, z jednym trafnym przykładem i jednym pytaniem na końcu.
- **Tanie przeglądanie**: najpierw zwykłe pobieranie stron, przeglądarka tylko do formularza, logowania lub gdy strona jest zablokowana (albo gdy tego chcesz).
- **Aktualizacja profilu** z nowego GitHuba i CV (`/useme:useme-profil`) z tabelą zmian do akceptacji.
- **Pyta, gdy nie jest pewien** i nigdy nie zgaduje stawek, terminów ani Twojego doświadczenia.

## Instalacja

Dodaj to repozytorium jako wtyczkę w Claude Code według oficjalnej instrukcji: https://code.claude.com/docs/en/plugins. Identyfikator wtyczki to `useme`, repozytorium to `TechniKsawery/useme-plugin`. Po edycji plików wtyczki przeładuj ją w sesji komendą `/reload-plugins`.

## Użycie

| Komenda | Co robi |
|---|---|
| `/useme:useme-kryteria` | pokazuje i zmienia kryteria |
| `/useme:useme-szukaj` | szuka zleceń, wycenia, pisze szkice ofert |
| `/useme:useme-profil` | aktualizuje profil i katalog projektów z GitHuba/CV |

Skill uruchamia się też sam, gdy napiszesz np. "znajdź mi zlecenia na Useme".

Przykład:

```text
Użyj skilla useme. Znajdź 2-3 otwarte zlecenia IT, oceń złożoność, wyceń za całość i przygotuj szkice ofert. Niczego nie wysyłaj.
```

## Bezpieczeństwo i zasady

- **Domyślnie `auto_send: false`**: przed "Wyślij" dostajesz podsumowanie (cena, dni, prawa, treść) i musisz je zatwierdzić.
- Cena, termin i obniżka w ofercie muszą pochodzić od Ciebie, z kryteriów albo być jawnie oznaczonym szacunkiem do potwierdzenia.
- Skill nie wymyśla projektów ani umiejętności. Dane do ofert bierze tylko z zaakceptowanego katalogu.
- Gdy ogłoszenie zabrania ofert generowanych przez AI, skill nie wypełnia formularza gotowym tekstem, tylko podaje punkty do własnej oferty.
- Nie wpisuje haseł; musisz być zalogowany sam.
- **Odpowiedzialność za zgodność z regulaminem Useme jest po Twojej stronie.** Nie używaj wtyczki do masowego spamowania ofertami.

## Dane i prywatność

- Twoje kryteria, dane z CV i katalog projektów są **lokalnie** w `~/.claude/useme/criteria.json`, poza repozytorium. Nie commituj tego pliku. Wtyczka nie ma serwera ani telemetrii, a autor nie otrzymuje żadnych Twoich danych.
- **Zewnętrzne usługi, z którymi wtyczka rozmawia:** `useme.com` (czytanie ogłoszeń; wysyłanie ofert *wyłącznie po Twoim zatwierdzeniu*, przez Twoją zalogowaną przeglądarkę) i `github.com` (odczyt Twojego publicznego profilu i repozytoriów). Nic więcej.
- Hasła i dane płatnicze nie są nigdy wymagane ani zapisywane; logujesz się sam.
- Szczegóły: [PRIVACY.md](PRIVACY.md) · Warunki użytkowania: [TERMS.md](TERMS.md)

## Ograniczenia

- Useme blokuje część lekkich zapytań; wtedy skill przechodzi do przeglądarki (wymaga rozszerzenia przeglądarkowego Claude i zalogowania).
- Układ formularza Useme się zmienia, więc skill czyta stronę na żywo, zamiast polegać na selektorach.
- Bez dostępu do Twojego katalogu domowego (np. sesja w chmurze) kryteria nie zapiszą się między sesjami.
- Wyceny to szacunki modelu, nie wyrocznia. Sprawdzaj je.

## Struktura

```text
.claude-plugin/   plugin.json, marketplace.json
commands/         useme-kryteria, useme-szukaj, useme-profil
skills/useme/     SKILL.md, criteria.template.json
```

## Licencja

MIT, patrz [LICENSE](LICENSE). Prywatność: [PRIVACY.md](PRIVACY.md). Warunki: [TERMS.md](TERMS.md).
