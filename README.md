# ICTAC 2027 website

Source for the **ICTAC 2027** conference website — the 24th International
Colloquium on Theoretical Aspects of Computing, Hyderabad, India, 7–11 December
2027, hosted by IIIT Hyderabad.

Built with [Quarto](https://quarto.org). Styling (navy / cream / teal / gold,
serif display headings) follows the ICTAC 2027 welcome deck.

## Structure

```
_quarto.yml      Site config + navbar
styles.scss      Theme (colours, hero, cards, timeline)
index.qmd        Home / landing (hero with IIIT logo + skyline)
about.qmd        About ICTAC + topics
cfp.qmd          Call for Papers
dates.qmd        Important dates (TBA timeline)
registration.qmd Registration (categories TBA)
speakers.qmd    Invited speakers
program.qmd     Programme
venue.qmd        IIIT Hyderabad + the city
travel.qmd       Getting here, visas, weather
committees.qmd   Organising team
history.qmd      Past editions + ICTAC 2026 details
assets/          original PDF skyline and IIIT logo; derived tree mark and favicon
.github/workflows/publish.yml   Auto-render + deploy to GitHub Pages
```

## Preview locally

Install Quarto from <https://quarto.org/docs/get-started/>, then:

```bash
quarto preview      # live-reloading local server
quarto render       # builds the static site into _site/
```

## Publish to ictac2027.github.io

This repo is set up to render and deploy automatically with GitHub Actions — you
don't need Quarto on your own machine.

1. Create a repository under the **ictac2027** GitHub account named
   **`ictac2027.github.io`** (a user/organisation Pages repo).
2. Push these files to the `main` branch:

   ```bash
   cd ictac2027
   git init
   git add .
   git commit -m "ICTAC 2027 site"
   git branch -M main
   git remote add origin git@github.com:ictac2027/ictac2027.github.io.git
   git push -u origin main
   ```
3. In the repository settings, go to **Settings → Pages** and set
   **Source** to **GitHub Actions**.
4. The `publish.yml` workflow renders the Quarto site and deploys it. The site
   will be live at <https://ictac2027.github.io>.

Every push to `main` re-renders and redeploys automatically.

## Content status

Deadlines, invited speakers, registration, programme committee and the full
programme are marked **TBC/TBA** and should be filled in as they are confirmed.
Organiser and committee details are taken from the welcome deck; past-edition
data from the [ICTAC 2026 site](https://ictac2026.github.io).

## Visual assets

The skyline and white institutional logo are directly extracted from page 1 of
`ICTAC2027_Welcome.pdf`, including the original alpha masks. The skyline is
cropped only to its visible slide bounds (and empty top rows). The navbar tree
is cropped from the same logo and recoloured navy for the cream background.
The original PDF is not needed to build the website. The hero uses live HTML
text and responsive layout, not a screenshot of the presentation. Fonts are
loaded from Google Fonts, with system fallbacks.

## Typography — Signika Negative edition

Signika Negative is used for the hero, headings, navigation and body, using
weights 300–700 from Google Fonts. The gold dates are upright, since this
family does not provide a native italic. If the font service is unavailable,
Cabin (where installed) or the system sans-serif is used. The skyline, logo,
colour palette and conference content are unchanged.

The separate standalone HTML preview loads the same font from Google Fonts
when opened in an online browser; no Quarto installation is needed to view it.
The preview is a layout approximation, not a Quarto-rendered page.

Typography: Signika Negative is explicitly set for Bootstrap body text, Quarto content, headings, navigation, tables, controls and search. Code and icon fonts are intentionally preserved. Google Fonts requires network access.
