www: https://developers.google.com/oauthplayground/

## Przepływy(Flows)

- **Autorization code** - dla aplikacji webowych, użytkownik nie ma dostępu do danych serwera

- Implicit - nie możemy zagwarantować, że hasło nie wycieknie (aplikacja js, mobilne)

- Resource owner password credentials - uwierzytelnienie użytkownika odbywa się przez logowanie użytkownika w aplikacji, rzadko wykorzystywany - po podaniu login+haslo dostajemy od razu token(bez grantow)

- Client credentials - aplikacja uwierzytelnia sama siebie, beze udziału użytkownika, rzadko wykorzystywany


## Autorization code - flow

- grant: użytkownik + aplikacja + konkretne zasoby

3 kroki: 

#### 1.Request grant code

- komunikacja w przeglądarce między aplikacją kliencką i użytkownikiem

żądanie: client_id, redirect_id, scope(jakie zasoby), state(dla xsrf)

odpowiedź: grant

#### 2. Exchange grant for token, get token

- komunikacja między apliakcją klientem a serwerem autoryzacji

aplikacja uwierzytelnia sama siebie

żądania: code, client_id, redirect_id

odpowiedź(JSON) - access token

#### 3. Request resource

- użycie konkretnych resource'ów

żądania: w polu Authorization przekazujemy access_token


## Implementacja


## Testy

- można użyć Postmana wspierajacego OAuth2


## OpenId Connect

JWT - format do wymiany danych(claims) - stwierdzenia na temat użytkownika (nazwa,uprawnienia), format do wymiany danych

token JWT: base64 z nagłowka

access_token rozszerzony do id_token