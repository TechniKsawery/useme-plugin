# useme - a Claude Code plugin for freelancers

🇬🇧 English · 🇵🇱 [Polska wersja](README.pl.md)

A [Claude Code](https://code.claude.com) plugin that helps you find gigs on [Useme](https://useme.com), price them, choose copyright terms and delivery time, draft offers and fill in the form. **It sends nothing without your approval.**

> Unofficial project, not affiliated with Useme. Status: **early, experimental**. Tested on browsing listings, pricing and offer drafts; submitting through the form always goes through your confirmation.

## What it does

- **Criteria changed by chatting.** You say "only Python gigs above 800 PLN" and Claude saves it to `~/.claude/useme/criteria.json`.
- **Onboarding from your CV and GitHub.** It builds a catalog of your projects (facts only, each marked with a confidence level) and shows it to you for approval.
- **Pricing per whole job**, because that is how Useme works: complexity assessment, market range, price, optional discount within a sensible norm.
- **Copyright terms and delivery days** chosen from your preferences and the job description.
- **Offers that sound human**: short, starting from the client's problem, with one relevant example and one question at the end.
- **Cheap browsing**: WebFetch/curl first, the browser only for the form, login, or when the site blocks lightweight requests (or when you ask for it).
- **Profile updates** from a new GitHub state or CV (`/useme:useme-profil`) with a before/after table for your approval.
- **Asks when unsure** and never guesses rates, deadlines or your experience.

## Installation

```bash
git clone https://github.com/TechniKsawery/useme-plugin ~/useme-plugin
claude --plugin-dir ~/useme-plugin
```

Permanently, through a marketplace:

```bash
claude plugin marketplace add TechniKsawery/useme-plugin
claude plugin install useme@moje-pluginy
```

After editing files, run `/reload-plugins` in the session.

## Usage

| Command | What it does |
|---|---|
| `/useme:useme-kryteria` | shows and changes criteria |
| `/useme:useme-szukaj` | searches gigs, prices them, drafts offers |
| `/useme:useme-profil` | updates the profile and project catalog from GitHub/CV |

The skill also starts on its own when you write something like "find me gigs on Useme".

Example:

```text
Use the useme skill. Find 2-3 open IT gigs, assess their complexity, price each as a whole and draft offers. Don't send anything.
```

The skill's instructions are written in Polish, so it works best with Polish-language gigs and conversation.

## Safety and rules

- **`auto_send: false` by default**: before "Send" you get a summary (price, days, rights, text) and must approve it.
- The price, deadline and discount in an offer must come from you, from the saved criteria, or be a clearly marked estimate awaiting your confirmation.
- The skill does not invent projects or skills. Offer details come only from the approved catalog.
- If a listing forbids AI-written offers, the skill does not fill the form with a ready text; it gives you talking points for your own offer.
- It never types passwords; you log in yourself.
- **Compliance with Useme's terms is your responsibility.** Do not use the plugin to mass-spam offers.

## Privacy

Your criteria, CV data and project catalog live in `~/.claude/useme/criteria.json`, outside the repository. Do not commit that file.

## Limitations

- Useme blocks some lightweight requests; the skill then switches to the browser (needs the Claude browser extension and a logged-in session).
- Useme's form layout changes, so the skill reads the page live instead of relying on selectors.
- Without access to your home directory (e.g. a cloud session) the criteria will not persist between sessions.
- Prices are model estimates, not an oracle. Check them.

## Structure

```text
.claude-plugin/   plugin.json, marketplace.json
commands/         useme-kryteria, useme-szukaj, useme-profil
skills/useme/     SKILL.md, criteria.template.json
```

## License

MIT, see [LICENSE](LICENSE).
