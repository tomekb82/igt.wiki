www: https://developers.google.com/oauthplayground/

### Przepływy(Flows)

- **Autorization code** - dla aplikacji webowych, użytkownik nie ma dostępu do danych serwera

- Implicit - nie możemy zagwarantować, że hasło nie wycieknie (aplikacja js, mobilne)

- Resource owner password credentials - uwierzytelnienie użytkownika odbywa się przez logowanie użytkownika w aplikacji, rzadko wykorzystywany - po podaniu login+haslo dostajemy od razu token(bez grantow)

- Client credentials - aplikacja uwierzytelnia sama siebie, beze udziału użytkownika, rzadko wykorzystywany


### Autorization code

- grant: użytkownik + aplikacja + konkretne zasoby

1. Request grant code

2. Exchange grant for token, get token

3. Request resource
