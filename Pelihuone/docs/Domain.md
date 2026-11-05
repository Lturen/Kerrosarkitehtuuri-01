# Pelihuone – Domain

Domain-malli kuvaa luokat ja liiketoimintasäännöt riippumatta tallennustavasta.
Kielen (FI/EN), ulkoasun (Xamkin värit, logot) ja fyysisten asioiden (puhdistusliinat, wifi) kohdat kuuluvat UI:hin, eivät tähän.

## Sanasto

| Sana | Koodissa | Yksi lause |
|---|---|---|
| **Käyttäjä** | `User` | Henkilö, joka kirjautuu koulun sähköpostilla ja jolla on rooli (opiskelija, henkilökunta, admin, superadmin). |
| **Kampus** | `Campus` | Koulun toimipiste, jolla on pelihuone, pelipisteet ja aukioloajat. |
| **Pelipiste** | `GameStation` | Yksittäinen varattava piste (PC, Switch tai PlayStation), jolla on numero ja lista peleistä. |
| **Peli** | `Game` | Pelipisteellä pelattavissa oleva peli, jolla on nimi ja alusta. |
| **Varaus** | `Booking` | Yhden käyttäjän aikaväli yhdellä pelipisteellä, jonka voi perua ennen alkua. |
| **Tapahtuma** | `RoomEvent` | Henkilökunnan järjestämä tilaisuus, joka varaa koko kampuksen tilan eikä salli yksittäisvarauksia. |
| **Aikaväli** | `TimeSlot` | Alkamis- ja päättymisaika, jonka kesto on 30 min – 4 h ja joka mahtuu aukioloaikojen sisään. |
| **Aukioloaika** | `OpeningHours` | Kampuksen viikonpäiväkohtainen aukeamis- ja sulkeutumisaika. |
| **Sähköposti** | `Email` | Koulun sähköpostiosoite (`@xamk.fi` tai `@edu.xamk.fi`), jolla käyttäjä tunnistetaan. |
| **Ilmoitus** | `Notification` | Käyttäjälle lähetetty viesti varauksen peruuntumisesta tai koko päivän varauksesta. |
| **Uutinen** | `NewsItem` | Ylläpitäjän etusivulle julkaisema pelitilan uutinen. |
| **Toivepyyntö** | `Wish` | Käyttäjän ylläpitäjille esittämä toive uudesta pelistä, varusteesta tai muusta asiasta. |
| **Kirjautumiskoodi** | `LoginCode` | Sähköpostiin lähetetty kertakäyttöinen koodi, jolla käyttäjä todistaa omistavansa sähköpostin. |
| **Istunto** | `Session` | Käyttäjän kirjautumisen jälkeinen 30 päivän voimassaolo, jonka voi mitätöidä uloskirjautumisella. |
| **Roolimuutos** | `RoleChange` | Muuttumaton kirjaus siitä, kuka antoi tai poisti kenenkin roolin ja milloin. |
| **Vapaana** | `IsFree` | Laskettu tieto: kampus auki, ei Tapahtumaa eikä aktiivista Varausta nykyhetkellä. Ei tallenneta. |

Valinnat: asiakas puhuu "pelipisteestä", joten `Pelikone`-nimi vaihdettiin siihen, koska tilassa on myös Switch ja PlayStation. Tunnisteet ovat koodissa englanniksi, kurssin tapaan.

## Luokat

### Käyttäjä
- Id
- Nimi
- Sähköposti (uniikki)
- Puhelinnumero
- KulkulätkäId
- Rooli (Opiskelija | Henkilökunta | Admin | SuperAdmin)

### Kampus
SuperAdmin luo kampuksen sovelluksessa (speksi 010).
- Id
- Nimi (uniikki)
- Koulu
- Kaupunki
- Osoitetiedot
- Pelihuoneen numero
- Aikavyöhyke (IANA-tunnus, ei muokattavissa luonnin jälkeen)
- Aukioloajat (lista: viikonpäivä, aukeaa, sulkeutuu; päivä, jota ei ole listassa, on suljettu)
- Pelipisteet (lista: Pelipiste)

