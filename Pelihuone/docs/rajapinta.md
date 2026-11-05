# Rajapinta – Pelihuone

API on ainoa tapa, jolla frontend (React) puhuu järjestelmälle. Tämä dokumentti on ulospäin näkyvä sopimus: reitit, kentät, tyypit, virheet ja statuskoodit. Se ei kuvaa koodia. Rakenne on kuvattu tiedostossa [arkkitehtuuri.md](arkkitehtuuri.md).

**API on englanniksi:** reitit, kenttien nimet, arvot ja virhekoodit. Vain virheiden `message`-teksti on käyttäjän kielellä.

## Yleiset säännöt

- **Perusosoite:** `/api`. Versiointia ei ole tässä versiossa.
- **Muoto:** JSON, UTF-8. Kentät ovat `camelCase`. Arvot, jotka ovat luettelo (rooli, tila, alusta), ovat merkkijonoja, jotka on lueteltu alla.
- **Ajat:** hetket ovat ISO 8601 -muodossa aikavyöhykkeen siirtymällä, esim. `2026-11-09T10:00:00+02:00`. Pyynnössä kelpaa mikä tahansa siirtymä, ja palvelin muuntaa. Vastauksessa hetket ovat kampuksen paikallisessa ajassa. Päivät ovat `YYYY-MM-DD` ja kellonajat `HH:mm`.
- **Tunnistautuminen:** istunnon tunniste lähetetään otsikossa `Authorization: Bearer <sessionToken>` ([ADR 0003](adr/0003-istunnon-kuljetus-ja-cors.md)). Tunniste saadaan vahvistamalla kirjautumiskoodi ([005](specs/005-sahkopostikoodi-kirjautuminen.md), [ADR 0002](adr/0002-kirjautuminen-sahkopostikoodilla.md)). Toimija on aina tunnisteen omistaja, ei koskaan pyynnön sisällöstä.
- **Kieli:** virheiden `message` tulee otsikon `Accept-Language` mukaan (`fi` tai `en`), oletus `fi`. Muu sisältö ei muutu kielen mukaan.
- **CORS:** sallitut lähteet tulevat asetuksista ([asetukset.md](asetukset.md)). Muut lähteet hylätään.
- **Vastaukset** eivät sisällä Domain-luokkia sellaisenaan, vaan erillisiä tietoja (DTO).
- **Sääntöjä ei tarkisteta API:ssa.** API vain muuttaa käyttötapauksen tuloksen statuskoodiksi.
- **Lipuilla palvelin kertoo, mitä käyttäjä voi tehdä.** Esimerkiksi varauksessa `canCancel` ja `canCheckIn` lasketaan palvelimen kellosta, jotta frontend ei laske aikaan perustuvia sääntöjä itse.

### Virhevastaus

Kaikki virheet ovat tätä muotoa:

```json
{
  "code": "STATION_BOOKED",
  "message": "Pelipiste on jo varattu valitulle ajalle.",
  "details": { "freeSlots": [ { "startsAt": "...", "endsAt": "..." } ] }
}
```

