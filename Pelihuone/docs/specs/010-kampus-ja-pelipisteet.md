# 010 – Kampus ja pelipisteet

Lähteet: [Tilaus.md](../Tilaus.md), [Domain.md](../Domain.md), [asetukset.md](../asetukset.md). Roolit: [006](006-admin-ja-superadmin.md). Pelit ja pelipisteet: [008](008-pelilista-ja-toivepyynnot.md).

Tilaus: "Tilassa 6 konetta, nindento switch, playstation." ja "Ensi vuonna tila laajenee toiselle kampukselle."

## Tavoite

SuperAdmin luo kampuksen ja sen pelihuoneen laitteineen (pelipisteet) sovelluksessa ja voi myöhemmin muokata kampuksen tietoja ja aukioloaikoja sekä lisätä ja poistaa pelipisteitä. Näin uusi kampus tai uusi laite ei vaadi koodimuutosta eikä käynnistystä uudelleen.

## Oletukset

| # | Oletus | Tila |
|---|---|---|
| O1 | Vain SuperAdmin luo ja muokkaa kampuksia ja lisää ja poistaa pelipisteitä. Admin ei voi. | Päätetty |
| O2 | Kampuksella on yksi pelihuone. Kampus luodaan tiedoilla: nimi, koulu, kaupunki, osoite, huoneen numero, aikavyöhyke ja aukioloajat. Pakollisia ovat nimi, kaupunki ja aikavyöhyke. | Odottaa asiakkaan vahvistusta |
| O3 | Pelipisteellä on numero (kokonaisluku, vähintään 1), tyyppi (PC, Switch tai PlayStation) ja malli (1–100 merkkiä). | Päätetty |
| O4 | Pelipisteen poisto on "pehmeä": poistettu piste ei näy listoissa eikä sitä voi varata, mutta sen menneet varaukset säilyvät. Numero vapautuu uudelleenkäyttöön. | Päätetty |
| O5 | Pelipistettä ei voi poistaa, jos sillä on aktiivisia tulevia tai käynnissä olevia varauksia. Poisto hylätään, eikä varauksia peruta automaattisesti. | Odottaa asiakkaan vahvistusta |
| O6 | Pelipisteen poisto poistaa myös sen peliliitokset ([008](008-pelilista-ja-toivepyynnot.md) O9). | Päätetty |
| O7 | Pelipisteen tyyppiä ei voi muuttaa. Tyypin vaihto tehdään poistamalla piste ja lisäämällä uusi. | Päätetty |
| O8 | Aukioloaikojen muutos koskee vain uusia varauksia ja tapahtumia. Olemassa olevat varaukset ja tapahtumat säilyvät sellaisinaan. | Odottaa asiakkaan vahvistusta |
| O9 | Kampusta ei voi poistaa tässä versiossa. | Päätetty |
| O10 | Ensimmäinen kampus luodaan sovelluksessa: SuperAdmin ([004](004-kayttaja-ja-kirjautuminen.md) O5) kirjautuu ja luo kampuksen. Ennen sitä mikään kampus- tai pelipistetoiminto ei ole käytettävissä. | Päätetty |
| O11 | Aikavyöhyke annetaan luonnissa (IANA-tunnus, esim. `Europe/Helsinki`) eikä sitä voi muuttaa jälkikäteen. | Päätetty |
| O12 | Kampuksen nimi on uniikki (kirjainkoolla ei ole väliä). | Päätetty |
| O13 | Kampuksen ja pelipisteiden muutoksia ei kirjata historiaan. Vain roolimuutokset kirjataan ([006](006-admin-ja-superadmin.md)). | Päätetty |

## Käyttäjätarinat

- SuperAdminina haluan luoda kampuksen ja sen laitteet, jotta järjestelmä on käytössä, kun tila avataan.
- SuperAdminina haluan lisätä ja poistaa laitteita, kun tilaan hankitaan tai siitä poistetaan konsoli tai kone.
- SuperAdminina haluan muuttaa aukioloaikoja, kun tila avataan eri aikoina.

## Hyväksymiskriteerit

### Onnistuneet tilanteet