### Pelipiste
Yksittäinen varattava piste (esim. kone 1–6, Nintendo Switch, PlayStation).
- Id
- Numero (näytetään varauksessa)
- Malli
- Tyyppi (PC | Switch | PlayStation)
- Kampus
- Pelit (lista: Peli)
- Poistettu (aika, tyhjä jos ei ole poistettu; poistettu piste ei näy eikä ole varattavissa, menneet varaukset säilyvät)

### Peli
- Id
- Nimi
- Alusta

### Varaus
Yhden käyttäjän varaus yhdelle pelipisteelle.
- Id
- Käyttäjä
- Pelipiste (kampus tulee pelipisteen kautta)
- Alkaa
- Päättyy
- Kesto (laskettu: Päättyy − Alkaa)
- Sisäänkirjausaika (tyhjä, jos sisäänkirjausta ei ole tehty)
- Tila (Aktiivinen | Peruttu | Käytetty | Käyttämättä)
  - *Aktiivinen*: varaus on tehty, sisäänkirjausta ei ole tehty eikä määräaika ole ylittynyt.
  - *Käytetty*: varaukseen on kirjauduttu sisään.
  - *Käyttämättä*: **laskettu tila.** Varausta ei ole kirjattu sisään ja alkamisesta on kulunut yli 15 min. Ei tallenneta, vaan päätellään kellosta kyselyhetkellä (speksi 003, O8).
  - *Peruttu*: käyttäjä tai Tapahtuma on perunut varauksen.

### Tapahtuma
Henkilökunnan järjestämä tapahtuma, joka varaa koko tilan.
- Id
- Järjestäjä (Käyttäjä, rooli Henkilökunta tai ylempi)
- Kampus
- Nimi
- Alkaa
- Päättyy

### Ilmoitus
- Id
- Vastaanottaja (Käyttäjä)
- Tyyppi (VarausPeruttuTapahtumanVuoksi | TilaVarattuKokoPäiväksi)
- Viesti
- Lähetetty

### Uutinen
- Id
- Otsikko
- Sisältö
- Julkaistu
- Muokattu (tyhjä, jos ei ole muokattu)
- Kirjoittaja (Käyttäjä, rooli Admin tai SuperAdmin)

### Toivepyyntö
Pyyntö uudesta pelistä, varusteesta tai muusta asiasta ylläpitäjille.
- Id
- Käyttäjä
- Kategoria (Peli | Varuste | Muu)
- Otsikko (pelitoiveessa pelin nimi)
- Kuvaus (pakollinen Varusteelle ja Muulle, valinnainen Pelille)
- Alusta (vain Peli)
- Luotu
- Tila (Avoin | Hyväksytty | Hylätty)
- Käsittelijä (Käyttäjä, tyhjä jos avoin)
- Käsitelty (aika, tyhjä jos avoin)

### Kirjautumiskoodi
- Id
- Sähköposti
- Koodin tiiviste (alkuperäistä koodia ei tallenneta)
- Luotu
- Vanhenee (Luotu + 10 min)
- Yrityksiä (väärät vahvistusyritykset)
- Tila (Voimassa | Käytetty | Mitätöity)

### Istunto
- Id
- Käyttäjä
- Luotu
- Vanhenee (Luotu + 30 päivää)
- Mitätöity (aika, tyhjä jos ei ole)

### Roolimuutos
- Id
- Muuttaja (Käyttäjä)
- Kohde (Käyttäjä)
- Vanha rooli
- Uusi rooli
- Aika

## Liiketoimintasäännöt

Paikka-sarake kertoo, missä kerroksessa sääntö valvotaan:
- **Domain** = entiteetti tai value object (sääntö pätee aina, tallennustavasta riippumatta)
- **Service** = sovelluslogiikka (tarvitsee dataa useammasta entiteetistä tai repositorysta)
- **UI** = vain käyttöliittymän validointi (ei ainoa suoja)
- **DB** = lisäksi tietokannan constraint (esim. uniikki-indeksi) turvaverkkona

