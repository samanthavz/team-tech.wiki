# ✨ Clean Code

Wanneer je in een team gaat werken is het belangrijk dat andere mensen voort kunnen bouwen op wat er al geschreven is. Je wilt natuurlijk samenwerken en dat gaat het best als je duidelijke afspraken hebt over de manier waarop je code schrijft. Dit zijn de coding standards waar wij ons aan gaan houden:

1. Namen schrijven in [CamelCase](https://nl.wikipedia.org/wiki/CamelCase#:~:text=CamelCase%2C%20CamelCaps%20of%20InterCaps%20is,vervangen%20door%20de%20corresponderende%20hoofdletter.). Dus dat betekent in plaats van een spatie, gebruik je een hoofdletter bij het volgende woord: *rodeAuto*.
2. Gebruik maken van [linters](https://github.com/samanthavz/project-tech/wiki/Linters) en een formatter, zodat je sneller je fouten kan opmerken/verbeteren.
3. Duidelijke naamgeving van variabelen, functies, bestanden en commits messages.
4. gebruik ```let``` en ```const```, geen ```var```. Aangezien ```let``` en ```const``` een verbeterde versie zijn van ```var```.
5. Overzichtelijke mappenstuctuur. Hoewel dit geen code is, is het toch belangrijk dat je teamleden gemakkelijk bestanden kunnen terugvinden.
6. Geen onnodige comments of code in comments laten staan. Maak daarintegen wel veel gebruik van comments op plekken waar ze nuttig zijn.
7. Houd je code overzichtelijk, dus bijvoorbeeld geen if/else statements van 100 regels lang / functies zo klein mogelijk houden. (Zorg dat je team de code makkelijk kan lezen!!)
8. ```TAB``` = 2 spaties. Als we dit aanhouden dan blijft dit ook consistent. Dit is iets wat een formatter natuurlijk ook kan oplossen, maar just in case!

## 🔎 Linter & formatter

Linters zorgen ervoor dat je code 'clean' is. Dit betekent geen errors en issues. Ze gaan goed samen met formatters (formatters zorgen ervoor dat je code mooi staat geschreven, dus niet per se errors). Als jij een linter, bijvoorbeeld ESLint, installeert via jouw code editor zal de linter ergens gaan aangeven of er wel of geen problemen in je code zijn. 

We hebben gezamelijk afgesproken om als linter ```ESLINT``` te gebruiken en als formatter ```prettier```. Veel van ons gebruikte dit al en daarnaast werken ze goed samen. In onze eigen wiki's hebben we natuurlijk al onderbouwd waarom we hier zelf in eerste instantie voor hadden gekozen, dus daar gaan we hier niet veel meer op in. Kort samengevat: het meest gebruikt en beste ratings op het internet.

We hebben ook een custom run script in ons project staan. Dit is zodat, als je dat wilt, je een command kan intypen voor een linter check.

<img src="./images/linter2.png" alt="errors eslint in terminal" width="450"/>

---


### Bronvermelding

- Dermott, R. (z.d.). ryanmcdermott/clean-code-javascript. GitHub. https://github.com/ryanmcdermott/clean-code-javascript
