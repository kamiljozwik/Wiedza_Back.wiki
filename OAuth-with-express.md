Open Authorization - Allow us to use fb, google, etc to login to our application.

## OAuth flows
1. Użytkownik wchodzi na naszą stronę i klika 'loguj z google'
2. Na naszej aplikacji express mamy route np. `/auth/google` który przenosi użytkownika do ekranu logowania google
3. Gdy użytkownik się zaloguje, wraca do aplikacji w express i jest przekierowany do route np. /auth/provider/callback, gdzie przejmujemy dane użytkownika wysłane z google i sprawdzamy, czy już mamy tego użytkownika w bazie danych.
4. Jeżeli nie, to tworzymy użytkownika w naszej bazie danych, jeżeli tak, to logujemy. 
5. Następnie tworzymy cookie dla zalogowanego użytkownika i wysyłamy do przeglądarki. Następnie gdy użytkownik będzie chciał pobrać dane z naszej aplikacji, będzie musiał uwierzytelnić się tym cookie. 

Passport pomaga nam w tym całym flow przy przekierowaniu użytkownika do google, odczytanie danych wysłanych z google, przy tworzeniu cookie i odczytywaniu cookie. 

## Auth Routes
Good practice - trzymanie wszystkich auth routes w jednym folderze. W każdym pliku importujemy z express "Router" do którego przyczepiamy nasze Auth Routes:
``` javascript
const router = require('express').Router();
```
Przykładowy route. Ponieważ chcemy mieć zawsze ścieżkę `website/auth/google`,`website/auth/facebook`, czyli zawsze mamy `auth`, nie musimy tego dodawać w route poniżej (który jest w innym pliku niż główna aplikacja express), dodamy to później w głównym pliku z aplikacją. 
``` javascript
const router = require('express').Router();

// auth with google+
router.get('/google', (req, res) => {
    // handle with passport
    res.send('logging in with Google');
});

module.exports = router;
```
Ostatnia linijka kodu exportuje nasze routes, więc możemy zaimportować je do głównej aplikacji express:
``` javascript
const authRoutes = require('./routes/auth-routes');
// set up routes
app.use('/auth', authRoutes);    // teraz zawsze przed routes 'authRoutes' będzie potrzebne 'auth'
```

## Passport Setup
Instalujemy najpierw core Passporta a następnie tzw. strategies - czyli różni dostawcy autoryzacji - np. google, facebook. 
``` 
npm install passport passport-google-oauth20
```
zainstaluje nam Passport oraz strategies, używającą Loguj z Google. Dobra praktyka, żeby stworzyć folder config i tam plik konfiguracyjny dla passport, np. passport-setup.js. Boilerplate dla google strategy w pliku passport-setup.js:
``` javascript
const passport = require('passport');
const GoogleStrategy = require('passport-google-oauth20').Strategy;

passport.use(
    new GoogleStrategy({
        // options for google strategy
    }, () => {
        // passport callback function
    })
);
```
**Options for google strategy:**

Używamy Google+ API, żeby w ten sposób autentykować użytkowników. Ppotrzebujemy więc klucza API dostępnego z google developers console - http://console.developer.google.com. Tworzymy nowy projekt i tam wybieramy enable API, wyszukujemy Google+ API i klikamy Enable. Klikamy Create Credentails i w pytaniu "Where will you be calling the API from" wybieramy Web Server, następnie "User Data" i Create. Nadajemy nazwę dla naszego clienta i w polu Authorized JavaScript origins wpisujemy http://localhost:3000, bo pracujemy na dev wersji. W Authorized redirect URIs, wpisujemy http://localhost:3000/cokolwiek. Później to pozmieniamy wszystko.  Gdy zrobimy już to wszystko dostaniemy client ID oraz CLient Secret - potrzebne Passportowi. Nasze opcje dla googel strategies wyglądają wtedy następująco:
``` javascript
{
 // options for google strategy
   clientID: /* add your client ID here */,
   clientSecret: /* add your client secret here */
 }
```
**Securing Keys**

