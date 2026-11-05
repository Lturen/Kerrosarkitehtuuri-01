# 008 – Pelilista ja toivepyynnöt

Lähteet: [Tilaus.md](../Tilaus.md), [Havainnot.md](../Havainnot.md), [Domain.md](../Domain.md), [asetukset.md](../asetukset.md). Roolit: [006](006-admin-ja-superadmin.md). Pelipisteet: [010](010-kampus-ja-pelipisteet.md).

Tilaus: "Järjestelmässä pitää olla lista pelestä." Havainto: "Toivepyyntö peleille järjestelmän ylläpitäjille." Lisäksi käyttäjän pitää voida toivoa tilaan pelejä ja muita asioita ylipäätään.

## Tavoite

Kuka tahansa näkee, mitä pelejä pelipisteillä on. Ylläpitäjä (Admin tai SuperAdmin) ylläpitää pelilistaa. Kirjautunut käyttäjä voi lähettää toivepyynnön lomakkeella: toive uudesta pelistä, uudesta varusteesta tai jostain muusta asiasta tilaan. Ylläpitäjä käsittelee toiveet.

## Oletukset

| # | Oletus | Tila |
|---|---|---|
| O1 | Pelilista näkyy kaikille, myös kirjautumattomille. | Päätetty |
| O2 | Peli kuuluu pelilistaan (nimi ja alusta), ja ylläpitäjä liittää sen yhdelle tai useammalle pelipisteelle. Pelin alustan on vastattava pelipisteen tyyppiä: PC-peli PC:lle, Switch-peli Switchille, PlayStation-peli PlayStationille. | Päätetty |
| O3 | Pelin nimi on 1–100 merkkiä. Sama nimi ja alusta voi olla listalla vain kerran, kirjainkoolla ei ole väliä. Sama nimi eri alustalla on sallittu. | Päätetty |
| O4 | Toivepyynnöllä on kategoria: `Game` (peli), `Equipment` (varuste) tai `Other` (muu). Kategorioita ei voi lisätä sovelluksessa. | Päätetty |
| O5 | Toivepyynnössä on otsikko (1–100 merkkiä). Pelitoiveessa otsikko on pelin nimi ja alusta on pakollinen. Varuste- ja muu-toiveessa kuvaus (1–1000 merkkiä) on pakollinen. Pelitoiveessa kuvaus on valinnainen. Alustaa ei anneta muille kuin pelitoiveille. | Päätetty |
| O6 | Toivepyynnön tila on `Open`, `Approved` tai `Rejected`. Hyväksyntä ei lisää peliä listalle eikä hanki varustetta automaattisesti, vaan ylläpitäjä toimii erikseen. | Odottaa asiakkaan vahvistusta |
| O7 | Käyttäjällä voi olla enintään 5 avointa toivepyyntöä kerrallaan kaikissa kategorioissa yhteensä. | Odottaa asiakkaan vahvistusta |
| O8 | Peliä, joka on jo listalla samalla alustalla, ei voi toivoa. Samaa omaa avointa toivetta (sama kategoria ja otsikko, ja pelissä sama alusta) ei voi tehdä kahdesti. | Päätetty |
| O9 | Käsitelty pyyntö ei palaa avoimeksi. | Päätetty |
| O10 | Pelin poisto listalta poistaa myös sen liitokset pelipisteisiin. Varauksiin tällä ei ole vaikutusta. | Päätetty |
| O11 | Toivepyynnön tekijä näkee omat pyyntönsä ja niiden tilan. Muut käyttäjät eivät näe niitä. Admin ja SuperAdmin näkevät kaikki pyytäjän nimellä. | Päätetty |
| O12 | Otsikko ja kuvaus ovat pelkkää tekstiä (U2:n tapaan). | Päätetty |

## Käyttäjätarinat

- Kävijänä haluan nähdä, mitä pelejä millä pelipisteellä voi pelata, jotta osaan valita pisteen.
- Opiskelijana haluan toivoa tilaan uutta peliä, varustetta tai muuta asiaa, jotta tila kehittyy.
- Ylläpitäjänä haluan ylläpitää pelilistaa ja käsitellä toiveet.

## Hyväksymiskriteerit

### Pelilista

**A1. Pelilistan katselu**
- Given pelipisteellä 1 on pelit "FIFA 25" ja "Counter-Strike 2"
- When kuka tahansa avaa pelipisteen 1 pelit
- Then molemmat näkyvät (O1)

**A2. Suodatus alustan mukaan**
- Given listalla on PC-, Switch- ja PlayStation-pelejä
- When kuka tahansa suodattaa alustalla "Switch"
- Then näkyvät vain Switch-pelit

**A3. Haku nimellä**
- Given listalla on "FIFA 25" ja "Mario Kart"
- When kuka tahansa hakee hakusanalla `fifa`
- Then näkyy "FIFA 25" (kirjainkoolla ei ole väliä)

