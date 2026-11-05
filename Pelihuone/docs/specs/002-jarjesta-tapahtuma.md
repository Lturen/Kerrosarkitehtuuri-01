# 002 – Järjestä tapahtuma

Lähteet: [Tilaus.md](../Tilaus.md), [Domain.md](../Domain.md). Säännöt viittaavat Domain.md:n tunnuksiin. Tämä speksi täydentää speksiä [001-varaa-pelipiste.md](001-varaa-pelipiste.md).

## Tavoite

Henkilökunta voi järjestää tapahtuman, joka varaa koko kampuksen pelitilan. Tapahtuman ajaksi yksittäisvarauksia ei voi tehdä, päällekkäiset varaukset peruuntuvat ja niiden tekijät saavat ilmoituksen.

## Oletukset

| # | Oletus | Tila |
|---|---|---|
| O1 | Aukioloajat ovat samat kuin speksissä 001: ma–pe 08:00–20:00, la–su suljettu. | Odottaa asiakkaan vahvistusta |
| O2 | Tapahtuma varaa aina kaikki kampuksen pelipisteet. | Odottaa asiakkaan vahvistusta |
| O3 | "Koko päivän tapahtuma" tarkoittaa tapahtumaa, joka kattaa kampuksen koko aukioloajan kyseisenä päivänä (ma–pe 08:00–20:00). | Odottaa asiakkaan vahvistusta |
| O4 | Tapahtuman kestolle ei ole ylärajaa 4 h, mutta se mahtuu yhden päivän aukioloaikaan. Monipäiväinen tapahtuma tehdään yksi päivä kerrallaan. | Odottaa asiakkaan vahvistusta |
| O5 | Tapahtuman voi luoda vain tulevaisuuteen. | Päätetty |
| O6 | Kaikki päällekkäiset aktiiviset varaukset peruuntuvat, myös ne, jotka alkavat ennen tapahtumaa ja jatkuvat sen aikaan. | Odottaa asiakkaan vahvistusta |
| O7 | Jokaisesta peruuntuneesta varauksesta lähtee yksi ilmoitus. Käyttäjälle, jolla on kaksi peruuntunutta varausta, lähtee kaksi ilmoitusta. | Päätetty |
| O8 | Tapahtuman luonti, varausten peruutus ja ilmoitukset tehdään yhtenä kokonaisuutena. Jos jokin vaihe epäonnistuu, tapahtumaa ei luoda. | Päätetty |
| O9 | Tapahtuman peruutus tai muokkaus ei kuulu tähän versioon. | Päätetty |

## Käyttäjätarinat

- Henkilökunnan jäsenenä haluan varata koko tilan tapahtumalle, jotta tilassa ei ole muita varauksia sen aikana.
- Opiskelijana haluan saada ilmoituksen, jos varaukseni peruuntuu tapahtuman vuoksi, jotta voin varata uuden ajan.
- Koulun sähköpostin käyttäjänä haluan tietää, jos tila on varattu koko päiväksi.

## Hyväksymiskriteerit

### Onnistuneet tilanteet

**A1. Henkilökunta luo tapahtuman**
- Given käyttäjä `opettaja@xamk.fi` on roolissa Henkilökunta, kampus on auki ma 08:00–20:00 eikä ajalle ole varauksia
- When hän luo tapahtuman "Pelituntti" ajalle ma 12:00–15:00
- Then tapahtuma tallennetaan, se näkyy kalenterissa ja kaikki pelipisteet näkyvät varattuina ajalla 12:00–15:00 (T1)

**A2. Admin ja superadmin voivat luoda tapahtuman**
- Given käyttäjä on roolissa Admin tai SuperAdmin
- When hän luo tapahtuman aukioloaikojen sisälle
- Then tapahtuma luodaan (K4)

**A3. Päällekkäinen varaus peruuntuu ja varaajalle ilmoitetaan**
- Given opiskelijalla on aktiivinen varaus ma 13:00–14:00 ja tapahtuma luodaan ajalle ma 12:00–15:00
- When tapahtuma tallennetaan
- Then varauksen tila on *Peruttu*, opiskelija saa ilmoituksen tyyppiä *VarausPeruttuTapahtumanVuoksi* ja viestissä on varauksen aika ja tapahtuman nimi (T2)