| Kenttä | Tyyppi | Kuvaus |
|---|---|---|
| `code` | string | Vakaa tunniste ([Virhekoodit](#virhekoodit)). Käyttöliittymä kääntää sen. |
| `message` | string | Selkokielinen syy käyttäjän kielellä. Voi muuttua. |
| `details` | object, valinnainen | Koodikohtaista lisätietoa: `field` (virheellinen kenttä), `freeSlots` (vapaat ajat), `retryAfterSeconds` (milloin voi yrittää uudelleen). |

### Listat ja sivutus

Pitkät listat (uutiset, pelit, toivepyynnöt, käyttäjät, roolimuutokset) ovat sivutettuja:

- Kyselyparametrit: `page` (alkaen 1, oletus 1) ja `pageSize` (oletus 50, enintään 100).
- Vastaus: `{ "items": [ ... ], "page": 1, "pageSize": 50, "total": 123 }`.

Rajatut listat (omat varaukset, saatavuus, kalenteri) palautetaan sellaisenaan taulukkona tai olioina ilman sivutusta.

## Reitit

| Toiminto | Reitti | Kuka | Speksi |
|---|---|---|---|
| Pyydä kirjautumiskoodi | `POST /api/auth/code` | Kuka tahansa | 005 |
| Vahvista koodi | `POST /api/auth/verify` | Kuka tahansa | 004, 005 |
| Kirjaudu ulos | `POST /api/auth/logout` | Kirjautunut käyttäjä | 005 |
| Oma käyttäjä | `GET /api/me` | Kirjautunut käyttäjä | 004 |
| Julkiset asetukset | `GET /api/settings` | Kuka tahansa | – |
| Kampukset ja pelipisteet | `GET /api/campuses` | Kuka tahansa | 001, 010 |
| Luo kampus | `POST /api/campuses` | SuperAdmin | 010 |
| Muokkaa kampusta | `PUT /api/campuses/{campusId}` | SuperAdmin | 010 |
| Lisää pelipiste | `POST /api/campuses/{campusId}/stations` | SuperAdmin | 010 |
| Poista pelipiste | `DELETE /api/campuses/{campusId}/stations/{number}` | SuperAdmin | 010 |
| Vapaana nyt | `GET /api/campuses/{campusId}/availability/now` | Kuka tahansa | 001 |
| Vapaana tänään | `GET /api/campuses/{campusId}/availability/today` | Kuka tahansa | 001 |
| Kalenteri | `GET /api/campuses/{campusId}/calendar?from=&to=` | Kuka tahansa | 009 |
| Varaa pelipiste | `POST /api/bookings` | Kirjautunut käyttäjä | 001 |
| Omat varaukset | `GET /api/bookings/mine` | Kirjautunut käyttäjä | 001 |
| Peru varaus | `DELETE /api/bookings/{id}` | Varauksen tekijä | 001 |
| Kirjaudu sisään varaukseen | `POST /api/bookings/{id}/check-in` | Varauksen tekijä | 003 |
| Luo tapahtuma | `POST /api/events` | Staff, Admin tai SuperAdmin | 002 |
| Uutiset | `GET /api/news`, `GET /api/news/{id}` | Kuka tahansa | 007 |
| Julkaise, muokkaa, poista uutinen | `POST /api/news`, `PUT /api/news/{id}`, `DELETE /api/news/{id}` | Admin tai SuperAdmin | 007 |
| Pelilista | `GET /api/games?platform=&search=` | Kuka tahansa | 008 |
| Lisää, poista peli | `POST /api/games`, `DELETE /api/games/{id}` | Admin tai SuperAdmin | 008 |
| Liitä, irrota peli pisteeltä | `PUT`, `DELETE /api/campuses/{campusId}/stations/{number}/games/{gameId}` | Admin tai SuperAdmin | 008 |
| Tee toivepyyntö | `POST /api/wishes` | Kirjautunut käyttäjä | 008 |
| Omat toivepyynnöt | `GET /api/wishes/mine` | Kirjautunut käyttäjä | 008 |
| Kaikki toivepyynnöt | `GET /api/wishes?category=&status=` | Admin tai SuperAdmin | 008 |
| Käsittele toivepyyntö | `PUT /api/wishes/{id}/status` | Admin tai SuperAdmin | 008 |
| Käyttäjälista | `GET /api/admin/users?search=` | SuperAdmin | 006 |
| Anna Admin-rooli | `PUT /api/admin/users/{id}/role` | SuperAdmin | 006 |
| Poista Admin-rooli | `DELETE /api/admin/users/{id}/role` | SuperAdmin | 006 |
| Roolimuutoshistoria | `GET /api/admin/role-changes` | SuperAdmin | 006 |

## Tyypit

Yleiset arvoluettelot:

| Nimi | Arvot |
|---|---|
| `role` | `Student`, `Staff`, `Admin`, `SuperAdmin` |
| `platform` ja pelipisteen `type` | `PC`, `Switch`, `PlayStation` |
| `bookingStatus` | `Active`, `CheckedIn`, `Cancelled`, `NoShow` (`CheckedIn` = *Käytetty*, `NoShow` = *Käyttämättä*, ks. Domain.md) |
| `stationState` (vapaana nyt) | `Free`, `Booked`, `Closed` |
| `wishStatus` | `Open`, `Approved`, `Rejected` |
| `wishCategory` | `Game`, `Equipment`, `Other` |

Kentät, joiden perässä on `?`, ovat valinnaisia tai voivat olla `null`.

### User
`id` (string, UUID), `name` (string), `email` (string), `role` (role), `phone?` (string), `accessCardId?` (string).

### Booking
`id` (string, UUID), `campusId` (string), `stationNumber` (number), `startsAt` (datetime), `endsAt` (datetime), `durationMinutes` (number), `status` (bookingStatus), `checkedInAt?` (datetime), `canCancel` (boolean), `canCheckIn` (boolean).

`status` `NoShow` lasketaan palvelimen kellosta. `canCancel` ja `canCheckIn` lasketaan samoin (V6, V11), eikä frontend johda niitä itse.

### Campus
`id` (string), `name` (string), `school?` (string), `city` (string), `address?` (string), `roomNumber?` (string), `timeZone` (string, esim. `Europe/Helsinki`), `openingHours` (lista: `dayOfWeek` (`Monday`…`Sunday`), `opensAt?` (HH:mm), `closesAt?` (HH:mm); molemmat puuttuvat, kun päivä on suljettu), `stations` (lista: `number` (number), `type` (platform), `model` (string)).

### Settings (julkinen osa asetuksista)
`minBookingMinutes`, `maxBookingMinutes`, `advanceBookingDays`, `checkInOpensMinutesBefore`, `checkInGraceMinutes`, `maxCalendarRangeDays`, `newsOnHomePage`, `newsTitleMaxLength`, `newsContentMaxLength`, `gameNameMaxLength`, `wishTitleMaxLength`, `wishDescriptionMaxLength`, `maxOpenWishes` (kaikki number), `languages` (lista string). Palauttaa vain nämä: ei salaisuuksia eikä sähköpostin asetuksia.

### NewsItem
`id`, `title`, `content` (pelkkää tekstiä), `publishedAt` (datetime), `editedAt?` (datetime), `authorName` (string).

### Game
`id`, `name`, `platform`, `stations` (lista: `campusId`, `stationNumber`).

### Wish
`id`, `category` (wishCategory), `title` (string), `description?` (string), `platform?` (platform, vain kategoriassa `Game`), `status` (wishStatus), `createdAt` (datetime), `handledAt?` (datetime), `handledByName?` (string), `requesterName?` (string, vain Admin ja SuperAdmin).

### RoleChange
`id`, `changedByName`, `targetName`, `oldRole` (role), `newRole` (role), `at` (datetime).

## Pyynnöt ja vastaukset

### Pyydä kirjautumiskoodi — `POST /api/auth/code`
- **Pyyntö:** `{ "email": string }`
- **Vastaus (202):** `{ "retryAfterSeconds": number }`. Vastaus on sama riippumatta siitä, onko osoitteelle tiliä. Koodia ei koskaan palauteta.

### Vahvista koodi — `POST /api/auth/verify`
- **Pyyntö:** `{ "email": string, "code": string, "name"?: string, "phone"?: string, "accessCardId"?: string }`. `name` on pakollinen uudelle käyttäjälle.
- **Vastaus (200):** `{ "sessionToken": string, "expiresAt": datetime, "user": User }`

### Kirjaudu ulos — `POST /api/auth/logout`
- **Vastaus (204):** ei sisältöä. Istunto mitätöidään heti.

### Oma käyttäjä — `GET /api/me`
- **Vastaus (200):** `User`. Rooli luetaan tietokannasta joka pyynnöllä (K10), joten tämä on oikea paikka tietää rooli.

### Julkiset asetukset — `GET /api/settings`
- **Vastaus (200):** `Settings`. Frontend käyttää näitä esimerkiksi keston valintoihin ja pituusrajoihin; se ei kovakoodaa lukuja.

### Kampukset — `GET /api/campuses`
- **Vastaus (200):** taulukko `Campus`.

### Vapaana nyt — `GET /api/campuses/{campusId}/availability/now`
- **Vastaus (200):** `{ "at": datetime, "isOpen": boolean, "stations": [ { "number": number, "type": platform, "state": stationState } ] }`

### Vapaana tänään — `GET /api/campuses/{campusId}/availability/today`
- **Vastaus (200):** `{ "date": string, "opensAt?": string, "closesAt?": string, "stations": [ { "number": number, "freeSlots": [ { "startsAt": datetime, "endsAt": datetime } ] } ] }`

### Kalenteri — `GET /api/campuses/{campusId}/calendar?from=YYYY-MM-DD&to=YYYY-MM-DD`
- **Kyselyparametrit:** `from` ja `to`. Jos ne puuttuvat, käytetään kuluvaa viikkoa. Aikaväli on enintään `maxCalendarRangeDays` päivää (N1).
- **Vastaus (200):** `{ "from": string, "to": string, "days": [ { "date": string, "opensAt?": string, "closesAt?": string, "isClosed": boolean } ], "bookings": [ { "id": string, "stationNumber": number, "startsAt": datetime, "endsAt": datetime, "status": bookingStatus, "isMine": boolean, "bookerName?": string } ], "events": [ { "id": string, "name": string, "startsAt": datetime, "endsAt": datetime } ] }`
- Vain `Active`- ja `CheckedIn`-varaukset ja tapahtumat. `bookerName` palautetaan vain Adminille ja SuperAdminille (N3). Muille ei palauteta nimeä tai sähköpostia.

### Varaa pelipiste — `POST /api/bookings`
- **Pyyntö:** `{ "campusId": string, "stationNumber": number, "startsAt": datetime, "endsAt": datetime }`
- **Vastaus (201):** `Booking`

### Omat varaukset — `GET /api/bookings/mine`
- **Vastaus (200):** taulukko `Booking`, uusin ensin. Peruttuja ei oletuksena näytetä.

### Peru varaus — `DELETE /api/bookings/{id}`
- **Vastaus (204):** ei sisältöä.

### Kirjaudu sisään varaukseen — `POST /api/bookings/{id}/check-in`
- **Pyyntö:** ei sisältöä. Aika otetaan palvelimen kellosta.
- **Vastaus (200):** `Booking` (`status` on `CheckedIn`, `checkedInAt` asetettu).

### Luo tapahtuma — `POST /api/events`
- **Pyyntö:** `{ "campusId": string, "name": string, "startsAt": datetime, "endsAt": datetime }`
- **Vastaus (201):** `{ "id": string, "name": string, "startsAt": datetime, "endsAt": datetime, "cancelledBookingCount": number }`

### Uutiset
- **Lista (200):** `GET /api/news?page=&pageSize=`: sivutettu `NewsItem`, uusin ensin. Etusivu pyytää `pageSize=newsOnHomePage`.
- **Yksi (200):** `NewsItem`.
- **Julkaisu, muokkaus:** pyyntö `{ "title": string, "content": string }`. Vastaus (201 tai 200): `NewsItem`. Julkaisuaikaa ja kirjoittajaa ei voi antaa.
- **Poisto (204):** ei sisältöä.

### Pelit
- **Lista (200):** sivutettu `Game`. Parametrit `platform`, `search`.
- **Lisää (201):** pyyntö `{ "name": string, "platform": platform }`, vastaus `Game`.
- **Poista (204):** ei sisältöä. Samalla poistuvat liitokset pelipisteisiin.
- **Liitä, irrota (204):** ei sisältöä. Liittäminen vaatii, että pelin `platform` vastaa pelipisteen `type`-arvoa (P3).

### Toivepyynnöt
- **Tee (201):** pyyntö `{ "category": wishCategory, "title": string, "description"?: string, "platform"?: platform }`. Kategoriassa `Game` `platform` on pakollinen ja `description` valinnainen. Kategorioissa `Equipment` ja `Other` `description` on pakollinen ja `platform` kielletty (P6). Vastaus `Wish` tilassa `Open`.
- **Omat (200):** taulukko `Wish`.
- **Kaikki (200):** sivutettu `Wish`, parametrit `category` ja `status`. Sisältää `requesterName`.
- **Käsittele (200):** pyyntö `{ "status": "Approved" | "Rejected" }`, vastaus `Wish`.

### Kampus ja pelipisteet (SuperAdmin)
- **Luo kampus (201):** pyyntö `{ "name": string, "school"?: string, "city": string, "address"?: string, "roomNumber"?: string, "timeZone": string, "openingHours": [ { "dayOfWeek": string, "opensAt": string, "closesAt": string } ] }`. Vastaus `Campus` ilman pelipisteitä. Päivä, jota ei ole `openingHours`-listassa, on suljettu (C2).
- **Muokkaa kampusta (200):** sama pyyntö ilman `timeZone`-kenttää. Jos `timeZone` annetaan, pyyntö hylätään (`FIELD_INVALID`). Vastaus `Campus`. Muutos koskee vain uusia varauksia ja tapahtumia ([010](specs/010-kampus-ja-pelipisteet.md) O8).
- **Lisää pelipiste (201):** pyyntö `{ "number": number, "type": platform, "model": string }`. Vastaus on pelipiste (`number`, `type`, `model`).
- **Poista pelipiste (204):** ei sisältöä. Poisto on pehmeä, eikä sitä voi tehdä pisteelle, jolla on aktiivisia tulevia tai käynnissä olevia varauksia (C5). Vastaus `STATION_HAS_BOOKINGS` sisältää `details.bookingCount`.

### Admin: roolit
- **Käyttäjälista (200):** `GET /api/admin/users?search=`: sivutettu `User`.
- **Anna Admin-rooli (200):** `PUT /api/admin/users/{id}/role` pyynnöllä `{ "role": "Admin" }`. Muu arvo hylätään (K13). Vastaus `User`.
- **Poista Admin-rooli (200):** `DELETE /api/admin/users/{id}/role`. Vastaus `User` alkuroolilla.
- **Roolimuutoshistoria (200):** sivutettu `RoleChange`, uusin ensin.

## Statuskoodit

| Koodi | Milloin |
|---|---|
| 200, 201, 202, 204 | Onnistui |
| 400 | Pyyntö on virheellinen: kenttä puuttuu tai muoto on väärä |
| 401 | Käyttäjä ei ole kirjautunut tai istunto ei kelpaa |
| 403 | Käyttäjällä ei ole oikeutta |
| 404 | Kohdetta ei löydy |
| 409 | Pyyntö on ristiriidassa nykytilan kanssa: muut varaukset, tapahtumat tai tila estävät |
| 422 | Annetut arvot eivät kelpaa säännön mukaan |
| 429 | Liian monta pyyntöä |
| 503 | Ulkoinen palvelu ei toimi (sähköpostin lähetys) |
| 500 | Odottamaton virhe. Viestissä ei sisäisiä tietoja. |

Jako 409 ja 422 välillä: 409 syntyy, kun toisten tietojen tila (muut varaukset, tapahtumat) estää. 422 syntyy, kun annetut arvot itsessään eivät kelpaa.

## Virhekoodit

Virhevastauksen `code` on vakaa tunniste, jonka käyttöliittymä kääntää avaimeksi `errors.<CODE>` ([ui.md](ui.md)). Viesti voi muuttua, koodi ei.

| Koodi | Statuskoodi | Sääntö |
|---|---|---|
| `AUTH_REQUIRED` | 401 | K10 |
| `FORBIDDEN` | 403 | K3, K4, K15, C1, U1, P5, P7, V9, V10 |
| `NOT_FOUND` | 404 | – |
| `STATION_BOOKED` | 409 | V1 |
| `OWN_BOOKING_OVERLAP` | 409 | V4 |
| `CHAINED_BOOKING` | 409 | V5 |
| `EVENT_CONFLICT` | 409 | V7, T5 |
| `BOOKING_NOT_CANCELLABLE` | 409 | V6 |
| `ALREADY_CHECKED_IN` | 409 | V12 |
| `ROLE_ALREADY_GRANTED` | 409 | K13 |
| `ROLE_NOT_GRANTED` | 409 | K13 |
| `GAME_ALREADY_LISTED` | 409 | P2, P6 |
| `WISH_ALREADY_EXISTS` | 409 | P6 |
| `WISH_ALREADY_HANDLED` | 409 | P7 |
| `CAMPUS_NAME_TAKEN` | 409 | C6 |
| `STATION_NUMBER_TAKEN` | 409 | C3 |
| `STATION_HAS_BOOKINGS` | 409 | C5 |
| `OUTSIDE_OPENING_HOURS` | 422 | V2, T4 |
| `INVALID_DURATION` | 422 | V3 |
| `INVALID_OPENING_HOURS` | 422 | C2 |
| `INVALID_TIME_ZONE` | 422 | C2 |
| `BOOKING_IN_PAST` | 422 | V14 |
| `BOOKING_TOO_FAR_AHEAD` | 422 | V14 |
| `INVALID_EMAIL` | 422 | K2 |
| `SUPERADMIN_FROM_SETTINGS` | 422 | K12 |
| `PLATFORM_MISMATCH` | 422 | P3 |
| `CODE_WRONG` | 422 | K7 |
| `CODE_EXPIRED` | 422 | K5 |
| `CODE_UNUSABLE` | 422 | K6, K7 |
| `CHECK_IN_WINDOW_CLOSED` | 422 | V11, V13 |
| `TOO_MANY_REQUESTS` | 429 | K8 |
| `INVALID_RANGE` | 400 | N1 |
| `FIELD_INVALID` | 400 | V8, U2, P1, P6, C2, C3, C4, 004 H8. `details.field` kertoo kentän. |
| `EMAIL_SEND_FAILED` | 503 | 005 H13 |

## Tietoja, joita API ei koskaan palauta

- Muiden käyttäjien sähköposteja tai nimiä kalenterissa (poikkeus: `bookerName` Adminille ja SuperAdminille, ja `requesterName` toivepyynnöissä Adminille).
- Tietokannan sisäisiä tunnisteita, jotka paljastavat tallennustavan.
- Virheen yhteydessä pinon jälkiä tai tietokannan virheviestejä.
- Kirjautumiskoodia tai sen tiivistettä.
- Asetuksista salaisuuksia: SMTP-tunnuksia, suolaa, SuperAdmin-sähköpostilistaa.