Ponieważ nie chcemy umieszczać w kodzie, który idzie np. do GitHuba naszych kluczy, haseł, itp, lepiej je podawać je w inny sposób. Możemy te loginy, hasła umieścić w innym pliku i nie commitować go do GitHub a w pliku który potrzebuje tych danych, importujemy go.
``` javascript 
// add this file to .gitignore
module.exports = {
  google: {
      clientID: 'enter your client id here',
      clientSecret: 'enter your client secret here'
  }
};
```
## Redirect URI and authentication 
`Authorized redirect URIs` w Google+ API to path w naszej aplikacji, do której zostanie przeniesiony użytkownik, gdy się zaloguje, np. `http://localhost:3000/auth/google/redirect`. Tą wartość wpisujemy na stronie Google+ API. Ten adres musimy też wpisać w `options for the google strategy` - czyli tam gdzie podaliśmy klucze API jako callbackURL:
``` javascript 
{
 // options for google strategy
  clientID: keys.google.clientID,
  clientSecret: keys.google.clientSecret,
  callbackURL: '/auth/google/redirect'
    }
```
Teraz możemy dodać "prawdziwą" autentykację dla naszego flow. W pliku, w którym mamy Auth Routes, w ten sposób wywołujemy passport:
``` javascript
const router = require('express').Router();
const passport = require('passport');

// auth with google+
router.get('/google', passport.authenticate('google', {
    scope: ['profile']    // tutaj mówimy, do jakich informacji użytkownika z Google chcemy mieć dostęp
}));

// callback route for google to redirect to
router.get('/google/redirect', (req, res) => {
    res.send('you reached the redirect URI');
});

module.exports = router;
```
Aby nam to zadziałało musimy w głównym programie zaimportować zarówno plik z Auth Routes (wspomniane o tym wcześniej) oraz plik z konfiguracją Passport. Tak będzie wyglądał początek naszego głównego pliku app.js:
``` javascript
const express = require('express');
const authRoutes = require('./routes/auth-routes');
const passportSetup = require('./config/passport-setup');
```
Gdy teraz przejdziemy pod localhost:3000/google, zostaniemy przekierowani do strony logowania google. Gdy się tam zalogujemy, zostaniemy automatycznie przekierowani pod callbackURI (podawany na stronie Google+ API oraz  opcjach dla google strategy: '/google/redirect'), więc musimy ten path mieć stworzony - dwa bloczki kodu wyżej jest ten path zadeklarowany.

Po autoryzacji nie otrzymujemy od razu informacji o użytkowniku (o jego profilu google), tylko kod, dzięki któremu mamy dostęp do tych informacji. Kod ten pojawia się w pasku adresu, zaraz za adresem URI przekierowania. Passport potrafi użyć tego kodu, żeby pobrać wymagane informacje. Dodajemy ten middleware w path dla `/google/redirect`: 
```javascript
// callback route for google to redirect to
// hand control to passport to use code to grab profile info
router.get('/google/redirect', passport.authenticate('google'), (req, res) => {
    res.send('you reached the redirect URI');
});
```
Dzięki temu Passport wymieni kod na informacje na temat profilu użytkownika. Gdy te informacje otrzymamy od google, zostaje odpalony passport callback function, zadeklarowany w pliku z ustawieniami passporta, gdy wybieramy Google Strategy  

