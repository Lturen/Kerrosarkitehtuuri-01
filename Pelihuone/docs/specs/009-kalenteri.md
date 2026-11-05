# 009 – Kalenteri

Lähteet: [Tilaus.md](../Tilaus.md), [Domain.md](../Domain.md), [asetukset.md](../asetukset.md). Täydentää speksejä [001](001-varaa-pelipiste.md), [002](002-jarjesta-tapahtuma.md) ja [003](003-kirjaudu-sisaan-ja-raukeaminen.md).

Tilaus: "Kalenteri näkymä joka näyttää aktiiviset varaukset."

## Tavoite

Kuka tahansa näkee kampuksen kalenterista valitun aikavälin varaukset ja tapahtumat, jotta tietää, milloin pelipisteitä on tarjolla. Kalenteri on johdettu näkymä: sitä ei tallenneta, vaan se lasketaan kyselyhetkellä.

## Oletukset

| # | Oletus | Tila |
|---|---|---|
| O1 | Kalenteri on julkinen: kirjautuminen ei ole pakollista (004 A8). | Päätetty |
| O2 | Kalenteri näyttää vain Aktiiviset ja Käytetyt varaukset sekä tapahtumat. Peruttuja ja rauenneita ei näytetä (Domain.md). | Päätetty |
| O3 | Valittava aikaväli on enintään 31 päivää. Oletus on kuluva viikko (maanantaista sunnuntaihin). | Odottaa asiakkaan vahvistusta |
| O4 | Muiden varaajien nimiä ei näytetä. Kirjautuneen käyttäjän oma varaus merkitään omaksi. Admin ja SuperAdmin näkevät varaajan nimen. | Odottaa asiakkaan vahvistusta |
| O5 | Kalenteri näyttää jokaiselle päivälle aukioloajan tai merkinnän "suljettu". | Päätetty |
| O6 | Tapahtuma näytetään yhtenä lohkona, joka kattaa kaikki pelipisteet. Sitä ei toisteta pelipisteittäin. | Päätetty |
| O7 | Ajat näytetään kampuksen aikavyöhykkeessä ([asetukset.md](../asetukset.md)). | Päätetty |
| O8 | Menneitä päiviä voi katsoa, kunhan aikaväli pysyy enintään 31 päivässä. | Päätetty |
| O9 | Varaus näytetään aikavälillä, jos se on edes osittain päällekkäinen aikavälin kanssa. | Päätetty |

## Käyttäjätarinat

- Kävijänä haluan nähdä viikon kalenterin, jotta tiedän, milloin pelipisteitä on vapaana.
- Opiskelijana haluan erottaa omat varaukseni muista.
- Ylläpitäjänä haluan nähdä, kuka on varannut pisteen.

## Hyväksymiskriteerit

### Onnistuneet tilanteet

**A1. Aktiivinen varaus näkyy**
- Given pisteellä 3 on aktiivinen varaus ma 10:00–11:00
- When kuka tahansa avaa kalenterin viikolle, johon maanantai kuuluu
- Then varaus näkyy pisteellä 3 aikavälillä 10:00–11:00 (N2)

**A2. Sisäänkirjattu varaus näkyy**
- Given varaus on kirjattu sisään (Käytetty)
- When kalenteri avataan
- Then varaus näkyy (O2)

**A3. Tapahtuma näkyy kaikkia pisteitä koskevana**
- Given maanantaille on tapahtuma 12:00–15:00
- When kalenteri avataan
- Then tapahtuma näkyy yhtenä lohkona nimellä ja ajalla, ja se kattaa kaikki pelipisteet (O6)

**A4. Peruttu varaus ei näy**
- Given varaus on peruttu
- When kalenteri avataan
- Then varaus ei näy (N2)

**A5. Rauennut varaus ei näy**
- Given varaus on rauennut (003)
- When kalenteri avataan
- Then varaus ei näy (N2)

**A6. Tapahtuman peruuttamat varaukset poistuvat**
- Given varauksia peruuntuu tapahtuman luonnin vuoksi
- When kalenteri avataan
- Then peruuntuneet varaukset eivät näy, vain tapahtuma