### Käyttäjä
| # | Sääntö | Paikka | Syy |
|---|---|---|---|
| K1 | Sähköposti on uniikki. | Service + DB | Tarvitsee haun kaikista käyttäjistä; DB-indeksi estää kilpailutilanteen. |
| K2 | Sähköpostin pääte on `@xamk.fi` tai `@edu.xamk.fi`. Tarkistus päätteestä, ei `contains`. | Domain (VO `Sahkoposti`) | Asiakas: kirjautuminen koulun sähköpostilla. `contains` hyväksyisi myös vääriä osoitteita. |
| K3 | Vain SuperAdmin voi antaa admin-oikeuksia. | Service | Tarvitsee tiedon toimijasta ja kohteesta; asiakkaan vaatimus. |
| K4 | Vain Henkilökunta tai ylempi voi luoda Tapahtuman. | Service | Asiakas: henkilökunta järjestää tapahtumat. |
| K5 | Kirjautumiskoodi on voimassa 10 min lähetyksestä (raja mukaan lukien). | Domain (`Kirjautumiskoodi.Tarkista`) | Tarvitsee vain koodin oman luontiajan ja kellonajan. |
| K6 | Kirjautumiskoodi on kertakäyttöinen, ja sähköpostille on voimassa vain uusin koodi. | Domain + Service (+ DB-tarkistus) | Käyttö ja mitätöinti kuuluvat koodille. Edellisen koodin mitätöinti tarvitsee repositoryn. Kilpailutilanne (kaksi samanaikaista vahvistusta) vaatii DB-tason suojan. |
| K7 | Kirjautumiskoodilla on enintään 5 vahvistusyritystä. Viidennen väärän jälkeen koodi mitätöidään. | Domain | Tarvitsee vain koodin oman yrityslaskurin. |
| K8 | Uuden koodin pyyntö: vähintään 60 s edellisestä pyynnöstä ja enintään 5 pyyntöä tunnissa samalle sähköpostille. | Service | Tarvitsee aiemmat pyynnöt repositorystä. Estää sähköpostin spämmäyksen. |
| K9 | Käyttäjän alkurooli annetaan sähköpostin päätteestä (`@edu.xamk.fi` → Opiskelija, `@xamk.fi` → Henkilökunta). SuperAdmin-roolin saa vain asetuksiin merkitty sähköposti. | Domain (VO `Sahkoposti`) + Service | Päätteen tulkinta kuuluu VO:lle. Asetuslistan lukeminen kuuluu käyttötapaukselle. |
| K10 | Istunto on voimassa 30 päivää ja mitätöitävissä uloskirjautumisella. Rooli luetaan käyttäjätiedoista jokaisella pyynnöllä. | Domain (`Istunto`) + Service | Voimassaolo ja mitätöinti kuuluvat istunnolle. Roolin haku vaatii käyttäjärepositoryn. |
| K11 | Kirjautumiskoodi tallennetaan vain tiivisteenä. | Service + Infrastructure | Tiivisteen laskenta on tekninen asia, mutta sääntö kuuluu käyttötapaukselle. |
| K12 | SuperAdmin-roolia ei voi antaa eikä poistaa sovelluksessa. Se tulee vain asetuksista (K9). Jos sähköposti poistuu asetuksista, rooli palautuu alkurooliin. | Service | Tarvitsee asetukset ja toimijan. Estää virheen, jossa viimeinen SuperAdmin poistaisi itsensä. |
| K13 | Admin-roolin voi antaa vain olemassa olevalle käyttäjälle, jolla sitä ei vielä ole, ja poistaa vain Adminilta. Poiston jälkeen rooli on päätteen mukainen alkurooli (K9). Rooleja Henkilökunta ja Opiskelija ei aseteta käsin. | Service (+ DB-tarkistus) | Tarvitsee kohdekäyttäjän ja toimijan. Kilpailutilanne (kaksi samanaikaista antoa) vaatii DB-tason suojan. |
| K14 | Jokainen roolin muutos kirjataan Roolimuutokseen, eikä kirjausta voi muokata tai poistaa. | Service + Domain | Jäljitettävyys. Muuttumattomuus kuuluu entiteetille, kirjaaminen käyttötapaukselle. |
| K15 | Admin-sivustolle pääsee Admin tai SuperAdmin. Käyttäjälistaan, roolien hallintaan, roolimuutoshistoriaan sekä kampusten ja pelipisteiden hallintaan pääsee vain SuperAdmin. | Service | Tarvitsee toimijan roolin joka pyynnöllä (K10). |