## Passport callback function
Passport callback function zostanie wykonane w momencie, gdy otrzymamy z Google informacje o użytkowniku. W drugiej kolejności wykona się to, co jest podane jako callback function w path dla `/google/redirect`, czyli np. `res.send()`.
Passport Callback Function przybiera kilka argumentów (tutaj: accessToken, refreshToken, profile, done) i może wyglądać następująco: 
``` javascript
passport.use(
    new GoogleStrategy({
        // options for google strategy
        clientID: keys.google.clientID,
        clientSecret: keys.google.clientSecret,
        callbackURL: '/auth/google/redirect'
    }, (accessToken, refreshToken, profile, done) => {
        // passport callback function
        console.log('passport callback function fired:');
        console.log(profile);
    })
);
```
Powyższa Passport callback Function pokaże nam w terminalu obiekt zawierający informacje o profilu użytkownika. `done` jest funkcją. którą wywołujemy, gdy skończymy nasz callback, wtedy program wykonana to co jest w path handling (np. `res.send()`). Wywołujemy `done` np. po zapisaniu użytkownika do naszej bazy danych - np. MongoDB.

## MongoDB database
Importujemy mongoose w głównym pliku app.js. Tam robimy connect do MongoDB.
``` javascript
// connect to mongodb
mongoose.connect(keys.mongodb.dbURI, () => {
    console.log('connected to mongodb');
});
```
**User Model**

User Model - represents our collection in MongoDB. User model represents the collection of user records inside our database. We use user model to ret records from collection. Represents the collection of 'User' records.

User Schema - describe data structure of particular record in that model.

Prosty User model:
``` javascript 
const mongoose = require('mongoose');
const Schema = mongoose.Schema;

const userSchema = new Schema({
    username: String,
    googleId: String
});

const User = mongoose.model('user', userSchema);  // this 'User' model is gonna represents 'users' collection within database

module.exports = User;
```

**Saving User to MongoDB**

Wykonujemy to w Passport Callback Function znajdującym się w ustawieniach Passport'a. Importujemy tam poprzednio stworzony model MongoDB. Przykładowe zapisanie użytkownika do bazy danych w Passport Callback Function:
``` javascript
(accessToken, refreshToken, profile, done) => {
        // passport callback function
        new User({
            googleId: profile.id,
            username: profile.displayName
        }).save().then((newUser) => {
            console.log('new user created: ', newUser);
        });
    }
```
**Retrive Users from Database**

Żeby zapobiec dublowaniu się rekordów w bazie danych za każdym razem, gdy ktoś się zaloguje, powinniśmy sprawdzać, czy użytkownik z danym GoogleID już istnieje. Jeżeli istnieje, to nie twórz nowego rekordu w MongoDB.

``` javascript
(accessToken, refreshToken, profile, done) => {
        // check if user already exists in our own db
        User.findOne({googleId: profile.id}).then((currentUser) => {
            if(currentUser){
                // already have this user
                console.log('user is: ', currentUser);
                // do something
            } else {
                // if not, create user in our db
                new User({
                    googleId: profile.id,
                    username: profile.displayName
                }).save().then((newUser) => {
                    console.log('created new user: ', newUser);
                    // do something
                });
            }
        });
```

**Serializing/Deserializing Users**
Pobranie części informacji o użytkowniku i umieszczenie ich w cookie. Potrzebujemy tylko jednej, charakterystycznej danej na temat naszego użytkownika - najlepiej wziąć __id stworzone przez MongoDB podczas zapisywania użytkownika w bazie danych. Funkcja `serialize user` pobierze dla nas tą informację i umieści w cookie. `deserialize` odpowiedzialna za odczyt przychodzącego cookie na serwer z przeglądarki, wyciągnięcie userID i sprawdzenie, czy jest to prawidłowy user. 

Funkcja `serializeUser` umieszczona w pliku z ustawieniami passport'a:
``` javascript
passport.serializeUser((user, done) => {
    done(null, user.id);  // user.id - id z MongoDB
});
```
Gdy dodamy tą funkcję, w callback function musimy wywołać funkcję `done()` z parametrem user - dzięki temu wywoła nam się kolejny krok, czyli serializeUser - umieszczenie informacji o użytkowniku w pliku cookie. Jeżeli jest to użytkownik już zalogowany, wywołujemy `done(null, currentUser)` a jeżeli nowy, wtedy `done(null, newUser)`. Umieszczmy to w callback function dla passporta w miejscu, gdzie sprawdzamy czy mamy nowego czy powracającego użytkownika. 

