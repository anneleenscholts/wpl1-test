# Mini-website voorbeeldproject (PXL)

Een lesvoorbeeld van een kleine website met twee pagina's: een verslag van een
werkbezoek en een portfolio. Bij elke push controleert een GitHub Actions pipeline
een paar basisvereisten en zet de site daarna online via GitHub Pages.

## Gebruikte technologieën

- **HTML5**: semantische elementen zoals `header`, `nav`, `main`, `section`, `article`, `aside`, `figure` en `footer`. Genummerde lijsten staan in een `ol`, de korte gegevens onder de titels in een `dl`.
- **CSS3**: één eigen stylesheet (`public/css/style.css`). Kleuren en lettertypes staan in custom properties. De lay-out gebruikt CSS Grid en Flexbox.
- **Vanilla JavaScript** (`public/js/script.js`): klik je op een kleur in het portfolio, dan kopieert het script de hexcode naar je klembord. Het script wordt met `defer` geladen in de `<head>`.
- **Google Fonts**: Leckerli One voor accentwoorden en mijn naam, League Spartan voor al de rest. Beide worden in de `<head>` geladen met een `<link>`.

## Credits

- Placeholderfoto's via [placehold.co](https://placehold.co).
- Lettertypes via [Google Fonts](https://fonts.google.com) (Leckerli One, League Spartan).

### AI-gebruik

Ik heb Claude Code gebruikt om de site op te maken. Dat ging in drie rondes.

Eerst heb ik een ontwerpvoorbeeld aangeleverd. Daarmee heeft de AI de werkbezoekpagina
opgemaakt, en ik heb dezelfde stijl laten doortrekken naar het portfolio. Daarna heb ik mijn
eigen stijlgids gegeven: het kleurenpalet (#AEB8F6, #305952, #54F7C3, #FFFFFF) en de
lettertypes Leckerli One en League Spartan. Het resultaat zag er nog te veel uit als iets wat
een AI maakt, met emoji's en afgeronde kaartjes. Daarom heb ik in een derde ronde
screenshots van portfolio's die ik mooi vind laten zien. Op basis daarvan is de site
opnieuw opgemaakt, met grotere titels, dunne lijnen en genummerde lijsten in plaats van kaartjes.

Bij die laatste ronde heeft de AI ook een paar korte teksten toegevoegd, zoals de woorden in
de lopende band en de kernzin bij mijn conclusie. Al mijn teksten heb ik door de AI laten nalezen,
zodat ze professioneler en consistenter klinken. Omdat sommige zinnen daarna te stijf en
te "AI" klonken, heeft de AI ze op mijn vraag eenvoudiger herschreven. Deze README is ook met
AI herschreven.

De inhoud van het verslag heb ik zelf geschreven. De projecten en het kleurenpalet in het
portfolio heb ik zelf gekozen. Na elke ronde heb ik nagekeken of alles klopte, en aangepast
wat ik anders wilde.

## Privacy

Dit voorbeeld is verzonnen: de namen, e-mailadressen en het bedrijf bestaan niet. De pagina's
laden geen trackers of analytics. Het enige wat iets doet, is de knop om een kleur te kopiëren
in het portfolio. Dat gebeurt in je eigen browser via de Clipboard API, er wordt niets verstuurd
of bewaard.
