# ZELENA – Website

Investoren-One-Pager für ZELENA (Medizinalhanf & CBD aus der Ukraine), dreisprachig DE / EN / UK.
Statische Seite ohne Build-Schritt – Hosting bei Hostinger (Git-Deployment nach `public_html`).

## Struktur

| Pfad | Inhalt |
|---|---|
| `index.html` | Die Seite (HTML, CSS, JS und alle drei Sprachversionen in einer Datei) |
| `favicon/` | Favicons (SVG, ICO, PNG, Apple Touch Icon) |
| `assets/og-image.png` | Vorschaubild für Social Media (1200 × 630) |
| `brand/` | Logo-Varianten als SVG + PNG (quer, gestapelt, nur Bildmarke; farbig und weiss) |
| `robots.txt` | Erlaubt Google, Bing und alle gängigen KI-Crawler (GPTBot, ClaudeBot, PerplexityBot, …) |
| `sitemap.xml` | Sitemap inkl. hreflang und Bild |
| `llms.txt` | Kurzfassung der Seite für KI-Suchmaschinen |
| `site.webmanifest` | Web-App-Manifest (Icons, Theme-Farbe) |
| `.htaccess` | Hostinger/Apache: HTTPS-Weiterleitung, Security-Header, Caching |

## Vor dem Livegang anpassen

1. **Domain:** `https://zelena-cbd.ch` ist ein Platzhalter. Suchen & Ersetzen in `index.html`, `sitemap.xml`, `robots.txt`, `llms.txt`.
2. **Mailadresse:** In `index.html` die Konstante `INVEST_MAIL` (aktuell `invest@zelena-cbd.ch`).
3. **Platzhalter im Lizenz-Abschnitt:** Lizenznummer, Behörde, Name des Professors und des Spitals (gestrichelt markiert, `class="ph"`).
4. **Rendite-Aussage** (Ziel: Einlage verdoppeln in bis zu 2 Jahren) rechtlich prüfen lassen (FIDLEG/UWG).

## Sprachen

Die Sprache wird per Umschalter oben rechts gewählt und im Browser gespeichert.
Direktlinks: `/` (DE), `/#en`, `/#uk`.

## SEO & KI-Sichtbarkeit

- Meta-Tags für Google, Open Graph (Facebook, LinkedIn, WhatsApp) und Twitter/X
- Strukturierte Daten (schema.org JSON-LD): Organization, WebSite, WebPage, InvestmentOrDeposit, FAQPage
- `robots.txt` lässt KI-Crawler ausdrücklich zu, `llms.txt` liefert ihnen die Kernfakten
- Canonical, hreflang (de/en/uk), Sitemap

## Deployment (Hostinger)

hPanel → Websites → Erweitert → Git: Repo verbinden, Branch `main`, Zielordner `public_html`. Auto-Deployment per Webhook aktivieren. Header und Caching kommen aus `.htaccess`.