**A7. Oma varaus merkitään**
- Given opiskelija on kirjautunut ja hänellä on varaus
- When hän avaa kalenterin
- Then hänen varauksensa on merkitty omaksi, eikä muita henkilöitä näy nimellä (N3)

**A8. Muiden nimiä ei näytetä**
- Given kirjautumaton käyttäjä tai opiskelija
- When hän avaa kalenterin
- Then muiden varaukset näkyvät ilman varaajan nimeä tai sähköpostia (N3)

**A9. Ylläpitäjä näkee varaajan**
- Given käyttäjä on Admin tai SuperAdmin
- When hän avaa kalenterin
- Then jokaisen varauksen yhteydessä näkyy varaajan nimi (N3, O4)

**A10. Päivän aukioloaika näkyy**
- Given kampus on auki ma–pe 08:00–20:00
- When kalenteri avataan
- Then jokaisen arkipäivän kohdalla näkyy 08:00–20:00 ja la–su merkitään suljetuiksi (O5)

**A11. Oletusnäkymä**
- Given kello on keskiviikko
- When kalenteri avataan ilman aikaväliä
- Then näytetään kuluva viikko maanantaista sunnuntaihin (O3)

**A12. Raja-arvo: 31 päivää**
- Given aikaväli on tasan 31 päivää
- When kalenteri haetaan
- Then haku onnistuu (N1)

**A13. Osittain päällekkäinen varaus**
- Given varaus on su 23:00 – ma 00:30 tai muulla tavalla alkaa ennen aikaväliä ja päättyy sen sisällä
- When kalenteri haetaan aikavälille, joka alkaa maanantaina
- Then varaus näkyy (O9)

**A14. Tyhjä kalenteri**
- Given aikavälillä ei ole varauksia eikä tapahtumia
- When kalenteri avataan
- Then näkyvät aukioloajat ilman virhettä

**A15. Uusi varaus näkyy heti**
- Given opiskelija tekee varauksen
- When kuka tahansa avaa kalenterin sen jälkeen
- Then varaus näkyy ilman viivettä

**A16. Menneet päivät**
- Given aikaväli on viime viikko
- When kalenteri haetaan
- Then viime viikon käytetyt varaukset ja tapahtumat näkyvät (O8)

### Hylkäykset

| # | Given | When | Then | Sääntö |
|---|---|---|---|---|
| H1 | – | aikaväli on 32 päivää | hylätään: aikaväli enintään 31 päivää | N1 |
| H2 | – | alku on lopun jälkeen | hylätään: virheellinen aikaväli | N1 |
| H3 | – | alku tai loppu ei ole päivämäärä | hylätään: virheellinen päivämäärä | N1 |
| H4 | – | kampusta ei ole olemassa | hylätään: kampusta ei löydy | – |
| H5 | Kirjautumaton käyttäjä | pyytää varaajan nimeä | nimeä ei palauteta (ks. A8), vastaus onnistuu ilman nimeä | N3 |
| H6 | Opiskelija | pyytää toisen opiskelijan varauksen tietoja kalenterin kautta | sähköposti ja nimi eivät sisälly vastaukseen | N3 |
| H7 | Varaus on peruttu | yritetään hakea sitä kalenterista tunnisteella | ei löydy kalenterista | N2 |

## Ei-tavoitteet

Tämä speksi ei kata seuraavia:

- Varauksen tekeminen suoraan kalenterista klikkaamalla. Varaus tehdään speksin [001](001-varaa-pelipiste.md) mukaan.
- Kalenterin vienti (iCal, Google Calendar) ja tilaus.
- Kuukausinäkymän ja viikkonäkymän visuaalinen toteutus ([ui.md](../ui.md)).
- Pelipisteiden suodatus kalenterissa.
- Omien varausten lista (se kuuluu speksiin 001).
- Reaaliaikainen päivitys ilman sivun latausta.
- Tapahtumien muokkaus kalenterista.
- Tallennustapa ja teknologia.

## Jäljitettävyys

| Sääntö | Kriteerit |
|---|---|
| N1 | A11, A12, H1, H2, H3 |
| N2 | A1, A4, A5, H7 |
| N3 | A7, A8, A9, H5, H6 |
