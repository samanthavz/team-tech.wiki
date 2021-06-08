# 👩‍💻 Git Strategies

Als je samenwerkt in een team is het goed om samen te overleggen hoe je bijvoorbeeld code commit, hoe je version control gebruikt en hoe je met branches te werk gaat. Hieronder heb ik kort beschreven hoe wij dit aanpakken tijdens het teamproject.

## 🤖 GIT

Voor version control gebruiken wij [GIT](https://git-scm.com/). GIT is een open source version control system waarbij je makkelijk je code kan opslaan op GitHub. Via GIT kan je commits maken en je code pushen. Dit kan bijvoorbeeld naar de default branch ```main```. Veel mensen halen master en main  door elkaar, maar ze zijn eigenlijk hetzelfde. Sinds kort noemen we de default branch ```main``` i.p.v. ```master```. (Fun fact: de reden waarom ```master``` veranderd is naar ```main``` is omdat ```master``` negatieve referenties heeft naar de slavernij).

Als je in een team werkt zijn andere branches naast ```main``` ook erg nuttig. Deze andere branches staan los van de main code en je kan er dus ook mee werken zonder die code te beïnvloeden.  Je kan dan zonder de main code aan te passen dingen gaan uitproberen. Zo kan je hier en daar testen en als het niks wordt, kan je het makkelijk verwijderen. Ook kan je tegelijk aan verschillende features werken. Zodra jouw code werkt, kan je een pull request maken. Als je teamgenoten de code hebben bekeken en goed vinden, kan je die branch mergen met je main code. De afbeelding hieronder geeft weer hoe branches werken. New_feature zou in ons geval dan een branch zijn waar wij aan werken naast de main code.

<img src="./images/git_branch.png" alt="example branch structure" width="450"/>

## 🧠 GIT strategies

Je kan voor jezelf en je team invullen wanneer je commits maakt, hoe je commits maakt, hoe en met welke branches je werkt etc. Dus hoe pakken wij dit aan?

#### Branches

Aangezien we nu in een team werken, zijn branches een belangrijk aspect geworden binnen GIT. We hebben samen besproken wanneer we een nieuwe branch beginnen en hoe we dit indelen. We hebben 4 belangrijke richtingen:

* main
* dev
* features & topics
* sub-branches

We hebben dus de main branch. Hier is aan het begin een simpele opzet voor gemaakt door de Git leader. We pushen hier verder niet veel naar. De main branch mag alleen bestaan uit volledig werkende code. Dit zal dus ook uiteindelijk de code zijn die gedeployed wordt op heroku. I.p.v. main werken we dus vooral met de dev branch. Dit doen we zodat we een branch hebben om alles op te testen wanneer we code en features samenvoegen. Zo is main geen "test" branch. We mergen pas stukken code naar dev (zoals features), als het werkt. Als laatste hebben we dus aparte branches voor elke feature en topic. Zo hebben we bijvoorbeeld de mvp op zo'n branch gemaakt toen we dat aan het opzetten waren. Deze branches is waar we het meeste naar committen. Dit is vaak nog niet werkende code, maar de code waar we op dat moment lokaal aan werken.

Deze branches hebben ook allemaal sub-branches. Denk bijvoorbeeld aan de frontend en de backend van een feature. Ook zijn er andere aftakkingen zoals linters en readme. 

We hopen natuurlijk merge conflicts te voorkomen, maar als het toch voorkomt dan komen we daarvoor samen om te bepalen welke code moet blijven en welke code weg gaat.

#### Mergen

Als we code op een feature branch willen mergen naar bijvoorbeeld dev, maken we een pull request. Dit gebeurt op github waardoor de rest van het team de code kan inzien. We hebben op de dev en main branch de volgende regels ingesteld:

* Je mag niet zonder reviews mergen
* De request moet 2 reviews hebben
* Als je een pull request reviewed laat de commentaar of feedback achter

De feature & topic branches daarintegen zijn wel open voor mergen zonder toestemming van teamleden. Dit betekent niet dat een pull request gegenegeerd moet worden, we streven naar zoveel mogelijk feedback en commentaar op de pull request. We hebben dit zo gedaan omdat het anders zou betekenen dat iemand op het team moet wachten totdat ze online zijn om zijn code te kunnen mergen met een andere feature branch. Aangezien we maar twee weken hebben voor dit project zou het te veel tijd in beslag nemen. Om dit bij andere gevallen zo goed mogelijk op te lossen hebben we afgesproken om een whatsapp bericht in de groep achter te laten zodra je een pull request hebt gemaakt. Zo weet iedereen wanneer het slim is om even github te bekijken.

#### Commits

Dit is vaak persoonlijke voorkeur, maar we proberen zo veel mogelijk te committen. Zo kunnen we altijd makkelijk terug en hoeven we ons niet zorgen te maken dat we code niet hebben opgeslagen. Zodra ik bijvoorbeeld aan committen denk, moet ik dit doen. Commit messages zijn ook belangrijk als je in een team werkt. Zo kunnen je teamleden lezen en terugvinden wat je gedaan hebt. Regels voor commit messages:

- Zo kort en duidelijk mogelijk
- Het moet voor anderen ook logisch zijn

#### Cli
Voor die commits gebruiken we de terminal en niet de website. Waarom? Het is simpelweg veel sneller en kost je een simpele handeling:

1. Zorg dat je in de juiste folder zit (gebruik ```cd``` om daar te komen)
2. git add .
3. git commit -m "schrijf hier wat je hebt gedaan"
4. git push

---

### Bronvermelding

- Afbeelding: Pongpipat, E. C. M. (z.d.). 12 Branching (git branch) | Git & GitHub Tutorial for Scientists: It’s Not Only for Programmers. gitbookdown. Geraadpleegd op 3 juni 2021, van https://gitbookdown.dallasdatascience.com/branching-git-branch.html


Ga verder naar [Code standards](https://github.com/samanthavz/team-tech/wiki/Code-Standards) om te lezen hoe wij als team onze code afstemmen om het zo consistent mogelijk te maken.