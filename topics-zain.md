# Zains topics

## Filter

In het teamproject hebben we allemaal een feature gekozen om de komende twee weken aan te werken, alleen omdat wij vier soortgelijke features voor het indivduele gedeelte hebben, moeten we nu een compleet nieuwe feature doen.
Ik heb gekozen voor filteren, hierbij wordt er gefilterd op:

- Welke ras hond, hierbij kan de gebruiker meerdere voorkeuren opgeven.
- Hoe oud de hond mag zijn, hierbij kan de gebruiker een getal invullen voor de maximale leeftijd.
- Of de hond al geliked / gedisliked zodat die niet twee keer wordt getoond aan de gebruiker.

_Wanneer er tijd over is, kan de gebruiker ook filteren op het geslacht, dus man en / of vrouw. Alleen was dit helaas niet het geval._

## Minify

Als topic heb ik gekozen voor minification. Minification is het proces waarbij bestanden kleiner worden gemaakt om bijvoorbeeld de pagina sneller te laden of wanneer de gebruiker een databundel gebruikt, dan verbruikt hij minder MB's. Dit allemaal leidt weer tot een betere User Experience.

### Waarom een minifier gebruiken?

Naast dat de computer je code begrijpt, is het ook belangrijk dat een andere developer weet hoe je jouw logica hebt toegepast op de code. Daarom gebruiken developers, dus ook wij, witruimtes om het meer leesbaar te maken en plaatsen we comments zodat het voor anderen ook duidelijk is.
Dit is natuurlijk handig voor andere developers, maar onhandig wanneer een pagina wordt geladen, de code is namelijk langer en zorgt er dus voor dat het laden er langer overdoet.

(VOORBEELD GEVEN VAN ONZE CODE)

### Hoe gebruik je een minifier?

Ik heb gebruik gemaakt van [UglifyJS](https://www.npmjs.com/package/uglify-js) voor de javascript en [CSSNano](https://www.npmjs.com/package/cssnano) voor de CSS. Er zijn veel diensten beschikbaar om zowel je CSS als je Javascript te verkleinen en veel daarvan werken via een website, maar ik vind het handiger om via de command line het snel te doen en dus vandaar dat ik het met deze NPM packages heb gedaan.

#### CSSNano

Het installeren en gebruiken van CSSNano is vrij makkelijk, ook voor als je een beginner bent op dit gebied. Het installatieproces verliep zonder problemen totdat ik `npx postcss style.css > output.css` in de CLI deed, hier kreeg ik een error en kwam er uiteindelijk achter dat ik de routing goed moest doen en heb ik dat dus aangepast naar `npx postcss static/public/styles/style.css > output.css`.

Ons project is niet supergroot en dus was onze oorspronkelijke css file 12Kb, na gebruik van CSSNano is die 0Kb.

#### UglifyJS

Het gebruik van UglifyJS daarentegen was wel wat lastiger. Op de [NPM pagina](https://www.npmjs.com/package/uglify-js) werd het voor mijn idee uitgelegd dat je het makkelijk met de CLI de door jouw gekozen bestanden kan kleiner maken, maar dat was niet zo.

Eerst heb ik de package geinstalleerd en een uglify.js bestand gemaakt, vervolgens heb ik in de package.json bij scripts `"uglify": "node uglify.js"` toegevoegd. Omdat ik niet zo goed wist wat ik hier allemaal moest neerzetten had ik gezocht op internet en via [Stackoverflow](https://stackoverflow.com/questions/44190204/how-to-minify-files-using-only-uglifyjs) het antwoord gevonden. Toen ik hiermee aan de slag ging en het in mijn code zette werkte het niet. Ik kwam erachter dat het command niet `npm uglify` maar `npm run uglify` was en na een paar kleine aanpassingen werkte het wel.

Ik heb het bestand router.js gebruikt om te kijken hoe het in zijn werking gaat, het originele router.js bestand was 984 bytes en de router-mini.js, dus het minified bestand, is 844 bytes.

### Bronnen

- Hansen, R., Prevost, C., Oh, J., Soikis, M., & Hasson, E. (2019, 30 december). What is Minification | Why minify JS, HTML, CSS files | CDN Guide | Imperva. Learning Center. https://www.imperva.com/learn/performance/minification/-
- Bazon, M., Lam, A., & van Velzen, R. (2021, 5 juni). npm: uglify-js. Npm. https://www.npmjs.com/package/uglify-js
- Dalecky, V. (2021, 13 januari). npm: nano-css. Npm. https://www.npmjs.com/package/nano-css
