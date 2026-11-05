# 001 – Varaa pelipiste

Lähteet: [Tilaus.md](../Tilaus.md), [Domain.md](../Domain.md). Säännöt viittaavat Domain.md:n tunnuksiin.

## Tavoite

Opiskelija voi varata yhden pelipisteen tietyksi ajaksi ja perua varauksen ennen sen alkua. Kuka tahansa näkee, mitkä pelipisteet ovat vapaana nyt ja tänään.

## Oletukset

Asiakas ei ole vielä vastannut näihin. Oletukset on merkitty, jotta ne voi korjata yhdestä paikasta.

| # | Oletus | Tila |
|---|---|---|
| O1 | Aukioloajat: ma–pe 08:00–20:00, la–su suljettu. Ne ovat kampuskohtaisia ja päiväkohtaisia. | Odottaa asiakkaan vahvistusta |
| O2 | Ketjutus: sama käyttäjä ei saa varata pelipistettä aikavälille, joka alkaa täsmälleen hänen edellisen varauksensa päättyessä. | Odottaa asiakkaan vahvistusta |
| O3 | Varauksen voi tehdä enintään 14 päivää eteenpäin. | Odottaa asiakkaan vahvistusta |
| O4 | Pelipisteet luo SuperAdmin ([010](010-kampus-ja-pelipisteet.md)). Esimerkeissä pisteitä on 8: kone 1–6, Nintendo Switch ja PlayStation. | Tilauksen mukaan |
| O5 | Aikaa nykyhetkestä lasketaan palvelimen kellosta, ei käyttäjän laitteen kellosta. | Päätetty |

## Käyttäjätarinat

- Opiskelijana haluan varata pelipisteen valitsemalleni ajalle, jotta tiedän saavani pelata silloin.
- Opiskelijana haluan perua varaukseni ennen sen alkua, jotta piste vapautuu muille.
- Kävijänä haluan nähdä, mitkä pelipisteet ovat vapaana nyt ja tänään, jotta tiedän, kannattaako tulla paikalle.

## Hyväksymiskriteerit

### Onnistuneet tilanteet

**A1. Varaus onnistuu**
- Given opiskelija on kirjautunut `matti@edu.xamk.fi`, kampus on auki ma 10:00–12:00 ja pelipiste 3 on vapaa
- When hän varaa pelipisteen 3 ajalle ma 10:00–11:00
- Then varaus luodaan tilassa *Aktiivinen*, ja se näkyy kalenterissa ja hänen varauksissaan

**A2. Raja-arvot sallitaan**
- Given kampus on auki ma 08:00–20:00 ja pelipiste 3 on vapaa
- When opiskelija varaa 08:00–08:30 (minimi), 08:30–12:30 (maksimi) tai 19:30–20:00 (sulkemishetkeen)
- Then jokainen varaus hyväksytään (V2, V3)

**A3. Sama käyttäjä, eri päivät**
- Given opiskelijalla on aktiivinen varaus maanantaille
- When hän varaa toisen pelipisteen tiistaille
- Then varaus onnistuu (V4)

**A4. Peruutus ennen alkua**
- Given opiskelijalla on aktiivinen varaus, joka alkaa 10:00, ja kello on 09:00
- When hän peruu varauksen
- Then varauksen tila on *Peruttu*, se poistuu kalenterista ja piste on varattavissa muille (V6)

**A5. Vapaana nyt**
- Given kello on ma 10:30, kampus on auki, pelipisteellä 3 on aktiivinen varaus 10:00–11:00 ja pelipisteellä 4 ei ole
- When kuka tahansa avaa näkymän "vapaana nyt"
- Then piste 3 näkyy varattuna ja piste 4 vapaana

**A6. Vapaana tänään**
- Given kampus on auki 08:00–20:00 ja pelipisteellä 3 on aktiivinen varaus 10:00–11:00
- When kuka tahansa avaa näkymän "vapaana tänään"
- Then pisteen 3 vapaat ajat ovat 08:00–10:00 ja 11:00–20:00

**A7. Kampus kiinni**
- Given kello on la 12:00
- When kuka tahansa avaa näkymän "vapaana nyt"
- Then kaikki pisteet näkyvät suljettuina, eivät vapaina

**A8. Peruttu varaus ei estä uutta**
- Given pelipisteen 3 varaus ma 10:00–11:00 on peruttu
- When toinen opiskelija varaa pisteen 3 ajalle ma 10:00–11:00
- Then varaus onnistuu

### Hylkäykset

Jokainen hylkäys antaa selkeän virheilmoituksen, eikä varausta luoda.

