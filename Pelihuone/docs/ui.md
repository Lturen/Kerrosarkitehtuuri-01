# Käyttöliittymä – Pelihuone

Tämä dokumentti kokoaa vaatimukset, jotka kuuluvat käyttöliittymään (React) eivätkä [Domain.md](Domain.md):iin tai speksiin. Käyttöliittymä puhuu vain API:n kanssa ([rajapinta.md](rajapinta.md)) eikä sisällä liiketoimintasääntöjä. Sääntö, jonka UI tarkistaa (esim. pakollinen kenttä), tarkistetaan aina myös palvelimella.

Lähteet: [Tilaus.md](Tilaus.md), [Havainnot.md](Havainnot.md).

## Kielet

Tilaus: "Järjestelmän kieli: Suomi, Englanti."

- Kielet ovat suomi (oletus) ja englanti. Valinta on näkyvissä jokaisella sivulla ja säilyy käyttäjän laitteella.
- Kaikki käyttöliittymän tekstit, validointiviestit ja virheilmoitukset ovat molemmilla kielillä. Teksti ei ole koodissa kovakoodattuna, vaan käännöstiedostossa.
- Päivämäärät ja kellonajat muotoillaan valitun kielen mukaan. Ajat näytetään kampuksen aikavyöhykkeessä.
- Palvelimen virheet tulevat koodina (`code`, esim. `STATION_BOOKED`), ja käyttöliittymä näyttää sen käännetyn viestin ([rajapinta.md](rajapinta.md), virhekoodit). Palvelimen viestiä ei näytetä sellaisenaan, jos käännös puuttuu, vaan näytetään yleinen virheilmoitus.
- Uutisten sisältöä ei käännetä, koska ylläpitäjä kirjoittaa ne yhdellä kielellä ([007](specs/007-uutiset.md) O7).
- Kirjautumiskoodin sähköposti lähetetään tässä versiossa suomeksi ([005](specs/005-sahkopostikoodi-kirjautuminen.md) O12).

## Ulkoasu ja brändi

Tilaus: "Xamkin värit sovelluksen ulkoasussa, logot."

- Tilaus pyytää Xamkin värejä ja logoja. Xamkin logoja ei ole saatavilla, joten ulkoasu tehdään toistaiseksi vain **keltaisella ja mustalla**. Virallinen väripaletti ja logot lisätään myöhemmin, jos ne saadaan.

| Käyttö | Väri |
|---|---|
| Pääväri (painikkeet, korostukset, ylänavigaation tausta) | keltainen |
| Teksti keltaisella taustalla | musta |
| Tausta ja teksti muualla | valkoinen tausta ja musta teksti |
| Onnistuminen, varoitus, virhe | valitaan niin, että kontrasti riittää (ei pelkkää keltaista varoitusväriä keltaisella taustalla) |

- Keltaista ei käytetä tekstin värinä valkoisella taustalla, koska kontrasti ei riitä. Keltainen on tausta, musta on teksti.
- Tarkka keltaisen sävy päätetään toteutuksessa ja tarkistetaan kontrastin mittarilla.
- Värit määritellään yhdessä paikassa (teemamuuttujat), jotta niiden vaihtaminen ei vaadi muutoksia komponentteihin.
- Logoa ei ole. Ylänavigaatiossa ja kirjautumissivulla näkyy tekstimuotoinen nimi "Pelihuone". Logon paikka jätetään niin, että sen voi lisätä myöhemmin.
- Tummaa teemaa ei tehdä tässä versiossa.

## Saavutettavuus ja käytettävyys

- Tekstin ja taustan kontrastin on täytettävä WCAG 2.1 AA -taso. Jos Xamkin väri ei riitä, käytetään tummempaa sävyä tekstille.
- Kaikki toiminnot ovat käytettävissä näppäimistöllä. Kohdistuksen (focus) täytyy näkyä.
- Tilaa ei ilmaista pelkällä värillä. Esimerkiksi varattu ja vapaa pelipiste erotetaan myös tekstillä tai kuvakkeella.
- Käyttöliittymä toimii puhelimella ja tietokoneella (responsiivinen). Puhelin on ensisijainen, koska varaaja on usein paikan päällä.
- Lomakkeen virheet näytetään kentän vieressä ja kerrotaan, miten ne korjataan.
- Kun toiminto epäonnistuu (esim. piste on varattu), käyttäjälle kerrotaan syy ja vaihtoehto, esimerkiksi vapaat ajat.

## Sivut