Funkcja `deserializeUser` umieszczona w pliku z ustawieniami passport'a:
``` javascript
passport.deserializeUser((id, done) => { // mamy tutaj 'id', a nie 'user', ponieważ z przychodzącego cookie wyciągamy tylko informację dotyczącą id użytkownika.
    User.findById(id).then((user) => {
        done(null, user);
    });
});
});
```
**Cookie session**
Do radzenia sobie z cookie session instalujemy moduł npm `cookie-session`. Importujemy to w głównym pliku aplikacji `const cookieSession = require('cookie-session')`. Dzięki temu z serwera wysyłamy id naszego użytkownika w formie zaszyfrowanej, zamiast bezpośrednio wysyłać id. Gdy cookie wraca, odszyfrowujemy za pomocą tego modułu. W pliku app.js:
``` javascript
// set up session cookies
app.use(cookieSession({
    maxAge: 24 * 60 * 60 * 1000,    // = 1 day in ms
    keys: [keys.session.cookieKey]  // ciąg znaków podany przez nas, który szyfruje, deszyfruje id użytkownia
}));
```
W tym miejscu inicjujemy `passport` oraz `cookie-session` jako middleware dla naszej aplikacji.
``` javascript
// initialize passport
app.use(passport.initialize());
app.use(passport.session());
```
Flow wygląda teraz tak:
- sprawdzamy, czy użytkownik jest nowy, czy powracający - logujemy go.
- gdy już to zrobimy i wywołamy `done(xUser)`, wywołana zostaje funkcja `serializeUser` i utworzone zostaje cookie z id użytkownika.
- następnie dzięki `app.use(cookieSession)` ten cookie zostaje zaszyfrowany i wysłąny do przeglądarki. 
- powracający cookie z przeglądarki jest deszyfrowane przez `cookie-session`
- funkcja `deserializeUser` wyciąga id użytkownika i wyszukuje go w naszej bazie danych.

Passport "w tle" dodaje nam możliwość otrzymania informacji na temat naszego zalogowane użytkownika w każdym request przychodzącym do naszych route handlers. Możemy teraz w callback fuction dowolnego route handlera użyć req.user - dzięki temu będziemy mieli informację o użytkowniku, który aktualnie wykonuje zapytanie do naszego serwera. 
``` javascript
router.get('/google/redirect', passport.authenticate('google'), (req, res) => {
    res.send(req.user); // po zalogowaniu, zobaczymy obiekt z informacjami o użytkowniku.
});
```
**Redirecting Users**
Gdy ktoś się zaloguje, bierzemy informacje o zalogowanym użytkowniku i wysyłamy go do jego strony profilowej.
``` javascript
router.get('/google/redirect', passport.authenticate('google'), (req, res) => {
    // res.send(req.user);
    res.redirect('/profile');  // musimy stworzyć ten route handler
});
```
Routes związane z profilem tworzymy w innym pliku niż authRoutes i dołączamy do aplikacji przez `app.use('/profile', profileRoutes)`. Prosty route handler dla strony profilowej - w pliku jest middleware, który sprawdza, czy jesteśmy zalogowani. Jeżeli nie, to przekierowuje nas do strony logowania:
* https://github.com/iamshaunjp/oauth-playlist/blob/lesson-18/routes/profile-routes.js

**Logging users out**
Wylogowanie polega na wyczyszczeniu cookie w przeglądarce. Robimy to w route handlerze opowiedzialnym za wylogowanie (znajdującym się w authRoutes):
``` javascript
// auth logout
router.get('/logout', (req, res) => {
    req.logout();
    res.redirect('/');
});
```



## Links
* http://mlab.com - MongoDB online