**A1. SuperAdmin luo kampuksen**
- Given SuperAdmin on kirjautunut eikä kampuksia ole
- When hän luo kampuksen nimellä "Kouvola", koulu "Xamk", kaupunki "Kouvola", aikavyöhyke `Europe/Helsinki` ja aukioloajat ma–pe 08:00–20:00
- Then kampus tallennetaan ja näkyy kampusluettelossa kaikille (C1, C2)

**A2. Kampus ilman pelipisteitä**
- Given SuperAdmin luo kampuksen
- When hän ei lisää pelipisteitä
- Then kampus luodaan ja sillä on tyhjä pelipistelista

**A3. Pelipisteen lisäys**
- Given kampus on olemassa
- When SuperAdmin lisää pelipisteen numero 1, tyyppi PC, malli "Gaming-PC"
- Then piste tallennetaan ja näkyy kampuksen pelipisteissä (C1, C3, C4)

**A4. Tilan laitteet**
- Given kampus on olemassa
- When SuperAdmin lisää pisteet 1–6 (PC), 7 (Switch) ja 8 (PlayStation)
- Then kaikki kahdeksan näkyvät ja ovat varattavissa

**A5. Uusi piste on heti käytössä**
- Given SuperAdmin on lisännyt pelipisteen
- When kuka tahansa avaa "vapaana nyt" tai varaa pisteen
- Then piste näkyy ja on varattavissa ilman uudelleenkäynnistystä

**A6. Pelipisteen poisto**
- Given pisteellä 5 ei ole tulevia tai käynnissä olevia aktiivisia varauksia
- When SuperAdmin poistaa pisteen 5
- Then piste poistuu listoista ja varattavista (C5, O4)

**A7. Poisto säilyttää historian**
- Given pisteellä 5 on menneitä varauksia
- When SuperAdmin poistaa pisteen 5
- Then poisto onnistuu ja menneet varaukset näkyvät yhä varaajien omissa varauksissa

**A8. Numero vapautuu**
- Given piste 5 on poistettu
- When SuperAdmin lisää uuden pisteen numerolla 5
- Then lisäys onnistuu (C3, O4)

**A9. Poisto poistaa peliliitokset**
- Given pisteellä 5 on kaksi peliä
- When pisteen 5 poistetaan
- Then liitokset poistuvat, mutta pelit säilyvät pelilistalla (O6)

**A10. Kampuksen tietojen ja aukioloaikojen muokkaus**
- Given kampus on olemassa
- When SuperAdmin muuttaa aukioloajaksi ma–pe 10:00–18:00
- Then uudet varaukset tarkistetaan uusilla ajoilla ja "vapaana tänään" käyttää niitä

**A11. Vanhat varaukset säilyvät**
- Given varaus on ma 19:00–20:00 ja aukiolo lyhennetään päättymään 18:00
- When muutos tehdään
- Then varaus säilyy aktiivisena (O8)

**A12. Suljettu päivä**
- Given aukioloajoissa ei ole lauantaita
- When kuka tahansa avaa "vapaana nyt" lauantaina
- Then kaikki pisteet ovat tilassa `Closed`

**A13. Toinen kampus**
- Given kampus A on olemassa
- When SuperAdmin luo kampuksen B
- Then molemmat näkyvät luettelossa, ja niiden pelipisteet, varaukset ja tapahtumat ovat toisistaan erillään

**A14. Pelipisteen numero on kampuskohtainen**
- Given kampuksella A on piste 1
- When SuperAdmin lisää pisteen numerolla 1 kampukselle B
- Then lisäys onnistuu

**A15. Kampuksen luku on julkista**
- Given kirjautumaton käyttäjä
- When hän hakee kampusluettelon
- Then näkyvät kampuksen nimi, aukioloajat ja pelipisteet (numero, tyyppi, malli), mutta ei mitään henkilötietoja

### Hylkäykset

Jokainen hylkäys antaa selkeän virheilmoituksen, eikä mitään tallenneta.

