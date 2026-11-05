# Arkkitehtuuri — pelihuoneen varausjärjestelmä

Lähteet: [Tilaus.md](Tilaus.md), [Domain.md](Domain.md), [specs/](specs/), [rajapinta.md](rajapinta.md), [asetukset.md](asetukset.md), [ui.md](ui.md), [ADR 0001](adr/0001-tallennuksen-eristys.md), [ADR 0002](adr/0002-kirjautuminen-sahkopostikoodilla.md), [ADR 0003](adr/0003-istunnon-kuljetus-ja-cors.md).

Tämä dokumentti kuvaa backendin (C#) ja frontendin (React). Frontend on erillinen sovellus samassa repossa (`web/`), joka puhuu vain API:n kanssa; se ei kuulu backendin solutioniin. Frontendin rakenne on osiossa [Frontend (React)](#frontend-react) ja sen sisältövaatimukset tiedostossa [ui.md](ui.md). Säännöt viitataan Domain.md:n tunnuksilla (K, V, T, U, P, N).

## Osat

Neljä projektia ja niiden testit. Ei enempää.

| Osa | Saa tehdä |
|-----|-----------|
| **Domain** | Käsitteet, arvot ja ne säännöt, joiden Paikka on Domain.md:ssä "Domain" (ks. alla). Tallennuksen rajapinnat (mitä tarvitaan, ei miten). Kellon rajapinta. Sähköpostin lähetyksen, ilmoitusten lähetyksen ja tiivistyksen rajapinnat. Ei viittauksia mihinkään. |
| **Application** | Use caset: yhden tekemisen kulku ja säännöt, joiden Paikka on "Service". Lasketut näkymät: vapaana nyt, vapaana tänään, kalenteri, etusivun uutiset. Sääntövirhe on paluuarvo. |
| **Infrastructure** | Tallennuksen toteutus (EF Core, SQLite). Kello. Sähköpostin ja ilmoitusten lähetys. Kirjautumiskoodin tiiviste ja satunnaisuus. Asetusten luku. |
| **API** | HTTP sisään ja ulos: reitit, DTO:t, statuskoodit, istunnon tunnistus pyynnöstä. Ei sääntöjä. |

Testiprojektit: `Domain.Tests` (Domain-säännöt ilman mitään muuta), `Application.Tests` (use caset muistitallennuksella ja kiinteällä kellolla), `Api.Tests` (hyväksymiskriteerit HTTP:llä SQLitea vasten).

### Säännöt kerroksittain

Jako noudattaa Domain.md:n Paikka-saraketta. Jos sääntö on molemmissa, Domain tarkistaa sen omilla tiedoillaan ja Application sen osan, joka vaatii muuta dataa.

| Kerros | Säännöt |
|--------|---------|
| **Domain** | K2, K5, K7, K9 (päätteen tulkinta), K10 (istunnon voimassaolo), K14 (muuttumattomuus), U2, U3 (aika ja kirjoittaja), P1, P3, P4, P6 (kentät), P7 (tilasiirtymä), C2, C3 (numeron kelpoisuus), C4, V2, V3, V6, V8, V11, V12, V13, V14, T1, T4 |
| **Application** | K1, K3, K4, K6, K8, K9 (SuperAdmin-asetus), K10 (roolin haku), K11, K12, K13, K14 (kirjaus), K15, V1, V4, V5, V7, V9, V10, T2, T3, T5, U1, U3, U4, P2, P5, P6 (muut ehdot), P7 (oikeus), C1, C3 (uniikkius), C5, C6, N1, N2, N3 |

## Teknologiat

Perus C#-backend. Ei muita kirjastoja kuin nämä; uusi riippuvuus on pysähtymisen paikka (`AGENTS.md`).

| Tarve | Valinta | Miksi juuri tämä |
|-------|---------|------------------|
| Alusta | .NET 10 (LTS), C# 14, `global.json` kiinnittää SDK:n `10.0.x` | Yksi versio koko solutionille; agentti ei valitse. |
| Web | ASP.NET Core Web API, controllerit, `Microsoft.AspNetCore.OpenApi` | Kiellot puhuvat controllerista; OpenAPI on mukana ilman lisäpakettia. |
| Tallennus | EF Core 10 + SQLite, migraatiot koodissa (`dotnet ef migrations`) | Yksi tiedosto, ei palvelinta; ks. [ADR 0001](adr/0001-tallennuksen-eristys.md). Toisen kampuksen tallennus katsotaan ensi vuonna, ja vaihto koskee vain Infrastructurea. |
| Testit | xUnit, `Microsoft.AspNetCore.Mvc.Testing` (`WebApplicationFactory`) API-testeihin | Ei mock-kirjastoa: fake-toteutukset kirjoitetaan käsin `Application.Tests`-projektiin. |
| Aika | `DateTimeOffset` hetkille (UTC), `TimeOnly` aukioloajoille, `TimeSpan` kestoille, `DateOnly` päiville; `IClock` Domainissa | Aukioloajat tulkitaan kampuksen aikavyöhykkeessä ([asetukset.md](asetukset.md)). Kesäaika ei siirrä tallennettuja varauksia. |
| Tunnisteet | `Guid` entiteeteille; pelipisteellä lisäksi kampuksella uniikki `int`-numero (`PelipisteenNumero`) | Domain.md: numero näytetään varauksessa ja API käyttää sitä; se ei ole surrogaatti. |
| Tiiviste | `SHA-256` + suola konfiguraatiosta kirjautumiskoodille; `RandomNumberGenerator` koodille (6 numeroa) ja istuntotunnisteelle (32 tavua, base64url) | Koodi on lyhytikäinen (10 min); raskaampaa KDF:ää ei tarvita ([005](specs/005-sahkopostikoodi-kirjautuminen.md), K11). |
| Konfiguraatio | `appsettings.json` + `appsettings.Development.json`; salaisuudet `dotnet user-secrets` | Asetukset ([asetukset.md](asetukset.md)), SuperAdmin-sähköpostit ja SMTP ovat konfiguraatiota, eivät koodia. |
| Lokitus | `Microsoft.Extensions.Logging`, konsoli | Ei Serilogia tänään. Lokiin ei koodia, tiivistettä eikä sähköpostia (kielto 8). |

Projektiasetukset `Directory.Build.props`:ssa kaikille: `Nullable` päällä, `ImplicitUsings` päällä, `TreatWarningsAsErrors` päällä, `GenerateDocumentationFile` päällä (jotta puuttuva XML-kommentti on virhe), `LangVersion` 14.

## Kansiorakenne

```
Pelihuone.sln
global.json
Directory.Build.props
.editorconfig
.gitignore
AGENTS.md
docs/            specs/
web/             (React-frontend, ks. osio Frontend)
src/
  Pelihuone.Domain/
    Campuses/     Campus.cs  GameStation.cs  StationType.cs  OpeningHours.cs  BookingPolicy.cs
    Bookings/     Booking.cs  BookingStatus.cs  CancellationReason.cs  TimeSlot.cs
    Events/       RoomEvent.cs
    Users/        User.cs  Role.cs  Email.cs  LoginCode.cs  Session.cs  RoleChange.cs
    Catalog/      Game.cs  Wish.cs  WishCategory.cs  WishStatus.cs  NewsItem.cs
    Notifications/ Notification.cs  NotificationType.cs
    Shared/       Result.cs  RuleViolation.cs  IClock.cs
    Ports/        IBookingRepository.cs  ICampusRepository.cs  IEventRepository.cs  IUserRepository.cs
                  ISessionRepository.cs  ILoginCodeRepository.cs  IRoleChangeRepository.cs
                  IGameRepository.cs  IWishRepository.cs  INewsRepository.cs  INotificationRepository.cs
                  ISystemSettings.cs  IEmailSender.cs  INotificationSender.cs  ICodeHasher.cs  IUnitOfWork.cs
  Pelihuone.Application/
    Bookings/     BookStation.cs  CancelBooking.cs  CheckInToBooking.cs  ListMyBookings.cs
    Availability/ GetAvailabilityNow.cs  GetAvailabilityForDay.cs  GetCalendar.cs
    Events/       OrganizeEvent.cs
    Auth/         RequestLoginCode.cs  VerifyLoginCode.cs  Logout.cs  GetCurrentUser.cs  GetPublicSettings.cs
    Access/       GrantAdminRole.cs  RevokeAdminRole.cs  ListUsers.cs  ListRoleChanges.cs
    Campuses/     ListCampuses.cs  CreateCampus.cs  UpdateCampus.cs  AddStation.cs  RemoveStation.cs
    News/         PublishNews.cs  EditNews.cs  DeleteNews.cs  ListNews.cs  GetNews.cs
    Games/        AddGame.cs  RemoveGame.cs  AttachGameToStation.cs  DetachGameFromStation.cs  ListGames.cs
                  MakeWish.cs  ListMyWishes.cs  ListWishes.cs  HandleWish.cs
    Shared/       ICurrentUser.cs  Page.cs
  Pelihuone.Infrastructure/
    Persistence/  PelihuoneDbContext.cs  Migrations/  Repositories/  EfUnitOfWork.cs
    Time/         SystemClock.cs
    Auth/         Sha256CodeHasher.cs  SmtpEmailSender.cs
    Notifications/ EmailNotificationSender.cs
    Settings/     ConfigurationSystemSettings.cs
  Pelihuone.Api/
    Controllers/  BookingsController.cs  AvailabilityController.cs  EventsController.cs  AuthController.cs
                  AdminController.cs  NewsController.cs  GamesController.cs  WishesController.cs  CampusesController.cs
    Contracts/    (pyyntö- ja vastaus-DTO:t reiteittäin, rajapinta.md:n kentät)
    Auth/         SessionAuthenticationHandler.cs
    Errors/       RuleViolationMapper.cs   (koodi → statuskoodi + viesti)
    Program.cs    appsettings.json
tests/
  Pelihuone.Domain.Tests/        (yksi tiedosto per entiteetti tai arvo)
  Pelihuone.Application.Tests/   Fakes/ (InMemory*Repository, FixedClock, RecordingEmailSender, RecordingNotificationSender) + yksi tiedosto per use case
  Pelihuone.Api.Tests/           (yksi tiedosto per spec: Spec001VaraaPelipisteTests.cs … Spec009KalenteriTests.cs)
```

Alikansio on vain ryhmittely; namespace seuraa kansiota (`Pelihuone.Domain.Bookings`). Uusi kansio tai projekti on pysähtymisen paikka.

## Suunta

Riippuvuudet osoittavat sisäänpäin. Kieltoina:

- Domain ei viittaa mihinkään projektiin eikä tietokanta-, HTTP- tai sähköpostikirjastoon.
- Application viittaa vain Domainiin.
- Infrastructure viittaa Domainiin ja Applicationiin, ei API:in.
- API viittaa Applicationiin ja kokoaa Infrastructuren composition rootissa (`Program.cs`). API ei viittaa Domainin tyyppeihin vastauksissaan.

```mermaid
flowchart LR
    API["Pelihuone.Api<br/>controllerit, DTO:t, koodit"] --> APP["Pelihuone.Application<br/>use caset, Service-säännöt"]
    APP --> DOM["Pelihuone.Domain<br/>käsitteet, Domain-säännöt, portit"]
    INF["Pelihuone.Infrastructure<br/>EF Core, SQLite, kello, SMTP"] --> APP
    INF --> DOM
    API -. "composition root" .-> INF
```

Kääntäjä valvoo: väärä projektiviittaus ei käänny.

## Konventiot

- **Perusta:** Microsoftin C#-koodauskäytännöt ja .NET-nimeämisohjeet (PascalCase tyypeille, metodeille ja julkisille jäsenille; camelCase parametreille ja paikallisille muuttujille; `_camelCase` yksityisille kentille; `I`-etuliite rajapinnoille; `Async`-pääte asynkronisille metodeille). Yksi tyyppi per tiedosto, tiedoston nimi on tyypin nimi.
- **Ei `var`-avainsanaa.** Tyyppi kirjoitetaan aina näkyviin: `Booking booking = ...`, `IReadOnlyList<Booking> active = ...`. `.editorconfig` pakottaa tämän (`csharp_style_var_* = false:error`).
- **Kommentit:** jokaisella luokalla, rajapinnalla, enumilla ja metodilla on XML-dokumentaatiokommentti (`/// <summary>`), joka kertoo suomeksi, mitä se tekee ja minkä Domain.md:n säännön tai specin kriteerin se toteuttaa (`/// Toteuttaa säännön V6: peru vain ennen alkua.`). Metodin parametrit ja paluuarvo dokumentoidaan (`<param>`, `<returns>`). Rivikommentteja (`//`) käytetään, kun rivi ei selitä itseään: miksi tarkistus on tässä järjestyksessä, mikä kriteeri rivin kattaa. Puuttuva XML-kommentti julkisesta jäsenestä on varoitus (`CS1591`), ja varoitukset ovat virheitä.
- **Kieli:** tunnisteet koodissa englanniksi Domain.md:n Koodissa-sarakkeesta. Reitit, virheviestit, kommentit, testien kuvaukset ja commit-viestit suomeksi asiakkaan sanoin.
- **Use case** on luokka `<Verbi><Kohde>` (`BookStation`, `CancelBooking`, `OrganizeEvent`) ja sillä on yksi metodi `Execute(<Verbi><Kohde>Command, CancellationToken)`. Pyyntö on `record`-tyyppi `...Command` tai `...Query`, vastaus `Result<T>`.
- **Result:** `Result<T>` on joko arvo tai `RuleViolation(Code, Message, Details)`. `Code` on [rajapinta.md](rajapinta.md):n virhekoodi (`STATION_BOOKED`), `Message` asiakkaan sanoin, `Details` sanakirja (esim. vapaat ajat). Poikkeus heitetään vain, kun jokin on rikki, ei kun sääntö hylkää.
- **Arvot** ovat `readonly record struct` tai `sealed record`, luodaan tehdasmetodilla `Create(...)`, joka palauttaa `Result<T>`. Virheellistä arvoa ei voi luoda (`Email`, `TimeSlot`, `OpeningHours`).
- **Entiteetit** ovat `sealed class`, kentät `private set`, muutokset vain metodeilla, jotka palauttavat `Result` (`booking.Cancel(now)`). Ei julkisia settereitä, ei parametritonta julkista konstruktoria (EF saa `private`-konstruktorin).
- **Nyt-hetki ja asetukset** annetaan metodille parametrina (`now`, `policy`), ei luokan kenttänä.
- **Tilat** ovat `enum` (`BookingStatus.Active`, `CheckedIn`, `Cancelled`). `CheckedIn` on Domain.md:n *Käytetty*. Laskettu tila *Käyttämättä* (`NoShow`) on metodi (`booking.StatusAt(now)`), ei enum-arvo tietokannassa.
- **Portit** (rajapinnat) ovat Domainin `Ports/`-kansiossa, nimi `I<Kohde>Repository`; metodit kertovat tarpeen (`FindActiveForStation(stationId, slot)`), eivät kyselyä. `IUnitOfWork.CommitAsync()` päättää yksikön; use case kutsuu sitä kerran.
- **Testien nimet** `Metodi_Tilanne_Lopputulos` suomeksi: `Varaa_PaallekkainenVali_HylkaaPisteVarattu`. Jokainen testi viittaa kommentissa specin kriteeriin: `// spec 001 H1`. API-testit ajavat kriteerit samassa järjestyksessä kuin spec (A1, A2, …, H1, H2, …).
- **DTO:t** ovat `record`-tyyppejä `Contracts/`-kansiossa, nimi `<Reitti>Request` / `<Reitti>Response`. Domain-tyyppiä ei palauteta eikä oteta vastaan.
- **Muotoilu:** `dotnet format` ennen committia; `.editorconfig` repon juuressa (4 välilyöntiä, ei `var`, file-scoped namespace, aaltosulkeet aina myös yksirivisissä `if`-lauseissa, `this.`-etuliitettä ei käytetä, `using`-rivit tiedoston alussa aakkosjärjestyksessä).

## Kiellot

1. Älä tarkista Service-sääntöjä (päällekkäisyys V1, V4, V5, tapahtuma V7 ja T5, oikeudet K3, K4, K15, U1, P5) controllerissa. Niillä on Paikka Domain.md:ssä, ja se on use case.
2. Älä tarkista aikavälin muotoa, kestoa, aukioloaikaa, peruutusaikaa tai sisäänkirjausikkunaa use casessa tai controllerissa (V2, V3, V6, V11, V12, V14). Ne ovat Aikavälin, Varauksen ja Kampuksen omaa dataa.
3. Älä vie EF Corea, SQLiten nimeä tai `DbContext`iä Domainiin tai Applicationiin.
4. Älä anna API:n ohittaa use casea ja kutsua tallennusta suoraan.
5. Älä kutsu järjestelmän kelloa (`DateTime.Now`, `DateTimeOffset.UtcNow`) Domainissa tai Applicationissa. Nyt-hetki tulee `IClock`-rajapinnan kautta, jonka toteutus on Infrastructuressa. Testissä kello on kiinteä ja siirrettävä.
6. Älä tallenna saatavuutta ("vapaana"), kalenteria tai rauennut-tilaa. Ne lasketaan joka kysymyksellä (Domain.md, Johdetut näkymät). Rauennut varaus on tietokannassa `Active`; `StatusAt(now)` kertoo totuuden. Älä tallenna kestoa erikseen (`TimeSlot.Duration`).
7. Älä aja taustaprosessia, ajastinta tai `BackgroundService`-palvelua raukeamiselle, kirjautumiskoodien vanhenemiselle tai istuntojen vanhenemiselle. Kaikki lasketaan `now`-parametrista.
8. Älä tallenna kirjautumiskoodia selväkielisenä. Vain tiiviste (K11). Älä palauta koodia, tiivistettä tai muiden käyttäjien sähköpostiosoitteita missään vastauksessa tai lokissa. Kehitystilassa koodi saa kirjoittaa konsoliin, tuotannossa ei ([asetukset.md](asetukset.md)).
9. Älä kirjoita asetusten lukuja koodiin: 30 min, 4 h, 14 päivää, 10 min ja 15 min (sisäänkirjaus), 10 min (koodi), 5 yritystä, 60 s, 5 pyyntöä tunnissa, 30 päivää, 31 päivää, 5 uutista, 100 ja 5000 merkkiä, 5 toivepyyntöä, aukioloajat. Ne luetaan `ISystemSettings`-rajapinnasta ja kampukselta, ja ne annetaan säännöille parametrina. Oletusarvot ovat vain `appsettings.json`:ssa ja testien kiinteistöissä.
10. Älä nimeä tapahtumaa `Event`iksi. Se on `RoomEvent` (Domain.md, Sanasto), jotta se ei sekoitu .NET:n `event`-käsitteeseen.
11. Älä päätä auki olevia kysymyksiä itse. Domain.md:n Avoimet kysymykset ja speksien oletukset, joiden tila on "Odottaa asiakkaan vahvistusta", toteutetaan oletusarvoilla asetuksina. Jos arvo puuttuu asetuksista kokonaan, pysähdy ja kysy.
12. Älä lähetä sähköpostia tai ilmoitusta Domainista tai controllerista. Kirjautumiskoodi lähtee `IEmailSender`-rajapinnan kautta (005), ilmoitukset (T2, T3) `INotificationSender`-rajapinnan kautta use casesta, ja ne tallennetaan `Notification`-entiteettinä. Ilmoitusten kanava on auki ([asetukset.md](asetukset.md)).
13. Älä lisää NuGet-pakettia, jota Teknologiat-taulukko ei nimeä. Ei MediatR:ää, AutoMapperia, FluentValidationia, Serilogia, Moqia.
14. Älä lue roolia istunnon tunnisteesta tai tokenista. Rooli luetaan käyttäjätiedoista jokaisella pyynnöllä, jotta roolin muutos tulee voimaan heti (K10).

## Elinkaari

Muistissa pidetty tallennus (testit) elää prosessin ajan, koska varaukset eivät saa nollautua pyyntöjen välillä. Tietokantaan kytketty tallennus (`DbContext`) elää yhden pyynnön ajan (scoped), koska yhteys on kallis ja pyynnöt eivät saa jakaa toistensa tilaa. Ne eivät ole sama asia: ensimmäinen *on* tila, toinen *avaa yhteyden* tilaan.

Kello, asetukset, tiiviste ja ilmoituslähetys ovat yksi koko prosessille (singleton), koska niillä ei ole pyyntökohtaista tilaa. Testissä kellon tilalla on kiinteä kello, jota testi siirtää. Use caset ovat scoped, koska ne saavat scoped-tallennuksen.

**Kilpailutilanteet.** Päällekkäisyystarkistus ja tallennus tehdään samassa yksikössä (`IUnitOfWork`, SQLiten transaktio), jotta kaksi samanaikaista pyyntöä eivät molemmat onnistu. Tietokannassa on lisäksi varmistuksena uniikki-indeksit, jotka eivät korvaa sääntöjä vaan vartioivat niitä (ADR 0001). Epäonnistunut tallennus muutetaan samaksi sääntövirheeksi kuin normaali hylkäys.

| Sääntö | Tietokannan suoja |
|--------|-------------------|
| K1 | Sähköposti uniikki (normalisoituna) |
| K6 | Yksi voimassa oleva koodi per sähköposti |
| K13 | Käyttäjällä yksi rooli, rooliasetus ehdollinen vanhaan rooliin |
| V1 | Uniikki (pelipiste, alku) voimassa oleville varauksille |
| T5 | Uniikki (kampus, alku) tapahtumille |
| P2 | Uniikki (nimi pienaakkosin, alusta) peleille |
| P7 | Pyynnön tila päivitetään vain, jos se on yhä Avoin |

## Varauksen tilat ja varaa-use casen kulku

```mermaid
stateDiagram-v2
    [*] --> Active : Varaa (V1–V5, V7, V8, V14, V2, V3)
    Active --> Cancelled : Peru ennen alkua (V6, V9)<br/>syy: varaaja / tapahtuma (T2)
    Active --> CheckedIn : Sisäänkirjaus ikkunassa (V10, V11, V12)
    Active --> NoShow : laskettu, now > alku + 15 min (V13)
    CheckedIn --> Cancelled : tapahtuma peruu (T2)
    note right of NoShow : ei tallenneta
```

Tietokantaan kirjoitetaan vain `Active`, `CheckedIn` ja `Cancelled`. `NoShow` (*Käyttämättä*) on `booking.StatusAt(now)`-metodin tulos. Varaus, jonka aika on kulunut loppuun, jää tietokantaan sellaisenaan; sille ei ole omaa tilaa.

```mermaid
sequenceDiagram
    participant C as BookingsController
    participant U as BookStation (use case)
    participant R as Campus / GameStation / Booking (Domain)
    participant P as Portit (repositoriot, IClock, ISystemSettings)
    participant DB as SQLite

    C->>U: Execute(BookStationCommand)
    U->>P: clock.Now(), settings, FindStation(numero)
    U->>R: TimeSlot.Create (V3), campus.IsOpen (V2), Booking.Create (V8, V14)
    R-->>U: Result
    U->>P: FindActiveForStation, FindEventsOverlapping, FindUserBookings
    U->>U: V1 piste vapaa, V4 ei oma päällekkäisyys, V5 ei ketjutusta, V7 ei tapahtumaa
    alt sääntö hylkää
        U-->>C: Result.Fail(RuleViolation)
        C-->>C: RuleViolationMapper → 409 / 422 + koodi + viesti
    else kaikki läpi
        U->>P: bookings.Add(booking), unitOfWork.Commit()
        P->>DB: INSERT (transaktio)
        U-->>C: Result.Ok(booking)
        C-->>C: BookingResponse (rajapinta.md:n kentät)
    end
```

## Testit

Kolme tasoa, kolme projektia. Jokaisella säännöllä on testi tasolla, joka vastaa sen Paikkaa Domain.md:ssä. Jokaisella specin hyväksymiskriteerillä (A ja H) on testi vähintään yhdellä tasolla, ja API-testit ajavat kaikki.

| Taso | Projekti | Mitä todistaa | Mitä ei saa olla |
|------|----------|---------------|------------------|
| **Domain-testit** | `Pelihuone.Domain.Tests` | Domain-säännöt: arvo ei synny virheellisenä (`TimeSlot.Create` 14.10 → hylkäys, `Email.Create` `xamk.fi@gmail.com` → hylkäys), entiteetin metodi hylkää (`booking.Cancel` alun jälkeen → `RuleViolation`), laskettu tila (`StatusAt(now)`), koodin vanheneminen ja yritykset. Yksi testiluokka per entiteetti tai arvo. | Ei tallennusta, ei fakeja, ei web-palvelinta, ei `Task`-koodia. Vain `new` ja parametrina annettu `now`. |
| **Use case -testit** | `Pelihuone.Application.Tests` | Service-säännöt ja lasketut näkymät: päällekkäisyys, ketjutus, tapahtuma ja sen peruttavat varaukset, roolit ja oikeudet, vapaana nyt ja tänään, kalenteri. Fake-tallennus (`InMemoryBookingRepository`), `FixedClock`, `RecordingEmailSender`, `RecordingNotificationSender`. Yksi testiluokka per use case. | Ei EF:ää, ei SQLitea, ei HTTP:tä. Fake on lista, ei mock-kirjasto. |
| **API-testit** | `Pelihuone.Api.Tests` | Specin kriteerit sellaisenaan HTTP:llä `WebApplicationFactory`-isännällä ja SQLitella tilapäistiedostossa: statuskoodi, virhekoodi, vastauksen kentät ([rajapinta.md](rajapinta.md)). Yksi testiluokka per spec, testit kriteerien järjestyksessä. | Ei yksikkötestejä controllerille erikseen; kriteeri on testi. Ei oikeaa SMTP:tä. |

Pakolliset testit tasoittain:

- **Jokaiselle säännölle vähintään yksi hylkäystesti** (sääntö hylkää) ja yksi läpimenotesti. Speksin hylkäystaulukon "Sääntö"-sarake kertoo, mitä sääntöä rivi todistaa.
- **Jokaiselle [rajapinta.md](rajapinta.md):n statuskoodille** (400, 401, 403, 404, 409, 422, 429, 503) API-testi, joka tuottaa sen ainakin kerran, ja jokaiselle virhekoodille vähintään yksi testi.
- **Rinnakkaisuustestit:** kaksi samanaikaista pyyntöä samasta lähtötilasta tuottaa yhden onnistuneen. Kattaa speksit 001 H20 (varaus), 002 H14 (tapahtuma), 004 H9 (tili), 005 H14 (koodi), 006 H12 (rooli), 007 H11, 008 H16 ja H18. Use case -tasolla muistitallennuksella ja API-tasolla SQLitea vasten.
- **Tietosuojatesti** API-tasolla: jokaisen vastauksen runko tarkistetaan säännöllisellä lausekkeella, ettei siinä ole muiden käyttäjien sähköpostia, 6-numeroista koodia eikä tiivistettä (speksit 009 A8 ja H6, 005 A11, [rajapinta.md](rajapinta.md): tietoja, joita API ei koskaan palauta).
- **Kellotesti** Domain-tasolla: sama varaus, kello siirretään alun yli, `Cancel` hylkää (001 H10). Todistaa, että kelloa ei lueta koneesta. Samoin sisäänkirjausikkuna (003 A2, H1, H2) ja koodin 10 min (005 A4, H5).
- **Arkkitehtuuritesti** `Domain.Tests`:ssä: `typeof(Booking).Assembly.GetReferencedAssemblies()` ei sisällä `Microsoft.EntityFrameworkCore`-, `Microsoft.AspNetCore`- eikä `Pelihuone.Application`-viittausta (kiellot 3 ja 4). Samoin Application ei viittaa Infrastructureen.
- **Asetustesti** use case -tasolla: sama pyyntö (kesto 3 h) onnistuu enimmäiskestolla 4 h ja hylätään enimmäiskestolla 2 h ilman koodimuutosta (kielto 9, 001 H5 ja H6).
- **Roolitesti** use case -tasolla: rooli luetaan käyttäjätiedoista, ei istunnosta. Roolin muutos vaikuttaa seuraavaan pyyntöön samalla istunnolla (005 A8, kielto 14).

Mitä ei testata: getterit ja setterit, DTO:n kenttien kopiointi erikseen (API-testi kattaa), EF:n toimivuus sinänsä, SMTP-yhteys.

Komennot ja mitä niiden pitää tulostaa:

```
dotnet build                                          →  Build succeeded. 0 Warning(s) 0 Error(s)
dotnet test tests/Pelihuone.Domain.Tests              →  Passed! kesto alle 2 s, ei web-palvelinta eikä tietokantaa
dotnet test                                           →  Passed! kaikki kolme projektia
dotnet test --filter "FullyQualifiedName~Spec001"     →  spec 001:n kriteerit järjestyksessä A1…, H1…
```

Hyväksymiskriteerien ajaminen HTTP:llä ihmisen toimesta tehdään samoilla pyynnöillä, jotka `Api.Tests` lähettää; testiprojekti on siis myös ajettava dokumentti.

## Frontend (React)

Frontend on yksi sovellus kansiossa `web/`. Sisältö (sivut, kielet, ulkoasu, tilat) on [ui.md](ui.md):ssä; tässä osiossa on vain rakenne, riippuvuudet, kiellot ja testit. Sovellus ei sisällä liiketoimintasääntöjä: palvelin on aina viimeinen sana (Domain.md, UI-merkintä). Frontend näyttää, mitä API palauttaa, ja lähettää, mitä käyttäjä syöttää.

### Teknologiat

Ei muita kirjastoja kuin nämä; uusi riippuvuus on pysähtymisen paikka.

| Tarve | Valinta | Miksi juuri tämä |
|-------|---------|------------------|
| Alusta | Vite + React + TypeScript (`strict` päällä), Node LTS kiinnitettynä `.nvmrc`:llä, `npm` | Yksi työkalu ja yksi versio; agentti ei valitse. |
| Reititys | React Router | Sivulista ([ui.md](ui.md)) on reittilista. |
| HTTP | Selaimen `fetch`, ohut `api/client.ts` | Ei Axiosta. Yksi paikka, jossa otsikko, virheet ja kielivalinta käsitellään. |
| Kielet | `react-i18next`, käännökset `src/i18n/fi.json` ja `en.json` | FI/EN ([ui.md](ui.md)). |
| Tyylit | CSS Modules + CSS-muuttujat (`theme/theme.css`) | Ei UI-kirjastoa. Teema (keltainen ja musta) on yhdessä paikassa. |
| Tila | React-tila ja yksi `SessionContext` | Ei Reduxia eikä datavälimuistia. Sivu hakee datansa sivun auetessa. |
| Testit | Vitest + React Testing Library | Ei e2e-kirjastoa (ks. Ei-tavoitteet). |
| Laatu | ESLint ja Prettier (kehitysriippuvuuksina) | `npm run lint` ja `npm run build` virheettä. |

`tsconfig` on `strict`, ja `any` on kielletty (ESLint-sääntö). Kielet, tyylit ja testit eivät saa vaatia muuta kuin tämän taulukon paketit.

### Kansiorakenne

```
web/
  package.json  .nvmrc  vite.config.ts  tsconfig.json  .env.example
  src/
    api/          client.ts  types.ts  bookings.ts  auth.ts  news.ts  games.ts  admin.ts  ...
    auth/         SessionContext.tsx  RequireLogin.tsx  RequireRole.tsx
    i18n/         index.ts  fi.json  en.json
    theme/        theme.css
    components/   (jaetut osat: Button, FormField, ErrorMessage, StationStatus, ...)
    pages/        HomePage.tsx  LoginPage.tsx  AvailabilityPage.tsx  BookPage.tsx  MyBookingsPage.tsx
                  CalendarPage.tsx  GamesPage.tsx  WishPage.tsx  NewsPage.tsx  RulesPage.tsx
                  admin/  EventsPage.tsx  NewsAdminPage.tsx  GamesAdminPage.tsx  WishesAdminPage.tsx  UsersPage.tsx  CampusesAdminPage.tsx
    App.tsx  main.tsx
  tests/          (peilaa src-rakennetta: yksi testitiedosto per sivu tai jaettu komponentti)
```

### Suunta

- `pages/` saa käyttää `components/`, `api/`, `auth/` ja `i18n/`. Muut eivät käytä `pages/`.
- Vain `api/` kutsuu `fetch`iä. Sivu tai komponentti ei kutsu sitä suoraan.
- `api/types.ts` peilaa [rajapinta.md](rajapinta.md):n kenttiä (englanniksi) ja on ainoa paikka, jossa API:n muoto tunnetaan.
- Yksi tyyppi tai komponentti per tiedosto, ja tiedoston nimi on sama kuin nimi.

### Frontendin kiellot

1. Älä toteuta liiketoimintasääntöjä (V1–V14, K, T, U, P, N). Pakollisuus ja muoto saa tarkistaa käyttäjän avuksi, mutta ei koskaan korvaa palvelimen tarkistusta. Hylkäyksen syy tulee API:n virhekoodista.
2. Älä kirjoita tekstiä komponenttiin. Jokainen teksti, validointiviesti ja virheilmoitus on käännösavain (`t("...")`) molemmilla kielillä.
3. Älä kirjoita lukuja koodiin: kestojen rajat, aukioloajat, uutisten määrä, enimmäispituudet. Ne tulevat API:sta (`GET /api/settings`, [asetukset.md](asetukset.md)).
4. Älä laske aikaan perustuvia tiloja selaimen kellolla (voiko varaukseen kirjautua, onko varaus rauennut, voiko varauksen perua). Vastaus kertoo ne palvelimen ajasta lipuilla (`canCancel`, `canCheckIn`, `status`), ja frontend näyttää ne.
5. Älä lue roolia tokenista tai selaimen tallennuksesta. Nykyinen käyttäjä ja rooli haetaan API:sta (`GET /api/me`), ja piilotettu valikkokohta on vain mukavuutta, ei suojaus.
6. Älä käytä `dangerouslySetInnerHTML`:ää. Uutinen ja muu sisältö näytetään tekstinä (U2).
7. Älä näytä palvelimen virheviestiä sellaisenaan. Virhekoodi (`code`) käännetään avaimeksi `errors.<CODE>`, ja puuttuvasta käännöksestä näytetään yleinen virheilmoitus.
8. Älä tallenna kirjautumiskoodia mihinkään (ei tilaan, ei tallennukseen, ei lokiin). Istunnon tunniste on ainoa tallennettava salaisuus ja se on `localStorage`:ssa, jotta 30 päivän istunto säilyy ([ADR 0003](adr/0003-istunnon-kuljetus-ja-cors.md)). Tunnistetta ei kirjata konsoliin.
9. Älä lisää npm-pakettia, jota Teknologiat-taulukko ei nimeä.
10. Älä käytä väriä ainoana tilan ilmaisijana (varattu/vapaa/suljettu) ja älä käytä keltaista tekstinä valkoisella taustalla ([ui.md](ui.md)).

### Frontendin testit

Yksi taso. Testit ajetaan komennolla `npm test` ilman selainta ja ilman backendia: API korvataan käsin kirjoitetulla fake-`api`-moduulilla, ei kirjastolla.

- **Sivutestit:** jokaiselle sivulle tilat lataus, tyhjä, virhe ja onnistunut näkymä ([ui.md](ui.md)). Tapahtumat (klikkaus, lomakkeen lähetys) tehdään Testing Libraryn kautta rooleilla ja teksteillä, ei CSS-luokilla.
- **Roolitestit:** valikko ja admin-sivut näkyvät vain oikealle roolille, ja kirjautumaton ohjataan kirjautumiseen.
- **Käännöstestit:** `fi.json` ja `en.json` sisältävät täsmälleen samat avaimet, ja jokaiselle [rajapinta.md](rajapinta.md):n virhekoodille on käännös `errors.<CODE>` molemmilla kielillä.
- **Lomaketestit:** virhe näkyy kentän vieressä, ja virhekoodi muuttuu käännetyksi viestiksi.
- **Kirjautumistesti:** koodin pyyntö, vahvistus ja uuden käyttäjän nimikenttä (speksi 005).

Mitä ei testata: tyylit ja pikselit, kolmannen osapuolen kirjastojen toimivuus, oikea backend (sen kattaa `Api.Tests`).

```
npm run build   →  virheetön, ei TypeScript-virheitä
npm run lint    →  0 virhettä
npm test        →  Passed
```

### Frontendin valmis

- Jokainen [ui.md](ui.md):n sivu toimii suomeksi ja englanniksi, ja kielen vaihto ei hävitä syötettyä.
- Kirjautumaton näkee etusivun, vapaana olevat pisteet ja kalenterin mutta ei muiden nimiä.
- Kirjautuminen kestää sivun uudelleenlatauksen, ja uloskirjautuminen mitätöi istunnon.
- Hylkäyksestä käyttäjä näkee syyn omalla kielellään, ei teknistä viestiä.
- Ulkoasu on keltainen ja musta, ja teksti täyttää kontrastivaatimuksen.
- `npm run build`, `npm run lint` ja `npm test` menevät läpi.

## Ei-tavoitteet

Koottu speksien ja [Domain.md](Domain.md):n rajauksista. Agentti ei rakenna näitä, vaikka ne tuntuisivat luontevilta:

- Ei end-to-end-testejä selaimella (Playwright, Cypress). Hyväksymiskriteerit ajetaan HTTP:llä `Api.Tests`:illä ja frontend testataan komponenttitasolla.
- Ei backendin solutioniin kuuluvaa käyttöliittymää. Backend tallentaa sisällön ja palauttaa sen, ja frontend on `web/`-kansiossa.
- Ei kulkulätkän käyttöä oven avaamiseen eikä sisäänkirjauksen teknistä toteutusta (painike tai lätkä). Käyttötapaus tuntee vain tapahtuman "käyttäjä kirjautuu varaukseen" (003 O4).
- Ei sanktioita tyhjistä varauksista (003). Rauenneet varaukset jäävät laskettuun tilaan *Käyttämättä*.
- Ei tapahtuman peruutusta, muokkausta tai siirtoa (002 O9), ei toistuvia tapahtumia, ei varauksen muokkausta.
- Ei adminin oikeutta perua toisten varauksia (006 O6, V9).
- Ei CQRS:ää, ei domain-eventtejä, ei MediatR:ää.
- Ei pilveä, ei Dockeria, ei CI:tä.
- Ei kampuksen poistoa eikä kampusten välistä siirtoa. Useita kampuksia tuetaan: SuperAdmin luo ne sovelluksessa ([010](specs/010-kampus-ja-pelipisteet.md)), ja jokainen sääntö kulkee Kampuksen kautta.
- Ei salasanoja, ei OAuthia, ei JWT-kirjastoa: istuntotunniste on satunnainen merkkijono, jonka Infrastructure tallentaa (ADR 0002).
- Ei taustaprosesseja.
- Ei uutisten käännöksiä, kuvia tai ajastettua julkaisua (007), ei pelien kuvauksia tai arvosteluja (008).
- Ei asetusten muokkausta sivustolta (006 O7): asetukset ovat konfiguraatiota.
- Käynnistys ei lisää demodataa. Kampus ja pelipisteet luo SuperAdmin sovelluksessa ([010](specs/010-kampus-ja-pelipisteet.md)). Asetukset ja ensimmäinen SuperAdmin tulevat konfiguraatiosta.

## Valmis

Sanoin, ei skriptinä:

- Toinen varaus samalle pisteelle päällekkäiselle välille hylätään, ja vastaus kertoo syyn asiakkaan sanoin.
- Varaus tapahtuman ajalle hylätään; tapahtuman luonti varausten päälle peruu päällekkäiset varaukset ja ilmoittaa niiden tekijöille.
- Käyttäjä ei saa kahta päällekkäistä varausta eri pisteille, mutta voi varata eri päiville.
- Varausta ei voi perua alun jälkeen, eikä toisen varausta voi perua kukaan.
- Varaukseen voi kirjautua vain aikaikkunassa; kirjaamaton varaus raukeaa ja pelipiste vapautuu ilman taustaprosessia.
- Kirjautuminen onnistuu vain koulun sähköpostilla ja sähköpostiin lähetetyllä koodilla; koodi vanhenee, on kertakäyttöinen ja sillä on enintään 5 yritystä.
- Kirjautumaton näkee vapaat pisteet ja kalenterin mutta ei yhtään nimeä; kukaan ei näe muiden sähköposteja, koodia tai tiivistettä missään vastauksessa.
- SuperAdmin luo kampuksen ja sen pelipisteet sovelluksessa, ja uusi piste on heti varattavissa; poistettua pistettä ei voi varata, ja pistettä, jolla on tulevia varauksia, ei voi poistaa.
- Käyttäjä voi lähettää toivepyynnön peleistä, varusteista ja muusta, ja ylläpitäjä käsittelee sen.
- Vain SuperAdmin antaa Admin-oikeuden; SuperAdmin-rooli tulee vain asetuksista; muutos tulee voimaan heti ja kirjataan.
- Domain-sääntöjen testit eivät käynnistä web-palvelinta eivätkä avaa tietokantaa, ja kelloa voi siirtää ilman odottamista.
- Kun asetus muuttuu, vanhat varaukset eivät muutu, ja uusi varaus tarkistetaan uusilla arvoilla ilman uudelleenkäännöstä.
- Tallennustavan voi vaihtaa muuttamatta Domainia tai Applicationia.
- `dotnet build` tulostaa `0 Warning(s)`, ja `dotnet test` menee läpi kaikissa kolmessa projektissa.