| # | Given | When | Then | Sääntö |
|---|---|---|---|---|
| H1 | Pelipisteellä 3 on aktiivinen varaus ma 10:00–11:00 | toinen opiskelija varaa pisteen 3 ajalle 10:30–11:30 | hylätään: piste on jo varattu | V1 |
| H2 | Kampus aukeaa 08:00 | varataan 07:30–08:30 | hylätään: varaus alkaa ennen aukeamista | V2 |
| H3 | Kampus sulkeutuu 20:00 | varataan 19:30–20:30 | hylätään: varaus päättyy sulkemisen jälkeen | V2 |
| H4 | Kampus on suljettu lauantaina | varataan la 10:00–11:00 | hylätään: kampus ei ole auki | V2 |
| H5 | – | varataan 10:00–10:15 | hylätään: kesto alle 30 min | V3 |
| H6 | – | varataan 10:00–14:30 | hylätään: kesto yli 4 h | V3 |
| H7 | – | alkamisaika on päättymisajan jälkeen tai yhtä suuri | hylätään: virheellinen aikaväli | V3 |
| H8 | Opiskelijalla on varaus pisteelle 3 ma 10:00–11:00 | hän varaa pisteen 4 ajalle 10:30–11:30 | hylätään: päällekkäinen oma varaus | V4 |
| H9 | Opiskelijalla on varaus pisteelle 3 ma 10:00–11:00 | hän varaa minkä tahansa pisteen ajalle 11:00–12:00 | hylätään: ketjutus ei sallittu | V5, O2 |
| H10 | Kello on ma 10:30, varaus on 10:00–11:00 | opiskelija yrittää perua | hylätään: varaus on jo alkanut | V6 |
| H11 | Varaus on jo peruttu | opiskelija yrittää perua uudelleen | hylätään: varaus on jo peruttu | V6 |
| H12 | Kampuksella on tapahtuma ma 12:00–16:00 | varataan ma 15:00–16:00 | hylätään: tilassa on tapahtuma | V7 |
| H13 | – | varataan ilman pelipistettä | hylätään: pelipiste on valittava | V8 |
| H14 | Pelipistettä ei ole olemassa | varataan pelipiste 99 | hylätään: pelipistettä ei löydy | V8 |
| H15 | Kello on ma 10:00 | varataan ma 09:00–10:00 (menneisyyteen) | hylätään: aika on jo mennyt | V14 |
| H16 | Kello on ma 10:00 ja ennakkovarausraja on 14 päivää | varataan 20 päivän päähän | hylätään: liian kaukana tulevaisuudessa | V14, O3 |
| H17 | Käyttäjän sähköposti on `matti@gmail.com` | kirjautuminen | hylätään: vain `@xamk.fi` ja `@edu.xamk.fi` | K2 |
| H18 | Käyttäjän sähköposti on `matti@xamk.fi.example.com` | kirjautuminen | hylätään: pääte ei täsmää (ei `contains`) | K2 |
| H19 | Toinen opiskelija omistaa varauksen | joku muu yrittää perua sen | hylätään: voi perua vain oman varauksen | V9 |
| H20 | Kaksi opiskelijaa varaa saman pisteen samalle ajalle samanaikaisesti | molemmat lähettävät pyynnön | vain toinen onnistuu, toinen saa virheen | V1 |

## Ei-tavoitteet

Tämä speksi ei kata seuraavia:

- Tapahtuman järjestäminen ja varausten peruuntuminen tapahtuman vuoksi ([002-jarjesta-tapahtuma.md](002-jarjesta-tapahtuma.md)).
- Ilmoitusten lähetys.
- Kulkulätkällä kulku huoneeseen.
- Varauksen käytön tunnistus ja sanktiot tyhjistä varauksista (tilat *Käytetty* ja *Käyttämättä* jäävät käyttämättä).
- Varausten muokkaus. Varaus voidaan vain perua ja tehdä uudelleen.
- Admin-sivusto, superadmin, uutiset, toivepyynnöt ja pelilista.
- Kielet (FI/EN), Xamkin ulkoasu ja logot.
- Useampi kampus. Malli tukee sitä, mutta speksi kuvaa yhden kampuksen.
- Tallennustapa ja teknologia (backend, frontend, tietokanta).

## Jäljitettävyys

| Sääntö | Kriteerit |
|---|---|
| K2 | H17, H18 |
| V1 | H1, H20 |
| V2 | A2, H2, H3, H4 |
| V3 | A2, H5, H6, H7 |
| V4 | A3, H8 |
| V5 | H9 |
| V6 | A4, H10, H11 |
| V14 | H15, H16 |
| V7 | H12 |
| V8 | H13, H14 |
| V9 | H19 |
