Wymagane jest zainstalowanie dockera https://docs.docker.com/engine/install/<br />
Używamy poniższe polecenie<br />
`docker run --name specjalisci -e POSTGRES_PASSWORD=postgres -e POSTGRES_USER=postgres -e POSTGRES_DB=specjalisci -p 5432:5432 -d postgres`

Do edycji danych polecam pgAdmin, ale nie powinien być konieczny https://www.pgadmin.org/download/

Adres bazy: localhost<br />
Port: 5432<br />
Nazwa bazy: specjalisci<br />
Login: postgres<br />
Hasło: postgres<br />

(wg chata gpt) W pliku konfiguracyjnym App.config lub Web.config dodaj wpis konfiguracyjny dla połączenia z bazą danych PostgreSQL:

`<connectionStrings>`<br />
`<add name="MyDbContext" connectionString="Server=localhost;Port=5432;Database=specjalisci;User Id=postgres;Password=postgres;" providerName="Npgsql"/>`<br />
`</connectionStrings>`