### Varaus
| # | Sääntö | Paikka | Syy |
|---|---|---|---|
| V1 | Samaa pelipistettä ei voi varata päällekkäisiin aikoihin. | Service (+ DB-tarkistus) | Asiakas: ehdoton sääntö. Tarvitsee muut varaukset repositorystä; kilpailutilanne vaatii DB-tason suojan. |
| V2 | Varaus on kampuksen aukioloaikojen sisällä. | Domain (Kampus tai VO `Aukioloaika` tarkistaa Aikavälin) | Asiakas: ehdoton sääntö. Aukioloajat kuuluvat kampukselle, ei tallennukseen. |
| V3 | Kesto 30 min – 4 h. | Domain (VO `Aikavali`) | Asiakas: ehdoton sääntö (yläraja). Tarvitsee vain varauksen omat tiedot. |
| V4 | Käyttäjällä ei kahta päällekkäistä varausta. Eri päiville saa varata useita. | Service | Asiakas: kahta konetta ei voi varata samaan aikaan. Tarvitsee käyttäjän muut varaukset. |
| V5 | Ketjutusta ei sallita. | Service | Asiakas. Tarkka määritelmä auki (ks. avoimet kysymykset). |
| V6 | Peruutus vain ennen varauksen alkua. | Domain (`Varaus.Peru(nyt)`) | Asiakas: ehdoton sääntö. Tarvitsee vain varauksen alkuajan ja kellonajan. |
| V7 | Varausta ei voi tehdä Tapahtuman ajalle. | Service | Asiakas: tapahtuman aikana ei yksittäisvarauksia. Tarvitsee tapahtumat repositorystä. |
| V8 | Varauksessa on ilmoitettava pelipisteen numero. | Domain + UI | Havainto: koneet numeroitu. Ilman pelipistettä varaus ei ole kelvollinen. |
| V9 | Varauksen voi perua vain sen tekijä. | Service | Tarvitsee tiedon toimijasta ja varauksen omistajasta. Estää toisen käyttäjän varauksen perumisen. |
| V10 | Varaukseen voi kirjautua sisään vain sen tekijä. | Service | Tarvitsee tiedon toimijasta ja varauksen omistajasta (kuten V9). |
| V11 | Sisäänkirjaus on mahdollinen vain aikavälillä Alkaa − 10 min … Alkaa + 15 min. | Domain (`Varaus.KirjauduSisaan(nyt)`) | Tarvitsee vain varauksen alkuajan ja kellonajan. Tilauksen kysymys käytön tunnistamisesta; raja-arvot ovat oletuksia (speksi 003). |
| V12 | Sisäänkirjaus onnistuu vain Aktiiviselle varaukselle, jota ei ole jo kirjattu sisään. | Domain | Peruttu, rauennut ja jo sisäänkirjattu varaus ei voi saada uutta sisäänkirjausta. |
| V13 | Varaus, jota ei ole kirjattu sisään määräajassa (Alkaa + 15 min), raukeaa tilaan Käyttämättä ja vapauttaa pelipisteen jäljellä olevaksi ajaksi. Rauennut varaus ei estä käyttäjän uutta varausta (V4, V5). | Domain (tila lasketaan kellosta) | Tila muuttuu ajan kuluessa ilman tapahtumaa, joten sitä ei tallenneta. |
| V14 | Varaus ei voi alkaa menneisyydessä eikä olla yli 14 päivän päässä (ennakkovarausaika). | Domain (`Booking.Create(slot, now, policy)`) | Tarvitsee vain varauksen aikavälin, kellonajan ja asetuksen, joka annetaan parametrina (speksi 001 H15 ja H16). |

