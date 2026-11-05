# 005 – Kirjautuminen sähköpostikoodilla

Lähteet: [Tilaus.md](../Tilaus.md), [Domain.md](../Domain.md), [asetukset.md](../asetukset.md), [ADR 0002](../adr/0002-kirjautuminen-sahkopostikoodilla.md). Täydentää speksiä [004-kayttaja-ja-kirjautuminen.md](004-kayttaja-ja-kirjautuminen.md): 004 kuvaa, kuka saa tilin ja roolin, tämä speksi kuvaa, miten käyttäjä todistaa olevansa sähköpostin haltija.

## Tavoite

Käyttäjä todistaa koulun sähköpostinsa omistuksen sähköpostiin lähetetyllä kertakäyttöisellä koodilla. Onnistuneesta vahvistuksesta käyttäjä saa istunnon, joka kestää pitkään, joten koodia ei tarvita jokaisella käyttökerralla. Salasanoja ei ole.

## Oletukset

| # | Oletus | Tila |
|---|---|---|
| O1 | Koodi on 6 numeroa. | Päätetty |
| O2 | Koodi on voimassa 10 min lähetyshetkestä, raja mukaan lukien. | Päätetty |
| O3 | Koodilla on enintään 5 vahvistusyritystä. Viidennen väärän yrityksen jälkeen koodi mitätöidään. | Päätetty |
| O4 | Uuden koodin voi pyytää aikaisintaan 60 s edellisen pyynnön jälkeen ja enintään 5 kertaa tunnissa samalle sähköpostille. | Päätetty |
| O5 | Uusi koodi mitätöi saman sähköpostin edellisen koodin. Voimassa on aina enintään yksi koodi per sähköposti. | Päätetty |
| O6 | Istunto on voimassa 30 päivää. Uloskirjautuminen mitätöi sen heti. | Odottaa asiakkaan vahvistusta |
| O7 | Pyyntövastaus on sama riippumatta siitä, onko sähköpostille jo tiliä. Näin vastauksesta ei näe, ketkä ovat käyttäjiä. Poikkeus: uuden käyttäjän nimi pyydetään vahvistusvaiheessa (H12), joten tämä paljastaa, että tiliä ei vielä ole. Tämä hyväksytään. | Päätetty |
| O8 | Rooli luetaan käyttäjätiedoista jokaisella pyynnöllä, ei istunnosta. Roolin muutos tulee voimaan heti ilman uutta kirjautumista. | Päätetty |
| O9 | Koodia ei koskaan palauteta API:n vastauksessa eikä kirjata lokiin tuotantotilassa. Kehitystilassa koodi saa kirjoittaa konsoliin, jotta oikeaa sähköpostia ei tarvita. | Päätetty |
| O10 | Koodi tallennetaan vain tiivisteenä. Alkuperäistä koodia ei voi lukea tallennuksesta. | Päätetty |
| O11 | Sähköpostin lähetys tehdään rajapinnan kautta ([arkkitehtuuri.md](../arkkitehtuuri.md)). Aika tulee palvelimen kellosta. | Päätetty |
| O12 | Viestin kieli on suomi. Kielivalinta kuuluu UI:hin. | Odottaa asiakkaan vahvistusta |

## Käyttäjätarinat

- Käyttäjänä haluan saada sähköpostiini koodin, jotta voin todistaa olevani koulun sähköpostin haltija.
- Käyttäjänä haluan pysyä kirjautuneena pitkään, jotta en syötä koodia joka kerta.
- Ylläpitäjänä haluan, ettei kukaan voi esiintyä toisena arvaamalla koodin tai kirjautumalla toisen osoitteella.

## Hyväksymiskriteerit

### Onnistuneet tilanteet

**A1. Koodin pyyntö**
- Given kello on 10:00 ja käyttäjä antaa osoitteen `matti@edu.xamk.fi`
- When hän pyytää koodia
- Then osoitteeseen lähetetään 6-numeroinen koodi, joka on voimassa 10:10 asti, ja vastaus kertoo vain, että koodi on lähetetty (K5, O1, O9)

