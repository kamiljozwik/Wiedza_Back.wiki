W przypadku SSR zalecana architektura zawiera dwa serwery - jeden dla naszej bussiness logic (autoryzacja, autentykacja, dostęp do bazy danych) a drugi tylko i wyłącznie do renderowania HTML, który jest wysyłany do użytkownika. W zależności od tego czy mamy bardzo skomplikowany backend dla logiki, czy może mamy aplikację Reacta z ogromną ilością komponentów, możemy te serwery hostować w chmurze i skalować wedle potrzeby.

W aplikacji React, działającej na serwerze, który służy do renderowania HTML z komponentów, zamiast używać `ReactDOM.render()`, używamy `ReactDOM.renderToString()`. Dzięki temu nie umieszczmy komponentów w DOM, tylko zwracamy je jako string, zawierający HTML.

Używamy tutaj również webpack+babel, żeby mieć możliwość tłumaczenia JSX na java script (wykład 11 - konfiguracja webpack). Różni on się nieco on konfiguracji webpacka po stronie klienta, który normalnie robimy dla standardowego Reacta.
* https://github.com/StephenGrider/ReactSSRCasts/blob/master/server/webpack.server.js

Webpacka uruchamiamy, dodając skrypt w pliku package.json.