### Tapahtuma
| # | Sääntö | Paikka | Syy |
|---|---|---|---|
| T1 | Tapahtuma varaa koko kampuksen tilan. | Domain | Asiakas: henkilökunta voi varata koko tilan. |
| T2 | Tapahtuman luonti peruu päällekkäiset varaukset ja lähettää ilmoituksen (VarausPeruttuTapahtumanVuoksi). | Service | Asiakas: opiskelijalle ilmoitus. Koskee useaa entiteettiä ja ilmoituspalvelua. |
| T3 | Koko päivän tapahtumasta ilmoitus kaikille koulun sähköpostin käyttäjille (TilaVarattuKokoPäiväksi). | Service | Asiakas. Tarvitsee käyttäjälistan ja ilmoituspalvelun. |
| T4 | Tapahtuma on aukioloaikojen sisällä. | Domain (kuten V2) | Sama syy kuin V2: varaus ei voi ylittää aukioloaikoja. |
| T5 | Samalle kampukselle ei voi luoda päällekkäisiä Tapahtumia. | Service (+ DB-tarkistus) | Tapahtuma varaa koko tilan (T1), joten kaksi samanaikaista tapahtumaa olisi ristiriita. Tarvitsee muut tapahtumat repositorystä; kilpailutilanne vaatii DB-tason suojan. |

### Kampus ja pelipisteet
| # | Sääntö | Paikka | Syy |
|---|---|---|---|
| C1 | Vain SuperAdmin voi luoda ja muokata kampuksia sekä lisätä ja poistaa pelipisteitä. | Service | Asiakas: SuperAdmin hallinnoi tilaa. Tarvitsee toimijan roolin (K10). |
| C2 | Kampuksella on nimi (1–100 merkkiä), kaupunki (1–100 merkkiä) ja kelvollinen aikavyöhyke. Aukioloajoissa on enintään yksi rivi per viikonpäivä, ja aukeamisaika on ennen sulkeutumisaikaa. Aikavyöhykettä ei voi muuttaa luonnin jälkeen. | Domain (`Campus.Create`, VO `Aukioloaika`) | Tarvitsee vain kampuksen omat tiedot. |
| C3 | Pelipisteen numero on kokonaisluku vähintään 1 ja uniikki kampuksella poistamattomien pisteiden kesken. | Domain (`Campus.AddStation`) + DB | Kampus omistaa pistelistansa. Kilpailutilanne (kaksi samanaikaista lisäystä) vaatii DB-tason suojan. |
| C4 | Pelipisteellä on tyyppi (PC, Switch tai PlayStation) ja malli (1–100 merkkiä). Tyyppiä ei voi muuttaa. | Domain | Tyyppi sitoo säännön P3. |
| C5 | Pelipistettä ei voi poistaa, jos sillä on aktiivisia tulevia tai käynnissä olevia varauksia. Poisto on pehmeä ja poistaa pisteen peliliitokset. | Service | Tarvitsee varaukset repositorystä. Kilpailutilanne varauksen kanssa vaatii saman yksikön (transaktion). |
| C6 | Kampuksen nimi on uniikki (kirjainkoolla ei ole väliä). | Service + DB | Tarvitsee muut kampukset. DB-indeksi estää kilpailutilanteen. |

