# ADR 0002 – Kirjautuminen sähköpostikoodilla

Tila: ehdotettu
Päivämäärä: 2026-11-05

## Konteksti

Asiakas vaatii kirjautumisen koulun sähköpostilla (`@xamk.fi` tai `@edu.xamk.fi`). Käyttäjän rooli annetaan sähköpostin päätteestä ([004](../specs/004-kayttaja-ja-kirjautuminen.md) O3). Jos sähköpostin omistusta ei varmisteta, kuka tahansa voi kirjoittaa toisen osoitteen ja saada saman roolin, myös henkilökunnan oikeudet ja tapahtumien luonnin. Ratkaistavaa on, miten omistus todistetaan ja miten käyttäjä tunnistetaan jatkossa.

## Vaihtoehdot

### A. Sähköpostikoodi joka kerta, pitkä istunto, ei salasanoja
Käyttäjä pyytää koodin, syöttää sen ja saa 30 päivän istunnon. Uusi laite tai vanhentunut istunto vaatii uuden koodin.

### B. Sähköpostikoodi ensimmäisellä kerralla, sitten salasana
Ensimmäinen kirjautuminen vahvistetaan koodilla ja käyttäjä luo salasanan. Jatkossa kirjaudutaan salasanalla.

### C. Koulun yhteiskirjautuminen (esim. Microsoft Entra ID)
Tunnistautuminen annetaan koulun omalle palvelulle.

## Päätös

Valitaan **A**. Sähköpostin lähetys ja kello ovat rajapintoja ([arkkitehtuuri.md](../arkkitehtuuri.md)), joten C voidaan lisätä myöhemmin vaihtamalla toteutus.

## Seuraukset

**Hyvät**
- Ei salasanoja tallennettavana, vuotamassa tai palautettavana.
- Yksi kirjautumistapa, ja se todistaa sähköpostin omistuksen joka kerta.
- Pieni toteutus: koodin luonti, tiiviste, vanheneminen, yritysten rajoitus ja istunto. Testattavissa kiinteällä kellolla.
- Istunto on pitkä, joten koodia tarvitaan harvoin.

**Huonot**
- Jokainen uusi laite vaatii sähköpostin avaamisen. Kirjautuminen on hitaampaa kuin salasanalla.
- Kirjautuminen riippuu sähköpostin toimivuudesta. Jos sähköposti ei toimi, kukaan ei pääse sisään.
- Koulun sähköpostipalvelu voi viivästyttää tai merkitä viestin roskapostiksi. Oikean lähetyksen käyttöönotto vaatii SMTP-tunnukset ja lähettäjäosoitteen.
- Koodien pyyntöihin tarvitaan rajoitukset (60 s odotus, 5 tunnissa), muuten järjestelmää voi käyttää sähköpostin spämmäykseen.
- Istunnon mitätöinti vaatii istuntojen tallennuksen, joten pelkkä allekirjoitettu token ei riitä.

**Miksi ei B:** salasana tuo hajautuksen, palautuksen (joka vaatisi saman koodin), lukituksen ja vahvuusvaatimukset. Koodi tarvitaan silti, joten työtä on kaksinkertaisesti. Opiskelijat kirjautuvat harvoin, joten salasanan hyöty on pieni.

**Miksi ei C:** paras ratkaisu tuotannossa, koska koulu hallitsee tunnuksia. Se vaatii kuitenkin koulun IT:n yhteistyötä ja asetuksia, jotka eivät ole tiedossa. Voidaan lisätä myöhemmin.

## Mitä tämä ei ratkaise

- Sähköpostipalvelun valinta ja lähettäjäosoite.
- Miten tilin esto tai poisto toteutetaan.
- Istunnon tunnisteen tekninen muoto.
