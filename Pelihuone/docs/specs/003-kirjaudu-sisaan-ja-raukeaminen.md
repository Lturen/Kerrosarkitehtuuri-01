# 003 – Kirjaudu sisään varaukseen ja varauksen raukeaminen

Lähteet: [Tilaus.md](../Tilaus.md), [Domain.md](../Domain.md). Täydentää speksejä [001-varaa-pelipiste.md](001-varaa-pelipiste.md) ja [002-jarjesta-tapahtuma.md](002-jarjesta-tapahtuma.md).

Tilauksen avoin kysymys: "Miten tunnistetaan onko käyttäjä käyttänyt varauksensa, sanktio tyhjistä varauksista?" Tämä speksi vastaa ensimmäiseen osaan. Sanktiot rajataan pois (ks. Ei-tavoitteet).

## Tavoite

Varauksen tekijä kirjaa itsensä sisään varaukseensa, kun saapuu pelipisteelle. Jos sisäänkirjausta ei tehdä määräajassa, varaus raukeaa ja pelipiste vapautuu muiden käyttöön.

## Oletukset

| # | Oletus | Tila |
|---|---|---|
| O1 | Sisäänkirjaus voidaan tehdä aikaisintaan 10 min ennen varauksen alkua. | Odottaa asiakkaan vahvistusta |
| O2 | Sisäänkirjaus voidaan tehdä viimeistään 15 min varauksen alkamisen jälkeen (raja mukaan lukien). Sen jälkeen varaus raukeaa. | Odottaa asiakkaan vahvistusta |
| O3 | Rauennut varaus vapauttaa pelipisteen jäljellä olevaksi ajaksi, ja sen voi varata muille. | Odottaa asiakkaan vahvistusta |
| O4 | Sisäänkirjauksen tapa (sovelluksen painike, kulkulätkä) ei kuulu tähän speksiin. Speksi kuvaa vain tapahtuman: "käyttäjä X kirjautuu varaukseen Y hetkellä T". | Päätetty |
| O5 | Sisäänkirjattu varaus pitää pelipisteen varattuna varauksen loppuun asti. | Päätetty |
| O6 | Raukeamisesta ei lähetetä ilmoitusta. | Päätetty |
| O7 | Rauennut varaus ei estä käyttäjää tekemään uutta varausta samalle ajalle (V4, V5). | Päätetty |
| O8 | Raukeamista ei suoriteta ajastettuna taustatehtävänä, vaan se päätellään kellosta kyselyhetkellä. Varaus on rauennut, jos sitä ei ole kirjattu sisään ja aika alkamisesta on ylittänyt O2:n rajan. | Päätetty |

### Muutokset Domain.md:hen

Tämä speksi vaati Domain.md:hen seuraavat muutokset, jotka on tehty:

- Varaukselle uusi kenttä: sisäänkirjausaika (tyhjä, jos sisäänkirjausta ei ole).
- Tilat *Käytetty* ja *Käyttämättä* otetaan käyttöön. *Käytetty* = sisäänkirjattu, *Käyttämättä* = rauennut.
- "Vapaana"-laskentaan: sisäänkirjattu varaus varaa pisteen aktiivisen tavoin. Rauennut varaus ei varaa sitä.
- Uudet säännöt:

| # | Sääntö | Paikka |
|---|---|---|
| V10 | Varaukseen voi kirjautua sisään vain sen tekijä. | Service |
| V11 | Sisäänkirjaus on mahdollinen vain aikavälillä alkamisaika − 10 min … alkamisaika + 15 min. | Domain (`Varaus.KirjauduSisaan(nyt)`) |
| V12 | Sisäänkirjaus onnistuu vain aktiiviselle varaukselle, jota ei ole vielä kirjattu sisään. | Domain |
| V13 | Varaus, jota ei ole kirjattu sisään määräajassa, raukeaa (*Käyttämättä*) ja vapauttaa pelipisteen. | Domain (tila lasketaan kellosta) |

## Käyttäjätarinat

- Opiskelijana haluan kirjautua sisään varaukseeni, jotta järjestelmä tietää käyttäväni sen.
- Toisena opiskelijana haluan, että tyhjänä seisova piste vapautuu pian, jotta pääsen pelaamaan.
- Ylläpitäjänä haluan nähdä, mitkä varaukset jäivät käyttämättä, jotta tyhjien varausten määrää voi seurata myöhemmin.

## Hyväksymiskriteerit

### Onnistuneet tilanteet

**A1. Sisäänkirjaus varauksen alkaessa**
- Given opiskelijalla on aktiivinen varaus pisteelle 3 ma 10:00–11:00 ja kello on 10:00
- When hän kirjautuu sisään varaukseen
- Then varauksen tila on *Käytetty* ja sisäänkirjausaika on 10:00 (V11, V12)

**A2. Raja-arvot sallitaan**
- Given opiskelijalla on varaus ma 10:00–11:00
- When hän kirjautuu sisään kello 09:50 (aikaisin sallittu) tai kello 10:15 (viimeinen sallittu hetki)
- Then sisäänkirjaus onnistuu molemmissa (O1, O2, V11)

**A3. Sisäänkirjattu varaus pitää pisteen varattuna**
- Given varaus pisteelle 3 ma 10:00–11:00 on kirjattu sisään ja kello on 10:30
- When kuka tahansa avaa näkymän "vapaana nyt"
- Then piste 3 näkyy varattuna (O5)

**A4. Varaus raukeaa, kun sisäänkirjausta ei tehdä**
- Given opiskelijalla on aktiivinen varaus pisteelle 3 ma 10:00–11:00 eikä sisäänkirjausta ole tehty
- When kello on 10:16
- Then varauksen tila on *Käyttämättä* (V13, O2)