**A4. Varaus, joka jatkuu tapahtuman aikaan, peruuntuu**
- Given opiskelijalla on aktiivinen varaus ma 11:00–13:00 ja tapahtuma alkaa 12:00
- When tapahtuma tallennetaan
- Then varaus peruuntuu ja opiskelija saa ilmoituksen (T2, O6)

**A5. Varaus tapahtuman ulkopuolella säilyy**
- Given opiskelijalla on aktiivinen varaus ma 10:00–11:00 ja tapahtuma on ma 11:00–14:00
- When tapahtuma tallennetaan
- Then varaus pysyy tilassa *Aktiivinen* eikä ilmoitusta lähetetä (varaus päättyy samalla hetkellä kuin tapahtuma alkaa, eikä se ole päällekkäinen)

**A6. Useita peruuntuvia varauksia**
- Given kolmella eri opiskelijalla on aktiiviset varaukset tapahtuman ajalle ja yhdellä niistä on myös toinen varaus tapahtuman ajalle
- When tapahtuma tallennetaan
- Then kaikki neljä varausta peruuntuvat ja ilmoituksia lähtee neljä (O7)

**A7. Jo peruttuja varauksia ei käsitellä**
- Given tapahtuman ajalle on peruttu varaus
- When tapahtuma tallennetaan
- Then peruttua varausta ei peruta uudelleen eikä ilmoitusta lähetetä

**A8. Koko päivän tapahtumasta ilmoitus kaikille**
- Given kampus on auki ma 08:00–20:00 ja järjestelmässä on kolme käyttäjää, joilla on `@xamk.fi`- tai `@edu.xamk.fi`-sähköposti
- When henkilökunta luo tapahtuman ajalle ma 08:00–20:00
- Then jokainen kolmesta käyttäjästä saa ilmoituksen tyyppiä *TilaVarattuKokoPäiväksi* (T3, O3)

**A9. Osapäivän tapahtumasta ei koko päivän ilmoitusta**
- Given tapahtuma luodaan ajalle ma 12:00–15:00
- When tapahtuma tallennetaan
- Then ilmoitusta *TilaVarattuKokoPäiväksi* ei lähetetä kenellekään (T3)

**A10. Käyttäjä, jolla on peruuntunut varaus koko päivän tapahtumassa**
- Given opiskelijalla on varaus ma 10:00–11:00 ja luodaan koko päivän tapahtuma maanantaille
- When tapahtuma tallennetaan
- Then hän saa kaksi ilmoitusta: varauksen peruuntumisesta ja tilan varauksesta koko päiväksi

**A11. Yksittäisvaraukset estyvät tapahtuman ajaksi**
- Given tapahtuma on voimassa ma 12:00–15:00
- When opiskelija yrittää varata minkä tahansa pisteen ajalle 14:00–15:00
- Then varaus hylätään (V7, katso 001 H12)

**A12. Vapaana nyt tapahtuman aikana**
- Given kello on ma 13:00 ja tapahtuma on voimassa 12:00–15:00
- When kuka tahansa avaa näkymän "vapaana nyt"
- Then kaikki pelipisteet näkyvät varattuina

**A13. Vapaana tänään koko päivän tapahtuman aikana**
- Given maanantaille on koko päivän tapahtuma
- When kuka tahansa avaa näkymän "vapaana tänään"
- Then kaikki pelipisteet ovat varattuja koko päivän

**A14. Varaus tapahtuman jälkeen onnistuu**
- Given tapahtuma on ma 12:00–15:00
- When opiskelija varaa pisteen 3 ajalle 15:00–16:00
- Then varaus onnistuu

**A15. Raja-arvo: tapahtuma alkaa aukeamishetkellä ja päättyy sulkemishetkeen**
- Given kampus on auki ma 08:00–20:00
- When henkilökunta luo tapahtuman ma 08:00–20:00
- Then tapahtuma hyväksytään (T4)

### Hylkäykset

Jokainen hylkäys antaa selkeän virheilmoituksen, tapahtumaa ei luoda, yhtään varausta ei peruta eikä yhtään ilmoitusta lähetetä.