**A2. Vahvistus onnistuu**
- Given käyttäjälle `matti@edu.xamk.fi` on tilattu koodi 10:00
- When hän syöttää oikean koodin kello 10:03
- Then hän saa istunnon, joka on voimassa 30 päivää, ja koodi on käytetty (K6, K10)

**A3. Uusi käyttäjä vahvistaa nimellä**
- Given sähköpostille ei ole tiliä ja koodi on tilattu
- When hän syöttää oikean koodin ja nimen "Matti Meikäläinen"
- Then tili luodaan roolilla päätteen mukaan (004 A1, A2) ja hän on kirjautunut

**A4. Raja-arvo: koodi on voimassa viimeiseen hetkeen**
- Given koodi on lähetetty 10:00
- When käyttäjä syöttää oikean koodin kello 10:10:00
- Then vahvistus onnistuu (O2)

**A5. Uusi koodi mitätöi vanhan**
- Given koodi on lähetetty 10:00 ja käyttäjä pyytää uuden 10:02
- When hän syöttää vanhan koodin 10:03
- Then vahvistus hylätään, ja uuden koodin syöttäminen onnistuu (K6, O5)

**A6. Vastaus ei paljasta tilin olemassaoloa**
- Given osoite A on olemassa oleva käyttäjä ja osoite B on uusi, molemmat kelvollisia koulun osoitteita
- When molemmille pyydetään koodi
- Then pyyntöjen vastaukset ovat samat (O7)

**A7. Istunto tunnistaa käyttäjän**
- Given käyttäjällä on voimassa oleva istunto
- When hän tekee pyynnön, joka vaatii kirjautumisen, esim. varauksen (001)
- Then pyyntö tunnistetaan hänen nimiinsä

**A8. Roolin muutos tulee voimaan heti**
- Given Opiskelijalla on voimassa oleva istunto ja SuperAdmin antaa hänelle roolin Admin
- When hän tekee seuraavan pyynnön samalla istunnolla
- Then pyyntö käsitellään roolilla Admin ilman uutta kirjautumista (O8)

**A9. Uloskirjautuminen**
- Given käyttäjällä on voimassa oleva istunto
- When hän kirjautuu ulos
- Then istunto mitätöidään heti, eikä sillä voi enää tehdä pyyntöjä (K10)

**A10. Useat laitteet**
- Given käyttäjä on kirjautunut puhelimella ja kirjautuu myös tietokoneella
- When hän kirjautuu ulos tietokoneella
- Then puhelimen istunto on yhä voimassa

**A11. Koodia ei voi lukea tallennuksesta**
- Given koodi on lähetetty
- When tallennettuja tietoja tarkastellaan
- Then alkuperäistä koodia ei löydy, vain sen tiiviste (K11, O10)

**A12. Viestin sisältö**
- Given koodi on lähetetty
- When käyttäjä avaa sähköpostin
- Then viesti on muotoa "Hei <sähköpostiosoite>, ohessa kirjautumiskoodi pelihuoneenvaraus järjestelmään." ja sisältää koodin sekä voimassaoloajan minuutteina (10)

**A13. Eri sähköpostit ovat toisistaan riippumattomia**
- Given kaksi eri käyttäjää pyytää koodia samaan aikaan
- When kumpikin vahvistaa oman koodinsa
- Then molemmat onnistuvat, eikä toisen pyyntö mitätöi toisen koodia

### Hylkäykset

Jokainen hylkäys antaa selkeän virheilmoituksen. Koodeja ei kerrota virheilmoituksessa.

