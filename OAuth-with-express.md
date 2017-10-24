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

