# 🙋‍♀️ Samantha's Topics

## Profiel aanpassen

Aangezien we allemaal een soortgelijke feature hadden voor de individuele opdracht, gaan we naast en topic allemaal nog een extra feature uitwerken. Dit doen we zodat de app completer is en zodat er meer ruimte is voor topics. Natuurlijk is dit meer werk en aangezien we maar twee weken hebben, ga ik de feature vrij simpel houden. Ik heb gekozen voor: **Het aanpassen van je profiel**. Ik ga ongeveer vijf input fields toevoegen, waarvan er twee belangrijk zijn voor het filteren. Dit gaat Zain verder uitwerken met filteren. Ik heb voor de profiel pagina het volgende design gemaakt (en er naast hoe het is geworden met code):

<img src="./images/profile_design.PNG" alt="adobe ux design of the profile-page" width="250"/>
<img src="./images/profile_design2.PNG" alt="adobe ux design of the profile-page" width="280"/>

De eerste form fields waren vrij makkelijk. Bij het ```breeds``` formulier ben ik wat langer bezig geweest. Ik heb meerdere NPM packages geïnstalleerd, veel docs gelezen en veel code toegepast. Ondanks dat is het me alleen niet gelukt om er een mooie dropdown van te maken die ik voor ogen had. Omdat we niet veel tijd hadden voor het teamgedeelte heb ik er dan ook maar voor gekozen om het standaard HTML select formulier aan te houden. Verder werkt hij wel helemaal, dus daar ben ik blij mee. 

Breeds bestaat uit een functie waarin ik loop over alle data die meegestuurd wordt bij het formulier. Vervolgens check ik voor het juiste ID en vervang de data door de nieuwe meegestuurde data. Omdat breeds dus een ander verhaal is, heb ik die apart gezet in een if statement. Zie de volgende code:

```js
for (const item in data) {
      let update = `${data[item]}`;
      // console.log(item);
      if (item === "breed") {
          collection.findOneAndUpdate(
            { _id: o_id },
            { $set: {breed: chosenBreeds} }
          )
      } else {
        await collection.findOneAndUpdate(
          { _id: o_id },
          { $set: { [item]: update } }
        );
      }
    }

```


---


## API

Als topic heb ik iets gekozen uit [de lijst van backend](https://github.com/cmda-bt/be-course-20-21/blob/main/topics.md): Fetch a public external API from the server and render that data. Een API, oftewel een application programming interface, is een manier van samenwerken/communiceren met een andere applicaties, gegevens of apparaten. Zo kan je dus gegevens overdragen van het ene systeem naar het andere systeem. Dit is bijvoorbeeld handig als je veel data wilt ophalen en dit waarschijnlijk al ergens op het internet staat. Bij elke API krijg je vaak instructies mee met hoe je de data kan toevoegen aan jouw app of software.

Ik heb voor deze topic gekozen, omdat ik vind dat dit goed samen gaat met mijn idee voor profiel editten en voorkeuren instellen. Ik was van plan om eerst alle hondenrassen er handmatig in te zetten, maar met een API kan dit natuurlijk veel makkelijker en leer je er ook meer van.

Ik ga dus met een API werken om data in te laden in mijn feature. Ik ga hiervoor op zoek naar een hondenras API om alle honderassen in laden in je profiel. Vervolgens kan je zoeken tussen al die rassen en voor jezelf instellen welke je wilt zien. Ik heb al rond gezocht en heb de volgende website gevonden: [The Dog API](https://documenter.getpostman.com/view/4016432/the-dog-api/RW81vZ4Z). Het inladen van data ging erg simpel. Zie de volgende code om te zien hoe ik dit gedaan heb:

```js
apiFetch("https://api.thedogapi.com/v1/breeds?limit=200&page=0");
async function apiFetch(url) {
  const response = await fetch(url);
  var data = await response.json();
  data.forEach((item) => breeds.push(item.name));
}

```

---

### MVC

Ook heb ik voor de topic: MVC gekozen. MVC staat voor Model-View-Controller en wordt ingezet om je code te organiseren. Het is een ontwerppatroon waarbij je je code opdeelt in drie delen: datamodel (model), hoe je je data presenteert (view) en de applicatielogica (controller). In het model deel zet je alles wat te maken heeft met je database, dus bijvoorbeeld de connectie en hoe je data uit je database haalt/aanpast. View is in mijn geval de templating engine, dus wat je laat zien in de frontend. Controller verwerkt en reageert op alle events. Hierin schrijf je hoe je je data gaat gebruiken.

<img src="./images/mvc.jpg" alt="mvc structure diagram" width="450"/>

De reden waarom mensen een MVC-model gebruiken is omdat de code goed leesbaar is en het makkelijk is om over te nemen. Dit is dus perfect als je in een groep werkt. Alles is ook goed georganiseerd en gescheiden. Dit zorgt er met name voor dat bijvoorbeeld veranderingen in views niet direct invloed heeft op het datamodel.

Ik heb voor MVC gekozen, omdat ik deze term meerdere keren gehoord heb tijdens mijn gesprekken voor A1. Toen had ik dit namelijk nog niet toegepast. Toen ik ging lezen over MVC werd er ook vaak gezegd dat veel bedrijven erg blij zijn als je deze structuur aanhoudt, dus het is handig om te kennen. Dit is  iets wat je niet terugziet op de website, maar juist alleen in je code. Aangezien we verder bouwen op mijn individuele opdracht ga ik mijn hele code omschrijven en in een MVC-structuur zetten. 

---

### Bronvermelding

- M. (2019, 14 december). A Beginner's guide to Ruby on Rails MVC (Model View Controller) Pattern. Hackernoon. https://hackernoon.com/beginners-guide-to-ruby-on-rails-mvc-model-view-controller-pattern-4z19196a

- Schoemaker, L. (2019, 23 oktober). Wat is een API en wat kan je ermee? Salesforce NL Blog. https://www.salesforce.com/nl/blog/2019/10/wat-is-een-api.html

- Wikipedia-bijdragers. (2021, 1 maart). Model-view-controller-model. Wikipedia. https://nl.wikipedia.org/wiki/Model-view-controller-model
