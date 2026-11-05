# CLAUDE.md

Repo: nlfr-if-zoek

## Wat dit is

AI-zoekassistent voor Nederlanders.fr en Infofrankrijk.com. Bronnen komen uit Serper (Google SERP API) en uit de forumzoek van Nederlanders.fr (NING), de samenvatting komt van de Anthropic API (Claude Haiku 4.5). Bron: README.md en `api/search.js`.

## Live adres

https://nlfr-if-zoek.vercel.app/ (README.md en `wp-snippets/nlfr-if-zoek.php`). De iframe-zoekbalk staat op https://nlfr-if-zoek.vercel.app/zoekbalk.html.

## Opbouw

- `src/` : Vite plus React frontend (`App.jsx`, `main.jsx`, `styles.css`), `index.html`, `vite.config.js`
- `public/zoekbalk.html` : zoekbalk voor in een iframe op Nederlanders.fr
- `api/search.js` : hoofd-endpoint (Serper, NING-bronnen, Anthropic, rate limiting, cache, SSO-controle)
- `api/rubrieken.js` : lijst met rubrieken
- `api/_ning-zoek.js`, `api/_ning-tiers.js`, `api/_ning-agent.js` : NING-forumzoek, tier-weging (goudlijst en promoted) en TLS-agent met aangevulde CA-keten
- `api/_cc-domeinen.js` : Café Claude-kennisdomeinen, bepaalt wanneer een verwijzing naar Café Claude mag verschijnen
- `api/_houdbaarheid.js` : houdbaarheidstabel per rubriek, wordt door de beheerder gecureerd
- `ning/` : HTML-blokken voor de NING-site (AI-zoekpagina, zoekresultaat, menu)
- `wp-snippets/nlfr-if-zoek.php` : WP Code Snippet met shortcode `[nlfr_if_zoek]` voor Infofrankrijk
- `certs/ning-ca-bundle.pem` : publieke CA-certificaten voor NING
- `scripts/` : verkenning van de NING-zoek (`verkenning-ning-zoek.mjs`, `VERKENNING-NING-ZOEK.md`, `BEREIK-TEST-RESULTAAT.md`, `samples/`)
- `.github/workflows/nlfr-bereik-test.yml` : bereikbaarheidstest van nederlanders.fr

## Techniek

Vite 6, React 18, Vercel serverless functions in `api/`, `@upstash/redis` en `@upstash/ratelimit`. Scripts: `dev`, `build`, `preview`. Rate limits in `api/search.js`: abonnees van Infofrankrijk 40 per dag (technische veiligheidsgrens), ingelogde NING-leden 8 per dag, bezoekers 3 per dag, per IP of per e-mailadres. Het model in de code is claude-haiku-4-5-20251001.

## Externe diensten en namen van omgevingsvariabelen

- Anthropic: `ANTHROPIC_API_KEY`
- Serper: `SERPER_API_KEY`
- Upstash Redis: `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN`
- SSO met Infofrankrijk (HMAC): `INFOFRANKRIJK_SSO_SECRET`, dezelfde waarde als in `wp-config.php` van Infofrankrijk
- Nederlanders.fr (NING) en Infofrankrijk (WordPress) als bronnen en als plek waar de tool wordt ingebed

## Hoe het live gaat

Vercel: `vercel.json` bouwt met `npm run build` naar `dist` en stuurt alles behalve `/api/search` naar `/index.html`. Op Infofrankrijk wordt de tool ingebed met de shortcode uit `wp-snippets/nlfr-if-zoek.php`, op Nederlanders.fr met een iframe of met de HTML-blokken in `ning/`. De standaardtak van de repo is een werktak, `claude/nifty-fermat-nyqDs`, geen `main`.

## Regels en besluiten

Uit README.md:
- Cache-hits zijn gratis en tellen niet mee tegen de daglimiet.
- Controleer dat geen van de waarden van de omgevingsvariabelen begint of eindigt met whitespace.
- Zonder SSO-token werkt de app ook (gratis tier, op IP).

Uit `api/_houdbaarheid.js`: de houdbaarheidstabel wordt alleen op aanwijzing van de beheerder gewijzigd, niets wordt ooit op ouderdom verwijderd, oude bronnen zakken alleen in de score.

Uit `api/_cc-domeinen.js`: verwijzingen naar Café Claude mogen alleen verschijnen wanneer de zoekvraag binnen een kennisdomein valt.

Laatst nagelopen: 5 november 2026