| Sivu | Kuka näkee | Sisältö | Speksi |
|---|---|---|---|
| Etusivu | Kaikki | Uutiset (5 uusinta), "vapaana nyt" ja linkit varaukseen ja kalenteriin | 007, 001 |
| Kirjautuminen | Kirjautumaton | Sähköpostin syöttö, koodin syöttö ja uuden käyttäjän nimikenttä | 004, 005 |
| Vapaana nyt ja tänään | Kaikki | Pelipisteet tiloineen ja vapaat ajat | 001 |
| Varaa | Kirjautunut | Pelipisteen, päivän ja ajan valinta | 001 |
| Omat varaukset | Kirjautunut | Varaukset tiloineen, peruutus ja sisäänkirjaus | 001, 003 |
| Kalenteri | Kaikki | Viikkonäkymä, aukioloajat, tapahtumat | 009 |
| Pelit | Kaikki | Pelilista, suodatus alustan mukaan, haku, pisteet | 008 |
| Toivomukset | Kirjautunut | Lomake: kategoria (peli, varuste, muu), otsikko, alusta (vain peleille) ja kuvaus. Omat pyynnöt tiloineen. | 008 |
| Uutiset | Kaikki | Kaikki uutiset | 007 |
| Tilan säännöt | Kaikki | Tilan käyttäytymissäännöt ja ohjeet (ks. alla) | – |
| Admin: tapahtumat | Admin ja SuperAdmin (sekä henkilökunta tapahtumille) | Tapahtuman luonti | 002 |
| Admin: uutiset | Admin ja SuperAdmin | Uutisen julkaisu, muokkaus ja poisto | 007 |
| Admin: pelit | Admin ja SuperAdmin | Pelilista ja liittäminen pisteisiin | 008 |
| Admin: toivepyynnöt | Admin ja SuperAdmin | Pyyntöjen käsittely | 008 |
| Admin: käyttäjät ja roolit | SuperAdmin | Käyttäjälista, roolien anto ja historia | 006 |
| Admin: kampus ja pelipisteet | SuperAdmin | Kampuksen luonti ja muokkaus, aukioloajat, pelipisteiden lisäys ja poisto | 010 |

Kun kampuksia on useampi kuin yksi, käyttäjä valitsee kampuksen, ja valinta säilyy laitteella. Jos kampuksia ei ole, etusivu kertoo, ettei tilaa ole vielä otettu käyttöön.

Navigaatio näyttää vain ne kohteet, joihin käyttäjällä on oikeus. Tämä on mukavuus, ei suojaus: palvelin hylkää luvattoman pyynnön aina.

## Tilan säännöt -sivu

Havaintojen mukaan "tilakäyttäytymisen säännöt" ja ohjeet (esim. puhdistusliinat pintojen pyyhintään) kuuluvat sovellukseen.

- Sivu on staattinen teksti molemmilla kielillä. Tekstit ovat koodissa tai käännöstiedostossa, eivät tietokannassa.
- Sisältö on tiedostossa [tilan-saannot.md](tilan-saannot.md) suomeksi ja englanniksi. Se on luonnos, jonka asiakas vahvistaa ja täydentää. Luvut (kestot, sisäänkirjauksen ikkuna) haetaan asetuksista eikä niitä kirjoiteta tekstiin.
- Linkki sivulle näkyy varauksen vahvistuksessa ja alatunnisteessa.
- Säännön muuttaminen vaatii tällä hetkellä koodimuutoksen. Muokkaus admin-sivustolta ei kuulu tähän versioon.

## Tilat ja virhetilanteet

Jokaisella sivulla käsitellään nämä tilat:

- **Lataus:** näytetään latausmerkki, ei tyhjää sivua.
- **Tyhjä:** esim. "Ei uutisia" tai "Ei varauksia". Se ei ole virhe.
- **Virhe:** selkeä viesti ja mahdollisuus yrittää uudelleen. Pinon jälkiä tai teknisiä viestejä ei näytetä.
- **Ei oikeutta:** kirjautumaton ohjataan kirjautumiseen ja paluu tapahtuu takaisin alkuperäiselle sivulle. Kirjautuneelle kerrotaan, ettei oikeutta ole.
- **Istunto vanhentunut:** käyttäjälle kerrotaan ja hänet ohjataan kirjautumiseen. Lomakkeelle syötettyjä tietoja ei menetetä, jos se on mahdollista.

## Varaus- ja sisäänkirjausnäkymän erityisvaatimukset

- Pelipisteen numero on aina näkyvissä ja pakollinen valinta (V8, Havainnot).
- Kestovalinta rajoittaa valintoja min–max-arvoihin ([asetukset.md](asetukset.md)). Raja on silti tarkistettava palvelimella.
- Sisäänkirjauksen painike näkyy omissa varauksissa vain aikaikkunan aikana ([003](specs/003-kirjaudu-sisaan-ja-raukeaminen.md)). Painikkeen näkyvyys lasketaan palvelimen ajasta, ei laitteen kellosta.
- Varaus, joka on rauennut, näkyy omissa varauksissa selkeästi merkittynä "Käyttämättä".
- Kun varaus peruuntuu tapahtuman vuoksi, käyttäjälle näytetään syy ja kalenterilinkki.
- Kirjautumiskoodin syöttökentässä näytetään koodin jäljellä oleva voimassaoloaika ja uudelleenlähetyksen odotusaika.

## Ei-tavoitteet

- Tumma teema.
- Offline-käyttö ja asennettava sovellus (PWA).
- Push-ilmoitukset. Ilmoitukset ovat sähköpostia tai sovelluksen sisäisiä ([asetukset.md](asetukset.md)).
- Muita kieliä kuin suomi ja englanti.
- Sivun sisällön muokkaus ylläpitäjänä (esim. tilan säännöt, logot).
- Animaatiot ja erikoistehosteet.
- Teknologiavalinnat (kirjastot, tyylitystapa).