### Uutinen
| # | Sääntö | Paikka | Syy |
|---|---|---|---|
| U1 | Vain Admin tai SuperAdmin voi julkaista, muokata ja poistaa uutisia. | Service | Asiakas: ylläpitäjä ylläpitää etusivun uutisia. |
| U2 | Otsikko on 1–100 merkkiä ja sisältö 1–5000 merkkiä. Sisältö on pelkkää tekstiä. | Domain | Tarvitsee vain uutisen omat tiedot. Pelkkä teksti estää HTML-injektion. |
| U3 | Julkaisuaika ja kirjoittaja asetetaan palvelimella. Muokkaus päivittää vain Muokattu-ajan. | Domain + Service | Asiakas ei voi väärentää tietoja. Aika tulee kellosta. |
| U4 | Etusivulla näkyy enintään 5 uusinta uutista, uusin ensin. | Service (johdettu) | Näkymä lasketaan kyselyhetkellä. |

### Peli ja toivepyyntö
| # | Sääntö | Paikka | Syy |
|---|---|---|---|
| P1 | Pelillä on nimi (1–100 merkkiä) ja alusta (PC, Switch tai PlayStation). | Domain | Tarvitsee vain pelin omat tiedot. |
| P2 | Sama nimi ja alusta voi olla listalla vain kerran. Kirjainkoolla ei ole väliä. | Service (+ DB) | Tarvitsee muut pelit repositorystä, ja kilpailutilanne vaatii DB-tason suojan. |
| P3 | Peli voi olla vain pelipisteellä, jonka tyyppi vastaa pelin alustaa. | Domain (`Pelipiste.LisaaPeli`) | Pelipiste tuntee oman tyyppinsä, joten sääntö ei tarvitse muuta dataa. |
| P4 | Samaa peliä ei voi liittää samalle pelipisteelle kahdesti. | Domain | Pelipiste omistaa pelilistansa. |
| P5 | Vain Admin tai SuperAdmin voi lisätä ja poistaa pelejä ja liittää niitä pelipisteisiin. | Service | Tarvitsee toimijan roolin. |
| P6 | Toivepyynnössä on kategoria (Peli, Varuste tai Muu) ja otsikko (1–100 merkkiä). Pelitoiveessa alusta on pakollinen, ja sitä ei anneta muille kategorioille. Varuste- ja Muu-toiveessa kuvaus (1–1000 merkkiä) on pakollinen. Peliä, joka on jo listalla, ei voi toivoa. Samaa omaa avointa toivetta (sama kategoria, otsikko ja pelissä alusta) ei voi tehdä kahdesti. Avoimia toiveita on enintään 5 per käyttäjä. | Domain (kentät) + Service | Kentät kuuluvat entiteetille. Muut ehdot tarvitsevat pelilistan ja käyttäjän muut pyynnöt. |
| P7 | Vain Admin tai SuperAdmin käsittelee toivepyynnön (Hyväksytty tai Hylätty). Käsitelty pyyntö ei palaa avoimeksi. | Domain (`Wish.Handle`) + Service | Tilasiirtymä kuuluu entiteetille, oikeus käyttötapaukselle. |

### Kalenteri
| # | Sääntö | Paikka | Syy |
|---|---|---|---|
| N1 | Valittu aikaväli on enintään 31 päivää, ja alku ei ole lopun jälkeen. | Service | Estää liian raskaan kyselyn. |
| N2 | Kalenterissa näkyvät vain Aktiiviset ja Käytetyt varaukset ja Tapahtumat. Peruttuja ja rauenneita ei näytetä. | Service (johdettu) | Näkymä lasketaan kyselyhetkellä. |
| N3 | Muiden varaajien nimiä ei näytetä. Oma varaus merkitään omaksi. Admin ja SuperAdmin näkevät varaajan nimen. | Service | Tietosuoja. Tarvitsee toimijan ja roolin. |

## Value objectit

