# Password Hashing

Om ervoor te zorgen dat de data van de gebruikers veilig blijven is het belangrijk dat de wachtwoorden van de gebruikers op een beveiligd manier bewaard zijn. De wachtwoorden in de database opslaan is zeer onveilig. Om dit veilig te doen wordt er gebruik gemaakt van versleuteling. Door het zogenaamde hashen kan niemand de echte wachtwoord zien alleen doormiddel van de hash package.
Er zijn verschillende encryptie packages die ervoor zorgt dat de wachtwoorden gehasht staan in de database.

## Bcrypt vs Argon2

Bcrypt is een package dat sinds 1999 er al is. Het is een bekende maar toch wel wat oudere package. Op dit moment zijn er wat nieuwe packages als het gaat om hashing zoals de Argon2. Argon2 heeft een tal aan prijzen gewonnen als het gaat om veiligheid. Maar het is toch wal wat nog nieuw. En als het gaat om tutorials op het internet hoe bcrypt toegepast kan worden zit het internet er vol mee. 
Het zijn de twee bekendste packages die beide goed werken. Ik heb toch gekozen voor Bcrypt omdat er meer handige video's ervan zijn om dit toe te gaan passen.


Salt is een random waarde die inbegrepen zit in het maken van een hash string in een te lezen vorm. Bij het opslaan van de hash string wordt de salt ook opgeslagen. Door te hashen met salt erbij zal de hash niet meer voorspelbaar zijn te kraken. Je hebt ook saltrounds, in mijn code heb ik gekozen voor 10 rounds. Dit houdt in dat hoeveel er tijd nodig is om een hash aan te maken. 10 is de aantal rondes dat veilig genoeg is maar niet te lang duurt. Hoelanger er over gedaan wordt des te veiliger. Waardoor het moeilijker is voor een brute-force. 

In mijn code zie je dat zodra de gebruiker bij het registreren wachtwoord invult dat hij gehasht wordt. Ook gebruik ik bcrypt voor het inloggen om de wachtwoord te controleren of het wel correct is met de database.
```
bcrypt.genSalt(10, (err, salt) => {
   bcrypt.hash(newUser.password, salt, (err, hash) => {
          if (err) throw err;
          newUser.password = hash;
          newUser
            .save()
            .then(() => {
              console.log("✅ Registration successful!");
              res.redirect("/home");
            })
            .catch((err) => console.log(err));
```


```

// Match password
bcrypt.compare(password, user.password, (err, isMatch) => {
  if (err) throw err;
  if (isMatch) {
    return done(null, user);
  } else {
    console.log("Password incorrect");
    return done(null, false, { message: "Password incorrect" });
          }
        });
```

### Bronnen

* Stackexchange https://security.stackexchange.com/questions/193351/in-2018-what-is-the-recommended-hash-to-store-passwords-bcrypt-scrypt-argon2
* Bcrypt Tutorial in Nodejs | Understand Hashing, Salt, Rainbow Tables and Bcrypt https://www.youtube.com/watch?v=ro1WmoP4CZs
* Salt and Hash Passwords with bcrypt https://heynode.com/blog/2020-04/salt-and-hash-passwords-bcrypt

# Nodemailer

Het leek me een leuk idee om na het registreren een email te verzenden naar de gebruiker als een bedankje. Dit doe ik met Nodemailer. Ik heb er voor gekozen om een gmail account te maken genaamd doggoswipe@gmail.com. 
Ik heb in de env de email en wachtwoord van de mail staan om dit geheim te houden. Ik heb een transporter gemaakt om in een ander plek een mail te kunnen versturen met Nodemailer. Ik heb de transporter geëxporteerd en in de controller gebruikt. 
```
const transporter = nodemailer.createTransport({
  service: "gmail",
  auth: {
    user: process.env.EMAIL_USER,
    pass: process.env.EMAIL_PASS,
  },
});
```

Ik heb een mailoptions gemaakt waarin de inhoud van de mail staat die wordt verstuurt na het registreren. Met behulp van de transporter laad ik deze in om de email te verzenden. De mail bestaat uit een bedankje voor het joinen van DoggoSwipe. Je wordt gegroet met je naam en eronder een leuke banner! 

```
let mailOptions = {
        from: "🐶 DoggoSwipe 🐶 <doggoswipe@gmail.com>",
        to: newUser.email,
        subject: "Thanks for joining DoggoSwipe🐕",
        text: `
        Hey ${newUser.name}!
        We are super happy for joining DoggoSwipe!
        Have fun with the Doggo's 🐶!
        `,
        attachments: [
          {
            filename: "BannerThanksForJoining.png",
            path: "./static/public/images/BannerThanksForJoining.png",
          },
        ],
      };

transporter.sendMail(mailOptions, (err) => {
        if (err) {
          console.log(err);
          return false;
        }
        //console.log(result);
        console.log("📤 Email sent to %s!", newUser.name);
      });
``` 

<img src="https://i.ibb.co/YBK7FRR/mail.png" width="20%" />

### Bronnen

* Send email attachments - Nodejs https://www.youtube.com/watch?v=9zEhGUIUwxY&t=126s
* Send email with Nodemailer using gmail account - Nodejs https://www.youtube.com/watch?v=Va9UKGs1bwI&t=485s


