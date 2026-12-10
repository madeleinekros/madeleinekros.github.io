# Porteføljen til Madeleine Krøs

En statisk nettside laget med ren HTML og CSS. Den bruker ingen rammeverk, ingen JavaScript, ingen informasjonskapsler og ingen tjenester fra tredjeparter.

## Mapper

| Fil eller mappe | Innhold |
|---|---|
| `index.html` | Forsiden |
| `arngren.html` | Prosjekt 1: Å finne frem på arngren.net |
| `barnehage-hjem.html` | Prosjekt 2: Beskjeder mellom barnehage og hjem |
| `tansa.html` | Prosjekt 3: En tydeligere struktur for tansa.no |
| `forventninger.html` | Prosjekt 4: Når forventningene møter hverdagen |
| `css/stil.css` | Felles stilark for alle sidene |
| `bilder/` | Bildene, i WebP-format |
| `filer/` | CV-en (PDF) |
| `fonter/` | Skriftfilene (woff2) |

## Skrifter

Skriftene lastes fra din egen server, ikke fra Google. Da sendes ingen IP-adresser til tredjepart, noe som er i tråd med GDPR. Filene ligger i `fonter/`:

- `atkinson-hyperlegible-next.woff2`: brødtekst. Én variabel fil dekker både vanlig og fet skrift.
- `source-serif-4-600.woff2`: overskrifter.

Filene inneholder latinske tegn, også æ, ø og å. De er hentet fra Google Fonts. Begge skriftene har den åpne lisensen SIL Open Font License 1.1. Lisensteksten ligger i `fonter/OFL-atkinson-hyperlegible-next.txt` og `fonter/OFL-source-serif-4.txt`, og den skal følge med når siden publiseres.

## Se siden på din egen maskin

Åpne `index.html` i en nettleser. Ingen installasjon trengs.

## Publisere

Last opp hele mappen `nettside` til et webhotell. Alle filene er statiske, så alle vanlige webhotell fungerer, for eksempel et norsk webhotell eller GitHub Pages.

## Tilgjengelighet

- Lenke for å hoppe til innholdet, landemerker (`header`, `nav`, `main`, `footer`) og én `h1` per side.
- Synlig fokusmarkering for tastaturbrukere.
- Trykkflater på minst 44 × 44 px.
- Fungerer uten sidelengs scrolling ned til 320 px bredde.
- Tekstkontrast på AAA-nivå.
- Alle bilder har alt-tekst, og bildene på prosjektkortene på forsiden har tom alt-tekst (`alt=""`).
