# Asetukset – Pelihuone

Tämä dokumentti kerää yhteen arvot, jotka speksit ([001](specs/001-varaa-pelipiste.md)–[009](specs/009-kalenteri.md)) ja [Domain.md](Domain.md) olettavat. Arvot on pidetty erillään säännöistä, jotta niitä voi muuttaa ilman, että sääntöjen koodia tarvitsee muuttaa.

Periaate: **sääntö on koodissa, luku on asetuksissa.** Esimerkiksi "kesto on vähintään minimi ja enintään maksimi" on sääntö (V3). Minimin ja maksimin arvot (30 min ja 4 h) ovat asetuksia.

## Miten asetukset kulkevat järjestelmässä

- Infrastructure lukee asetukset (tiedostosta tai tietokannasta) ja antaa ne Applicationille ja Domainille rajapinnan kautta tai parametrina ([arkkitehtuuri.md](arkkitehtuuri.md)).
- Domain ei lue asetustiedostoa eikä tiedä, mistä arvot tulevat.
- Asetusten muutos koskee vain uusia toimintoja. Jo tehtyjä varauksia ja tapahtumia ei kirjoiteta uudelleen.
- Asetukset tarkistetaan käynnistyksessä. Jos pakollinen asetus puuttuu tai on virheellinen, järjestelmä ei käynnisty vaan kertoo mikä asetus on virheellinen.

## Kampuskohtaiset asetukset

Nämä eivät ole konfiguraatiota vaan tietoa, jonka SuperAdmin luo ja muokkaa sovelluksessa ([speksi 010](specs/010-kampus-ja-pelipisteet.md)) ja joka tallennetaan tietokantaan. Jokaisella kampuksella on omat arvot, ja kampuksia voi olla useita.

| Tieto | Kuvaus | Oletus | Missä käytetään |
|---|---|---|---|
| Nimi, koulu, kaupunki, osoite, huoneen numero | Kampuksen tiedot. Nimi on uniikki. | ei oletusta | C2, C6 |
| Aukioloajat | Jokaiselle viikonpäivälle aukeamis- ja sulkeutumisaika. Päivä, jota ei ole listassa, on suljettu. | ei oletusta (esimerkki: ma–pe 08:00–20:00) | V2, T4, vapaana nyt ja tänään |
| Aikavyöhyke | IANA-tunnus, jossa aukioloajat tulkitaan. Ei muokattavissa luonnin jälkeen. | ei oletusta (esimerkki: Europe/Helsinki) | kaikki aikasäännöt |
| Pelipisteet | Pisteet numeroineen, tyyppeineen (PC, Switch, PlayStation) ja malleineen | ei oletusta (esimerkki: 1–6 PC, 7 Switch, 8 PlayStation) | V8, C3, C4, vapaana-näkymät |

Aukioloajan muutos koskee vain uusia varauksia ja tapahtumia. Olemassa olevat varaukset säilyvät ([010](specs/010-kampus-ja-pelipisteet.md) O8).

Kampus ja pelipisteet eivät ole demodataa eikä niitä lisätä käynnistyksessä. Ensimmäinen kampus luodaan sovelluksessa, kun SuperAdmin on kirjautunut ([004](specs/004-kayttaja-ja-kirjautuminen.md) O5). Ennen sitä varaaminen ei ole mahdollista.

## Varauksen asetukset

| Asetus | Kuvaus | Oletus | Missä käytetään |
|---|---|---|---|
| Vähimmäiskesto | Varauksen lyhin sallittu kesto | 30 min | V3, 001 H5 |
| Enimmäiskesto | Varauksen pisin sallittu kesto | 4 h | V3, 001 H6 |
| Ennakkovarausaika | Kuinka pitkälle eteenpäin voi varata | 14 päivää | V14, 001 H16 |
| Sisäänkirjaus ennen alkua | Kuinka aikaisin sisäänkirjaus voidaan tehdä | 10 min | V11, 003 O1 |
| Sisäänkirjaus alun jälkeen | Kuinka kauan alkamisen jälkeen sisäänkirjaus on mahdollinen | 15 min | V11, V13, 003 O2 |

## Tapahtuman asetukset

| Asetus | Kuvaus | Oletus | Missä käytetään |
|---|---|---|---|
| Koko päivän tapahtuma | Tapahtuma, joka kattaa koko aukioloajan, lasketaan koko päivän tapahtumaksi | koko aukioloaika | T3, 002 O3 |
| Tapahtuman kesto | Rajoitus yhteen päivään | tapahtuma mahtuu yhden päivän aukioloaikaan | 002 O4 |

Tapahtumalle ei ole asetettu enimmäiskestoa 4 h:ta, koska se koskee yksittäisvarauksia.

## Käyttäjän asetukset

| Asetus | Kuvaus | Oletus | Missä käytetään |
|---|---|---|---|
| Sallitut sähköpostipäätteet | Koulun sähköpostin päätteet | `@xamk.fi`, `@edu.xamk.fi` | K2 |
| Roolit päätteen mukaan | Päätteestä annettava alkurooli | `@edu.xamk.fi` → Opiskelija, `@xamk.fi` → Henkilökunta | 004 O3 |
| SuperAdmin-sähköpostit | Sähköpostit, jotka saavat roolin SuperAdmin ensimmäisellä kirjautumisella | ei oletusta, pakollinen ensimmäistä käyttöönottoa varten | 004 O5 |