**A5. Raja-arvo: varaus ei ole vielä rauennut**
- Given sama varaus ja sisäänkirjausta ei ole tehty
- When kello on 10:15
- Then varaus on yhä *Aktiivinen* ja sisäänkirjaus on mahdollinen

**A6. Rauennut varaus vapauttaa pisteen**
- Given pisteen 3 varaus 10:00–11:00 on rauennut ja kello on 10:20
- When kuka tahansa avaa näkymän "vapaana nyt"
- Then piste 3 näkyy vapaana (O3)

**A7. Vapautunut piste voidaan varata**
- Given pisteen 3 varaus 10:00–11:00 on rauennut ja kello on 10:20
- When toinen opiskelija varaa pisteen 3 ajalle 10:20–11:00
- Then varaus onnistuu (O3)

**A8. Vapaana tänään raukeamisen jälkeen**
- Given pisteen 3 varaus 10:00–11:00 on rauennut ja kello on 10:20
- When kuka tahansa avaa näkymän "vapaana tänään"
- Then pisteen 3 vapaat ajat alkavat 10:20 (menneisyyttä ei tarjota) ja kestävät sulkemiseen asti

**A9. Rauennut varaus ei estä omaa uutta varausta**
- Given opiskelijan varaus pisteelle 3 ma 10:00–11:00 on rauennut ja kello on 10:20
- When hän varaa pisteen 4 ajalle 10:20–11:00
- Then varaus onnistuu eikä hylätä päällekkäisenä tai ketjutuksena (V4, V5, O7)

**A10. Rauennut varaus näkyy käyttäjän omissa varauksissa**
- Given opiskelijan varaus on rauennut
- When hän avaa omat varauksensa
- Then varaus näkyy tilassa *Käyttämättä* eikä kalenterissa

**A11. Tapahtuma peruu myös sisäänkirjatun varauksen**
- Given opiskelija on kirjattu sisään varaukseen ma 10:00–11:00 ja kello on 10:30
- When henkilökunta luo tapahtuman ma 10:45–14:00
- Then varaus peruuntuu ja opiskelija saa ilmoituksen (002 A3, A4, O6)

### Hylkäykset

Jokainen hylkäys antaa selkeän virheilmoituksen eikä muuta varauksen tilaa.

| # | Given | When | Then | Sääntö |
|---|---|---|---|---|
| H1 | Varaus on ma 10:00–11:00 ja kello on 09:49 | opiskelija kirjautuu sisään | hylätään: liian aikaisin | V11 |
| H2 | Varaus on ma 10:00–11:00 ja kello on 10:16 | opiskelija kirjautuu sisään | hylätään: määräaika ylittyi, varaus on rauennut | V11, V13 |
| H3 | Varaus on jo kirjattu sisään | opiskelija kirjautuu uudelleen | hylätään: sisäänkirjaus on jo tehty | V12 |
| H4 | Varaus on peruttu | opiskelija kirjautuu sisään | hylätään: varaus on peruttu | V12 |
| H5 | Varaus on rauennut | opiskelija kirjautuu sisään | hylätään: varaus on rauennut | V12, V13 |
| H6 | Toisen opiskelijan varaus | eri käyttäjä kirjautuu siihen | hylätään: voi kirjautua vain omaan varaukseen | V10 |
| H7 | Käyttäjä ei ole kirjautunut | yrittää sisäänkirjausta | hylätään: kirjautuminen vaaditaan | K2 |
| H8 | Varausta ei ole olemassa | sisäänkirjaus tunnisteella 999 | hylätään: varausta ei löydy | – |
| H9 | Varaus on jo päättynyt (kello 11:30) | opiskelija kirjautuu sisään | hylätään: varaus on päättynyt | V11 |
| H10 | Rauennut varaus | opiskelija yrittää perua sen | hylätään: varaus ei ole enää peruttavissa | V6 |
| H11 | Sisäänkirjattu varaus on alkanut | opiskelija yrittää perua | hylätään: varaus on jo alkanut | V6 |
| H12 | Kaksi samanaikaista sisäänkirjaus-pyyntöä samaan varaukseen | molemmat saapuvat yhtä aikaa | vain toinen onnistuu, toinen saa virheen | V12 |
| H13 | Varaus raukeaa kello 10:15 ja sisäänkirjaus saapuu 10:15:00 | pyynnöt käsitellään | kellonaika ratkaisee: palvelimen kello määrää, ei käyttäjän laitteen kello | O2 |

## Ei-tavoitteet

Tämä speksi ei kata seuraavia:

- Sanktiot tyhjistä varauksista (varausoikeuden rajoitus, varoitus, maksu). Tilauksessa kysymys on yhä auki. Rauenneet varaukset kuitenkin jäävät tilaan *Käyttämättä*, joten sanktio voidaan lisätä myöhemmin.
- Sisäänkirjauksen tekninen tapa: sovelluksen painike, kulkulätkä tai QR (O4).
- Kulkulätkällä kulku huoneeseen ja oven pääsynhallinta.
- Ilmoitus raukeamisesta tai muistutus ennen varausta (O6).
- Uloskirjautuminen varauksesta. Varaus päättyy ajan loppuessa.
- Varauksen jatkaminen tai aikaisempi päättäminen.
- Ylläpitäjän käsin tekemä sisäänkirjaus toisen puolesta.
- Raportit tai tilastot rauenneista varauksista.
- Tallennustapa ja teknologia.

## Jäljitettävyys

| Sääntö | Kriteerit |
|---|---|
| K2 | H7 |
| V4, V5 | A9 |
| V6 | H10, H11 |
| V10 | H6 |
| V11 | A1, A2, H1, H2, H9 |
| V12 | A1, H3, H4, H5, H12 |
| V13 | A4, A5, A6, A7, A8, H2, H5 |