| Käsite | Päätös | Perustelu |
|---|---|---|
| `Sahkoposti` | **VO** | Sisältää validoinnin (K2) ja vertailu on arvon perusteella. Kapseloi säännön yhteen paikkaan. |
| `Aikavali` (Alkaa + Päättyy) | **VO** | Alku ja loppu kuuluvat aina yhteen. Sisältää keston (V3), päällekkäisyystarkistuksen (V1, V4, V7) ja aukioloaikavertailun (V2). Käytetään sekä Varauksessa että Tapahtumassa. |
| `Aukioloaika` (viikonpäivä, aukeaa, sulkeutuu) | **VO** | Ei omaa identiteettiä, vertailu arvon perusteella. Kampus omistaa listan niistä. |
| `PelipisteenNumero` | **Primitiivi (int)** | Ei omia sääntöjä toistaiseksi. VO vasta, jos numeroinnille tulee sääntöjä. |
| `KulkulatkaId` | **Primitiivi (string)** | Vain tunniste, ei logiikkaa tässä vaiheessa. |
| `Kesto` | **Johdettu** (`Aikavali.Kesto`) | Ei tallenneta erikseen, jottei se voi ristiriitaistua aikavälin kanssa. |

Entiteetit (oma identiteetti, elinkaari): Käyttäjä, Kampus, Pelipiste, Peli, Varaus, Tapahtuma, Ilmoitus, Uutinen, Toivepyyntö, Kirjautumiskoodi, Istunto, Roolimuutos.

## Johdetut näkymät

Näitä ei tallenneta, vaan ne lasketaan kyselyhetkellä.

### Pelipiste vapaana nyt
Syöte: kampus, nykyhetki. Pelipiste on **vapaa**, jos kaikki ovat tosia:
1. Kampus on auki nykyhetkellä (Aukioloaika).
2. Kampuksella ei ole aktiivista Tapahtumaa, joka kattaa nykyhetken.
3. Pelipisteellä ei ole Varausta, jonka Aikavali kattaa nykyhetken ja jonka Tila on Aktiivinen tai Käytetty. Peruttu ja Käyttämättä (rauennut) varaus ei varaa pistettä.

Muuten pelipiste on **varattu** (varaus tai tapahtuma) tai **suljettu** (kampus kiinni).

### Pelipiste vapaana tänään
Syöte: kampus, päivä. Palauttaa pelipisteittäin vapaat aikavälit: aukioloaika vähennettynä aktiivisilla ja käytetyillä varauksilla ja tapahtumilla. Rauenneen varauksen aika on vapaata. Menneisyyttä ei tarjota. Jos päivälle osuu koko päivän Tapahtuma, kaikki pelipisteet ovat varattuja koko päivän.

### Kalenterinäkymä
Päivän/viikon aktiiviset ja käytetyt Varaukset ja Tapahtumat kampuksittain. Peruttuja ja rauenneita ei näytetä.

**Miksi laskettu:** tila muuttuu ajan kuluessa ilman tapahtumaa (varaus alkaa tai päättyy), joten tallennettu "vapaa"-lippu vanhenisi. Näin sääntö ei myöskään ole kiinni tallennustavasta, mikä oli asiakkaan vaatimus.

## Avoimet kysymykset (asiakkaalle)
- Mitkä ovat aukioloajat? Ovatko ne päiväkohtaisia ja kampuskohtaisia?
- Mitä ketjutus tarkoittaa tarkasti (peräkkäiset varaukset samalle henkilölle/koneelle)?
- Kuinka pitkälle eteenpäin voi varata?
- Onko sisäänkirjauksen aikaikkuna (10 min ennen, 15 min jälkeen) sopiva? Miten sisäänkirjaus tehdään (sovelluksen painike, kulkulätkä)?
- Mikä on sanktio tyhjistä varauksista (rauenneet varaukset)? Rajattu pois speksistä 003.
- Varaako tapahtuma aina kaikki kampuksen pelipisteet?
- Onko istunnon pituus 30 päivää sopiva? Riittääkö sähköpostikoodi ilman salasanaa (ks. [ADR 0002](adr/0002-kirjautuminen-sahkopostikoodilla.md))?
- Kuuluuko oven pääsynhallinta (kulkulätkä) tähän järjestelmään vai vain aukioloaikojen noudattaminen?