## Uutisten, pelien ja kalenterin asetukset

| Asetus | Kuvaus | Oletus | Missä käytetään |
|---|---|---|---|
| Etusivun uutisten määrä | Kuinka monta uusinta uutista etusivulla näytetään | 5 | U4, 007 O2 |
| Uutisen otsikon enimmäispituus | Merkkejä | 100 | U2 |
| Uutisen sisällön enimmäispituus | Merkkejä | 5000 | U2 |
| Pelin nimen enimmäispituus | Merkkejä (myös toivepyynnön pelin nimelle) | 100 | P1, P6 |
| Toivepyynnön otsikon enimmäispituus | Merkkejä | 100 | P6 |
| Toivepyynnön kuvauksen enimmäispituus | Merkkejä | 1000 | P6 |
| Avoimien toivepyyntöjen enimmäismäärä | Per käyttäjä, kaikki kategoriat yhteensä | 5 | P6 |
| Kalenterin enimmäisaikaväli | Päiviä | 31 | N1 |
| Kalenterin oletusnäkymä | Kuluva viikko | viikko | 009 O3 |

## Kirjautumisen asetukset

| Asetus | Kuvaus | Oletus | Missä käytetään |
|---|---|---|---|
| Koodin pituus | Kirjautumiskoodin numeroiden määrä | 6 | 005 O1 |
| Koodin voimassaolo | Kuinka kauan koodi on voimassa lähetyksestä | 10 min | K5 |
| Enimmäisyritykset | Vahvistusyritysten määrä per koodi | 5 | K7 |
| Uudelleenlähetyksen odotusaika | Aika, joka on odotettava uuden koodin pyynnön välillä | 60 s | K8 |
| Pyynnöt tunnissa | Koodipyyntöjen enimmäismäärä tunnissa per sähköposti | 5 | K8 |
| Istunnon kesto | Kuinka kauan istunto on voimassa | 30 päivää | K10 |
| Kehitystila | Kirjoittaa koodin konsoliin sähköpostin sijaan. Tuotannossa aina pois. | pois | 005 O9 |
| Lähettäjäosoite | Osoite, josta koodiviestit lähetetään | ei oletusta, pakollinen tuotannossa | 005 |
| Sähköpostipalvelun tiedot | Palvelin, portti ja tunnukset | ei oletusta, ympäristöstä | 005 |

Kehitystilaa ei saa olla päällä tuotannossa. Käynnistys epäonnistuu, jos kehitystila on päällä ja ympäristö on tuotanto.

## Järjestelmän asetukset

| Asetus | Kuvaus | Oletus | Missä käytetään |
|---|---|---|---|
| Kielet | Käyttöliittymän kielet | suomi, englanti | UI |
| Oletuskieli | Kieli, jos käyttäjä ei ole valinnut | suomi | UI, virheviestit |
| Ilmoitusten kanava | Mihin ilmoitukset lähetetään (sähköposti, sovellus) | auki | T2, T3 |
| Sallitut CORS-lähteet | Frontendin osoitteet, jotka saavat kutsua API:a. Ei `*`. | kehityksessä frontendin osoite, tuotannossa pakollinen | [ADR 0003](adr/0003-istunnon-kuljetus-ja-cors.md) |

## Julkiset asetukset

Frontend hakee osan asetuksista reitiltä `GET /api/settings` ([rajapinta.md](rajapinta.md)), eikä kovakoodaa niitä: vähimmäis- ja enimmäiskesto, ennakkovarausaika, sisäänkirjauksen ikkunat, kalenterin enimmäisaikaväli, etusivun uutisten määrä, pituusrajat, avoimien toivepyyntöjen enimmäismäärä ja kielet. Kirjautumisen, sähköpostin ja SuperAdminin asetukset eivät ole julkisia.

## Mitä ei ole asetuksina

- **Säännöt** kuten päällekkäisyyskielto (V1) ja ketjutuskielto (V5). Ne ovat aina voimassa.
- **Roolit ja niiden oikeudet.** Ne ovat koodissa (K3, K4).
- **Ulkoasu (Xamkin värit, logot).** Ne kuuluvat UI:hin, ei tähän.
- **Tietokannan yhteystiedot ja salaisuudet.** Ne kuuluvat ympäristöön, eivät tähän dokumenttiin. Sama koskee sähköpostipalvelun salasanaa.

## Avoimet kysymykset (asiakkaalle)

- Mitkä ovat kampuksen oikeat aukioloajat? Poikkeavatko ne päivittäin tai kampuksittain?
- Pitäisikö vähimmäis- ja enimmäiskeston olla asetuksia vai kiinteitä? Tilaus kutsuu niitä ehdottomiksi.
- Kuka saa muuttaa asetuksia: vain SuperAdmin vai myös Admin?
- Mikä on oikea ennakkovarausaika?