| # | Given | When | Then | Sääntö |
|---|---|---|---|---|
| H1 | Käyttäjän rooli on Opiskelija | hän yrittää luoda tapahtuman | hylätään: vain henkilökunta tai ylempi voi luoda tapahtuman | K4 |
| H2 | Käyttäjä ei ole kirjautunut | hän yrittää luoda tapahtuman | hylätään: kirjautuminen vaaditaan | K2, K4 |
| H3 | Kampus aukeaa 08:00 | luodaan tapahtuma ma 07:00–10:00 | hylätään: tapahtuma alkaa ennen aukeamista | T4 |
| H4 | Kampus sulkeutuu 20:00 | luodaan tapahtuma ma 18:00–21:00 | hylätään: tapahtuma päättyy sulkemisen jälkeen | T4 |
| H5 | Kampus on suljettu lauantaina | luodaan tapahtuma la 10:00–12:00 | hylätään: kampus ei ole auki | T4 |
| H6 | – | luodaan tapahtuma, jonka alkamisaika on päättymisajan jälkeen tai yhtä suuri | hylätään: virheellinen aikaväli | T4 |
| H7 | – | luodaan tapahtuma, joka jatkuu päivästä toiseen | hylätään: tapahtuma mahtuu yhteen päivään | O4 |
| H8 | Kello on ma 10:00 | luodaan tapahtuma ma 09:00–11:00 (alkanut jo) | hylätään: tapahtuma ei voi alkaa menneisyydessä | O5 |
| H9 | Kampuksella on tapahtuma ma 12:00–15:00 | luodaan toinen tapahtuma ma 14:00–16:00 | hylätään: päällekkäinen tapahtuma | T5 |
| H10 | – | luodaan tapahtuma ilman nimeä | hylätään: nimi on pakollinen | – |
| H11 | – | luodaan tapahtuma ilman kampusta | hylätään: kampus on pakollinen | – |
| H12 | Kampusta ei ole olemassa | luodaan tapahtuma kampukselle 99 | hylätään: kampusta ei löydy | – |
| H13 | Ilmoituksen lähetys epäonnistuu kesken luonnin | tapahtuma tallennetaan | koko luonti perutaan: tapahtumaa ei synny ja varaukset säilyvät aktiivisina | O8 |
| H14 | Kaksi henkilökunnan jäsentä luo päällekkäisen tapahtuman samanaikaisesti | molemmat lähettävät pyynnön | vain toinen onnistuu, toinen saa virheen | T5 |
| H15 | Opiskelija tekee varausta samalla hetkellä kun tapahtumaa luodaan | molemmat pyynnöt saapuvat yhtä aikaa | varaus joko peruuntuu tapahtuman luonnissa tai hylätään, päällekkäistä aktiivista varausta ei jää | V7, T2 |

## Ei-tavoitteet

Tämä speksi ei kata seuraavia:

- Yksittäisen pelipisteen varaaminen ja peruutus ([001-varaa-pelipiste.md](001-varaa-pelipiste.md)).
- Tapahtuman peruutus, muokkaus ja siirto sekä niistä lähtevät ilmoitukset (O9).
- Toistuvat tapahtumat (esim. joka maanantai).
- Vain osan pelipisteistä varaaminen tapahtumalle (O2).
- Ilmoitusten kanava ja ulkoasu: sähköposti, sovelluksen sisäinen ilmoitus, kielet (FI/EN). Speksi vaatii vain, että ilmoitus lähtee ja sisältää oikean tyypin ja viestin.
- Ilmoitusten uudelleenyritys ja viiveen hallinta.
- Opiskelijoiden korvaava varaus tai ehdotus uudesta ajasta.
- Superadmin, admin-oikeuksien jako, uutiset ja toivepyynnöt.
- Useampi kampus: malli tukee sitä, mutta speksi kuvaa yhden kampuksen.
- Tallennustapa ja teknologia.

## Jäljitettävyys

| Sääntö | Kriteerit |
|---|---|
| K2 | H2 |
| K4 | A1, A2, H1, H2 |
| V7 | A11, A12, A13, A14, H15 |
| T1 | A1, A12 |
| T5 | H9, H14 |
| T2 | A3, A4, A5, A6, A7, A10, H15 |
| T3 | A8, A9, A10 |
| T4 | A15, H3, H4, H5, H6 |

Säännöt K3 (admin-oikeuksien anto) ja V1–V6, V8 kuuluvat muihin speksiin.