| # | Given | When | Then | Sääntö |
|---|---|---|---|---|
| H1 | Käyttäjä on Admin, Henkilökunta tai Opiskelija | yrittää luoda tai muokata kampusta tai lisätä tai poistaa pelipisteen | hylätään: ei oikeutta | C1 |
| H2 | Käyttäjä ei ole kirjautunut | yrittää samaa | hylätään: kirjautuminen vaaditaan | C1 |
| H3 | – | nimi puuttuu, on pelkkiä välilyöntejä tai yli 100 merkkiä | hylätään: virheellinen kenttä `name` | C2 |
| H4 | – | kaupunki puuttuu tai on yli 100 merkkiä | hylätään: virheellinen kenttä `city` | C2 |
| H5 | – | aikavyöhyke ei ole kelvollinen IANA-tunnus (`Mars/Olympus`) | hylätään: virheellinen aikavyöhyke | C2 |
| H6 | – | aukioloajassa avautuu 20:00 ja sulkeutuu 08:00 tai ajat ovat samat | hylätään: virheelliset aukioloajat | C2 |
| H7 | – | samalle viikonpäivälle on kaksi aukioloaikaa | hylätään: virheelliset aukioloajat | C2 |
| H8 | Kampus nimeltä "Kouvola" on olemassa | luodaan kampus nimellä "kouvola" | hylätään: nimi on jo käytössä | C6 |
| H9 | Kampuksella on piste 1 | lisätään toinen piste numerolla 1 | hylätään: numero on jo käytössä | C3 |
| H10 | – | pisteen numero on 0, negatiivinen tai ei ole kokonaisluku | hylätään: virheellinen kenttä `number` | C3 |
| H11 | – | tyyppi on tuntematon (esim. Xbox) tai puuttuu | hylätään: virheellinen kenttä `type` | C4 |
| H12 | – | malli puuttuu tai on yli 100 merkkiä | hylätään: virheellinen kenttä `model` | C4 |
| H13 | Pisteellä on aktiivinen varaus tulevaisuudessa | SuperAdmin poistaa pisteen | hylätään: pisteellä on varauksia, vastaus kertoo niiden määrän | C5, O5 |
| H14 | Pisteellä on sisäänkirjattu varaus käynnissä | SuperAdmin poistaa pisteen | hylätään: pisteellä on varauksia | C5 |
| H15 | Kampusta tai pistettä ei ole olemassa | muokataan, lisätään tai poistetaan tuntemattomalle | hylätään: ei löydy | – |
| H16 | – | kampuksen aikavyöhykettä yritetään muuttaa | hylätään: aikavyöhyke ei ole muokattavissa | O11 |
| H17 | Kaksi SuperAdminia lisää saman numeron samanaikaisesti | molemmat pyynnöt saapuvat yhtä aikaa | vain toinen onnistuu, toinen saa virheen "numero käytössä" | C3 |
| H18 | Opiskelija tekee varauksen samalla hetkellä kun piste poistetaan | molemmat pyynnöt saapuvat yhtä aikaa | joko poisto hylätään (varaus ehti ensin) tai varaus hylätään ("piste ei löydy"), eikä varausta jää poistetulle pisteelle | C5, V1 |
| H19 | – | yritetään poistaa kampus | ei ole toimintoa, pyyntö hylätään | O9 |

## Ei-tavoitteet

Tämä speksi ei kata seuraavia:

- Kampuksen poisto ja deaktivointi (O9).
- Pelipisteen tyypin muokkaus (O7). Poista ja lisää uusi.
- Pelipisteen tilat kuten "rikki" tai "huollossa". Piste on joko olemassa tai poistettu.
- Varausten automaattinen peruutus pelipisteen poistuessa (O5).
- Muutoshistoria kampuksista ja pelipisteistä (O13).
- Huonekartta, pohjakuva ja pelipisteiden sijainti.
- Poikkeukset aukioloajoissa (juhlapäivät, lomat). Aukioloajat ovat viikonpäiväkohtaiset.
- Ylläpitäjän oikeudet (Admin) kampukseen tai pisteisiin (O1).
- Kampusten välinen siirto ja yhteinen käyttäjähallinta eri kampuksille.
- Pelien lisäys pisteelle ([008](008-pelilista-ja-toivepyynnot.md)).
- Tallennustapa ja teknologia.

## Jäljitettävyys

| Sääntö | Kriteerit |
|---|---|
| C1 | A1, A3, H1, H2 |
| C2 | A1, H3, H4, H5, H6, H7 |
| C3 | A3, A8, A14, H9, H10, H17 |
| C4 | A3, H11, H12 |
| C5 | A6, H13, H14, H18 |
| C6 | H8 |