| # | Given | When | Then | Sääntö |
|---|---|---|---|---|
| H1 | – | pyydetään koodi osoitteelle `matti@gmail.com` | hylätään: vain koulun sähköposti kelpaa, sähköpostia ei lähetetä | K2 |
| H2 | – | pyydetään koodi osoitteelle `matti@xamk.fi.example.com` tai `@edu.xamk.fi` ilman paikallista osaa | hylätään: virheellinen sähköposti | K2 |
| H3 | Koodi on tilattu | syötetään väärä koodi | hylätään: väärä koodi, yritysten määrä kasvaa yhdellä | K7 |
| H4 | Koodia on yritetty väärin 4 kertaa | viides väärä yritys | hylätään ja koodi mitätöidään; sen jälkeen myös oikea koodi hylätään ja pyydetään uusi koodi | K7, O3 |
| H5 | Koodi lähetettiin 10:00 | syötetään oikea koodi 10:11 | hylätään: koodi on vanhentunut | K5 |
| H6 | Koodi on jo käytetty vahvistukseen | sama koodi syötetään uudelleen | hylätään: koodi on jo käytetty | K6 |
| H7 | Käyttäjä pyysi koodin 10:00 ja uuden 10:02 | syötetään ensimmäinen koodi | hylätään: koodi ei ole enää voimassa | K6 |
| H8 | Sähköpostille ei ole pyydetty koodia | yritetään vahvistaa | hylätään: koodia ei ole pyydetty | K6 |
| H9 | Koodi pyydettiin 10:00 | pyydetään uusi koodi 10:00:30 | hylätään: odotettava 60 s edellisestä pyynnöstä, vastaus kertoo odotusajan, uutta sähköpostia ei lähetetä | K8 |
| H10 | Samalle sähköpostille on pyydetty 5 koodia tunnin sisällä | pyydetään kuudes | hylätään: liian monta pyyntöä, vastaus kertoo koska voi yrittää uudelleen | K8 |
| H11 | A on pyytänyt koodin ja B on pyytänyt oman | syötetään B:n koodi A:n sähköpostilla | hylätään: väärä koodi | K7 |
| H12 | Sähköpostille ei ole tiliä, koodi on tilattu | syötetään oikea koodi ilman nimeä | hylätään: nimi on pakollinen; koodi pysyy voimassa eikä yritys kasva | 004 O7 |
| H13 | Sähköpostipalvelu ei toimi | pyydetään koodi | virheilmoitus: koodin lähetys epäonnistui; koodia ei jää voimaan eikä se kuluta pyyntökiintiötä | O11 |
| H14 | Kaksi pyyntöä syöttää saman oikean koodin samanaikaisesti | molemmat saapuvat yhtä aikaa | vain toinen onnistuu ja saa istunnon, toinen saa virheen | K6 |
| H15 | Istunto on luotu 30 päivää ja yksi sekunti sitten | käyttäjä tekee pyynnön | hylätään: kirjautuminen vaaditaan | K10 |
| H16 | Pyynnössä on virheellinen tai muokattu istunnon tunniste | tehdään pyyntö | hylätään: kirjautuminen vaaditaan | K10 |
| H17 | Käyttäjä on kirjautunut ulos | käyttää vanhaa istuntoa | hylätään: kirjautuminen vaaditaan | K10 |
| H18 | – | syötetään koodi, jossa on kirjaimia tai väärä määrä merkkejä | hylätään: virheellinen koodin muoto, yritys ei kasva | O1 |

## Ei-tavoitteet

Tämä speksi ei kata seuraavia:

- Salasanat ja salasanan palautus. Päätös on kirjattu [ADR 0002](../adr/0002-kirjautuminen-sahkopostikoodilla.md).
- Koulun yhteiskirjautuminen (esim. Microsoft Entra ID). Rajapinta on suunniteltu niin, että sen voi lisätä myöhemmin.
- Kaksivaiheinen tunnistus, laitteen muistaminen ja istuntojen listaus.
- Sähköpostin lähetyspalvelun valinta ja toimituksen varmistus.
- Käyttäjän tilin esto, poisto ja lukitus ylläpidon toimesta.
- Istunnon pidennys ja uusiminen. Voimassaolon päätyttyä pyydetään uusi koodi.
- Kielet (FI/EN) ja viestin ulkoasu. Viesti on tässä versiossa suomeksi (O12).
- Kulkulätkän käyttö.
- Tallennustapa ja teknologia (esim. istuntotunnisteen muoto).

## Jäljitettävyys

| Sääntö | Kriteerit |
|---|---|
| K2 | H1, H2 |
| K5 | A1, A4, H5 |
| K6 | A2, A5, H6, H7, H8, H14 |
| K7 | H3, H4, H11 |
| K8 | H9, H10 |
| K10 | A2, A7, A8, A9, A10, H15, H16, H17 |
| K11 | A11 |
