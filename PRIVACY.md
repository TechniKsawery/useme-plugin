# Privacy policy / Polityka prywatności

🇬🇧 English · 🇵🇱 [Polski](#polski)

## English

**Plugin:** useme (unofficial helper for freelancers using Useme). Maintainer: Ksawery Bloch. Contact: open an issue at https://github.com/TechniKsawery/useme-plugin/issues

### What the plugin handles
- **Your criteria and profile** (keywords, price rules, copyright preferences, your name/signature, skills, experience, project catalog built from your CV and GitHub). Stored **locally** in `~/.claude/useme/criteria.json` on your computer. The plugin author never receives it.
- **Public pages it reads**: job listings on useme.com and your public GitHub profile/repositories, plus any CV text or file you give it.
- **Offers you approve**: the offer text, price, days and copyright option are submitted to **useme.com** through your own logged-in browser session, **only after you confirm** each offer (unless you explicitly enable `auto_send`).

### What the plugin does NOT do
- It has no server, no analytics, no telemetry and no accounts. The plugin author does not collect, receive or retain any of your data.
- It does not read, request or store your passwords or payment details; you log in to Useme yourself.
- It sends data to no service other than **useme.com** (job pages, offers you approve) and **github.com** (reading your public profile).

### Retention
Data stays on your machine in `criteria.json` until you delete or edit it. Deleting `~/.claude/useme/` removes it.

### Other parties
Conversation content is processed by Claude / Anthropic under Anthropic's own terms and privacy policy. Useme and GitHub handle data under their own policies.

### Changes
Changes to this policy are published in this repository.

## Polski

**Wtyczka:** useme (nieoficjalny pomocnik dla freelancerów korzystających z Useme). Autor: Ksawery Bloch. Kontakt: zgłoszenie w https://github.com/TechniKsawery/useme-plugin/issues

### Jakie dane obsługuje wtyczka
- **Twoje kryteria i profil** (słowa kluczowe, zasady cen, preferencje praw autorskich, imię/podpis, umiejętności, doświadczenie, katalog projektów z CV i GitHuba). Zapisane **lokalnie** w `~/.claude/useme/criteria.json` na Twoim komputerze. Autor wtyczki ich nie otrzymuje.
- **Publiczne strony, które czyta**: ogłoszenia na useme.com oraz Twój publiczny profil/repozytoria GitHub, a także tekst lub plik CV, który jej podasz.
- **Oferty, które zatwierdzisz**: treść, cena, liczba dni i opcja praw autorskich są wysyłane do **useme.com** przez Twoją zalogowaną sesję przeglądarki, **dopiero po Twoim potwierdzeniu** każdej oferty (chyba że sam włączysz `auto_send`).

### Czego wtyczka NIE robi
- Nie ma serwera, analityki, telemetrii ani kont. Autor wtyczki nie zbiera, nie odbiera i nie przechowuje Twoich danych.
- Nie czyta, nie żąda i nie zapisuje haseł ani danych płatniczych; logujesz się do Useme sam.
- Nie wysyła danych do żadnych usług poza **useme.com** (strony zleceń, zatwierdzone oferty) i **github.com** (odczyt publicznego profilu).

### Przechowywanie
Dane zostają na Twoim komputerze w `criteria.json`, dopóki ich nie usuniesz lub nie zmienisz. Usunięcie `~/.claude/useme/` kasuje je.

### Inne podmioty
Treść rozmowy przetwarza Claude / Anthropic na zasadach Anthropic. Useme i GitHub przetwarzają dane według własnych polityk.

### Zmiany
Zmiany tej polityki są publikowane w tym repozytorium.
