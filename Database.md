# 📊 MongoDB

Voor onze database gebruiken we MongoDB. Dit is een databank platform waarin je makkelijk je data in de cloud kan zetten. Dit betekent dat het vanuit meerdere plekken toegankelijk is, want het is niet lokaal opgeslagen. We hebben als team mongo gekozen omdat wij het allemaal kennen vanuit het individuele gedeelte, dus is het makkelijk om op te zetten. Aangezien we verder bouwen op Samantha's concept heeft zij users aangemaakt voor de andere leden, zodat zij ook toegang hebben.

# 🏗 Structure

Aangezien mijn database ook beveiligd is en niet toegankelijk voor iedereen, leg ik hier de structuur uit. Zo kan iedereen dit na doen en zijn eigen database voor deze app maken. Het is niet te complex.

De database bestaat uit twee collecties: Doggos en Users. Deze twee collecties roepen we, naast de database, ook aan in onze code. In Doggos staat alle informatie van de accounts van de honden. Users bestaat uit alle geregistreerde users. Hieruit halen we ook informatie voor het filteren en inloggen. Hieronder zie je een diagram van de structuur.

<img src="./images/database.png" alt="example branch structure" width="450"/>

## collecties

### 🐕 Doggos
Als eerst hebben we een ```Doggos``` collectie. Hierin staat alle informatie per hond opgeslagen in een JSON-format. Deze informatie bestaat uit: Name, images, content, breed, price, age, gender en een id. Hieronder zie je de JSON-format van één hond. Dit zou je makkelijk kunnen kopieëren, aanpassen en duplicaten binnen een database.

```json
  {
    "name": "Karel",
    "imgSrc": "./images/dogPic.jpg",
    "content": "Woof",
    "breed": "Chihuahua",
    "price": "$300",
    "age": 3,
    "gender": "./images/male.png",
    "userId": 1
  }
```

### 👨‍👩‍👦‍👦 Users
De andere collectie heet ```Users```. Dit wordt gebruikt voor inloggen/registreren. Hierin sla je uiteindelijk ook je likes, dislikes en andere filters op, zodat de app makkelijk voor jou kan filteren. Users bestaat uit: name, lastname, age, img, status, een liked array, een disliked array en maxage. Deze data wordt automatisch voor jou aangemaakt als je een account aanmaakt. Zie hieronder de JSON-format:

```json
  {
    "name": "Samantha",
    "lastname": "van Zandwijk",
    "age": "19",
    "email": "blablabla@gmail.com",
    "password": "secret hash",
    "status": "I'm looking for a cute dog!",
    "breed": [],
    "likedDoggos": [],
    "dislikedDoggos": [],
    "maxAge": 10
  }
```
### 📱 msgs

De collectie ```msgs``` wordt gebruikt voor het chatten. Deze data wordt automatisch aangemaakt als je een bericht stuurt. Hieronder zie je de JSON structuur. (Het is dus niet nodig om dit na te maken).

```json
  {
    "msg": "insert msg",
    "timeNow": "00:00",
    "user": "GEBRUIKER",
  }
```

Met deze informatie kan je makkelijk zelf onze database namaken. Volg de volgende stappen:

1. Ga naar MongoDB compass
2. Connect met jouw mongodb
3. Maak een nieuwe database aan genaamd: DoggoSwipe
4. Maak binnen DoggoSwipe twee nieuwe collecties aan: Doggos en Users
5. Ga naar die collecties en druk op ADD DATA
6. Importeer een JSON bestand met dezelfde inhoud als hierboven uitgelegd