**A4. Pelin näyttäminen pelipisteittäin**
- Given peli "Mario Kart" on liitetty pisteelle Nintendo Switch
- When kuka tahansa avaa pelin tiedot
- Then näkyvät pelipisteet, joilla peli on

**A5. Admin lisää pelin listalle**
- Given käyttäjä on Admin
- When hän lisää pelin "Mario Kart" alustalle Switch
- Then peli tallennetaan listalle (P1, P5)

**A6. Admin liittää pelin pelipisteelle**
- Given peli "Mario Kart" (Switch) on listalla ja pelipiste Nintendo Switch on olemassa
- When Admin liittää pelin pisteelle
- Then peli näkyy pisteen peleissä (P3)

**A7. Sama nimi eri alustalla**
- Given listalla on "FIFA 25" (PC)
- When Admin lisää "FIFA 25" alustalle PlayStation
- Then lisäys onnistuu (P2)

**A8. Admin poistaa pelin**
- Given peli on listalla ja liitetty kahdelle pisteelle
- When Admin poistaa pelin
- Then peli ja sen liitokset poistuvat, mutta varaukset säilyvät (O10)

**A9. Admin irrottaa pelin pisteeltä**
- Given peli on liitetty pisteelle 1
- When Admin irrottaa sen
- Then peli ei näy enää pisteen 1 peleissä mutta pysyy listalla

### Toivepyynnöt

**A10. Peliä toivotaan**
- Given opiskelija on kirjautunut
- When hän lähettää toiveen kategoria `Game`, otsikko "Hades" ja alusta PC
- Then pyyntö tallentuu tilassa `Open` ja näkyy hänen omissa pyynnöissään (P6)

**A11. Varustetta toivotaan**
- Given opiskelija on kirjautunut
- When hän lähettää toiveen kategoria `Equipment`, otsikko "Toinen ohjain Switchille" ja kuvaus "Kaksinpeliin tarvitaan neljä ohjainta."
- Then pyyntö tallentuu tilassa `Open` (P6, O5)

**A12. Muuta asiaa toivotaan**
- Given opiskelija on kirjautunut
- When hän lähettää toiveen kategoria `Other`, otsikko "Lisää tilaa" ja kuvaus "Tilassa on ahdasta turnauksissa."
- Then pyyntö tallentuu tilassa `Open`

**A13. Pelitoiveessa kuvaus on valinnainen**
- Given opiskelija lähettää pelitoiveen
- When hän ei anna kuvausta
- Then pyyntö hyväksytään (O5)

**A14. Omat pyynnöt**
- Given käyttäjällä on kolme pyyntöä eri kategorioissa
- When hän avaa omat pyyntönsä
- Then näkyvät vain hänen omansa tiloineen (O11)

**A15. Ylläpitäjä näkee kaikki pyynnöt**
- Given eri käyttäjillä on pyyntöjä
- When Admin avaa pyyntölistan
- Then näkyvät kaikki pyytäjän nimellä, uusin ensin, ja listan voi suodattaa kategorian ja tilan mukaan

**A16. Pyynnön hyväksyntä**
- Given pyyntö on `Open`
- When Admin merkitsee sen `Approved`
- Then tila on `Approved`, käsittelijä ja käsittelyaika tallentuvat, eikä peliä lisätä listalle automaattisesti (P7, O6)

**A17. Pyynnön hylkäys**
- Given pyyntö on `Open`
- When Admin merkitsee sen `Rejected`
- Then tila on `Rejected` ja pyytäjä näkee sen omissa pyynnöissään

**A18. Raja-arvo: avoimia pyyntöjä on 4**
- Given käyttäjällä on 4 avointa pyyntöä
- When hän tekee viidennen
- Then se hyväksytään (O7)

**A19. Käsitelty pyyntö vapauttaa kiintiön**
- Given käyttäjällä on 5 avointa pyyntöä ja yksi käsitellään
- When hän tekee uuden
- Then se hyväksytään

**A20. Sama otsikko eri kategoriassa**
- Given käyttäjällä on avoin pelitoive "Hades"
- When hän tekee toiveen kategoria `Other`, otsikko "Hades"
- Then pyyntö hyväksytään (O8)

### Hylkäykset

| # | Given | When | Then | Sääntö |
|---|---|---|---|---|
| H1 | Käyttäjä on Opiskelija tai Henkilökunta | yrittää lisätä, poistaa tai liittää pelin | hylätään: ei oikeutta | P5 |
| H2 | Käyttäjä ei ole kirjautunut | yrittää lisätä pelin tai tehdä toiveen | hylätään: kirjautuminen vaaditaan | P5, P6 |
| H3 | – | pelin nimi puuttuu tai on pelkkiä välilyöntejä | hylätään: nimi on pakollinen | P1 |
| H4 | – | pelin nimi on 101 merkkiä | hylätään: nimi liian pitkä | P1 |
| H5 | – | alustaa ei anneta tai se on tuntematon (esim. "Xbox") | hylätään: alusta on valittava listalta | P1 |
| H6 | Listalla on "FIFA 25" (PC) | Admin lisää "fifa 25" (PC) | hylätään: peli on jo listalla | P2 |
| H7 | Peli "Mario Kart" on alustalla Switch | Admin liittää sen PC-pisteelle 1 | hylätään: alusta ei vastaa pelipisteen tyyppiä | P3 |
| H8 | Peli on jo liitetty pisteelle | Admin liittää sen uudelleen | hylätään: peli on jo pisteellä | P4 |
| H9 | Peliä tai pelipistettä ei ole olemassa | liitetään tuntemattomalla tunnisteella | hylätään: ei löydy | – |
| H10 | – | toiveen otsikko puuttuu tai on pelkkiä välilyöntejä | hylätään: otsikko on pakollinen | P6 |
| H11 | – | toiveen otsikko on 101 merkkiä | hylätään: otsikko liian pitkä | P6 |
| H12 | – | kategoria puuttuu tai on tuntematon | hylätään: virheellinen kenttä `category` | P6 |
| H13 | – | pelitoiveesta puuttuu alusta tai alusta on tuntematon | hylätään: alusta on pakollinen | P6 |
| H14 | – | varuste- tai muu-toiveesta puuttuu kuvaus | hylätään: kuvaus on pakollinen | P6 |
| H15 | – | kuvaus on 1001 merkkiä | hylätään: kuvaus liian pitkä | P6 |
| H16 | – | alusta annetaan varuste- tai muu-toiveelle | hylätään: alusta kuuluu vain pelitoiveelle | P6 |
| H17 | "FIFA 25" (PC) on jo listalla | käyttäjä toivoo "fifa 25" (PC) | hylätään: peli on jo listalla | P6, O8 |
| H18 | Käyttäjällä on avoin pelitoive "Hades" (PC) | hän tekee saman uudelleen | hylätään: sinulla on jo avoin pyyntö tästä | P6, O8 |
| H19 | Käyttäjällä on 5 avointa pyyntöä | tekee kuudennen | hylätään: avoimien pyyntöjen enimmäismäärä täynnä | P6, O7 |
| H20 | Käyttäjä on Opiskelija | yrittää käsitellä pyynnön tai nähdä kaikkien pyynnöt | hylätään: ei oikeutta | P7 |
| H21 | Pyyntö on jo `Approved` tai `Rejected` | Admin yrittää käsitellä sen uudelleen | hylätään: pyyntö on jo käsitelty | P7, O9 |
| H22 | Kaksi ylläpitäjää käsittelee saman pyynnön samanaikaisesti | molemmat pyynnöt saapuvat | vain toinen onnistuu, toinen saa virheen "jo käsitelty" | P7 |
| H23 | Käyttäjä A:n pyyntö | käyttäjä B yrittää nähdä sen | hylätään: pyyntö ei ole B:n omalla listalla | O11 |
| H24 | Kaksi ylläpitäjää lisää saman pelin samanaikaisesti | molemmat pyynnöt saapuvat | vain toinen onnistuu | P2 |

## Ei-tavoitteet

Tämä speksi ei kata seuraavia:

- Pelien kansikuvat, kuvaukset, ikärajat ja arvostelut.
- Hyväksytyn toiveen automaattinen toteutus (pelin lisäys listalle, varusteen hankinta) (O6).
- Ilmoitus pyytäjälle siitä, että toive on käsitelty.
- Toiveiden äänestys, tykkäykset ja kommentit.
- Uusien kategorioiden luonti sovelluksessa (O4).
- Liitetiedostot ja kuvat toiveeseen.
- Pelin valinta varausta tehtäessä. Varaus tehdään pelipisteelle, ei pelille ([001](001-varaa-pelipiste.md)).
- Pelien versiot, lisäosat ja lisenssit.
- Toivepyynnön muokkaus ja peruutus tekijän toimesta.
- Pelien tuonti tiedostosta.
- Vikailmoitukset (rikkinäinen laite). Ne ovat oma aiheensa, ja toivepyyntö ei ole sitä varten.
- Tallennustapa ja teknologia.

## Jäljitettävyys

| Sääntö | Kriteerit |
|---|---|
| P1 | A5, H3, H4, H5 |
| P2 | A7, H6, H24 |
| P3 | A6, H7 |
| P4 | H8 |
| P5 | A5, H1, H2 |
| P6 | A10, A11, A12, A13, A18, A20, H2, H10, H11, H12, H13, H14, H15, H16, H17, H18, H19 |
| P7 | A16, H20, H21, H22 |
