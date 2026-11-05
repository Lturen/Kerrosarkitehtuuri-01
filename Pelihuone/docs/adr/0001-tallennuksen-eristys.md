# ADR 0001 – Tallennuksen eristys

Tila: ehdotettu
Päivämäärä: 2026-11-05

## Konteksti

Asiakas kirjoitti: "Sääntöjen ei pidä olla kiinni tallennustavassa. Ensi vuonna tila laajenee toiselle kampukselle, ja silloin katsotaan uudestaan, mihin data menee." Tallennustapaa ei siis tiedetä lopullisesti. Samalla säännöt V1 (ei päällekkäisiä varauksia samalle pisteelle) ja T5 (ei päällekkäisiä tapahtumia) vaativat, että kaksi samanaikaista pyyntöä ei voi molemmat onnistua. Ratkaistavaa on, missä tallennus sijaitsee ja miten sääntöjä suojataan.

## Vaihtoehdot

### A. Tallennuksen rajapinnat Domainissa, toteutus Infrastructuressa (SQLite ja EF Core)
Domain määrittelee, mitä tallennukselta tarvitaan (varausvarasto ja muut). Infrastructure toteuttaa ne SQLitellä ja EF Corella. Testeissä käytetään muistissa pidettyä toteutusta.

### B. Käyttötapaukset käyttävät suoraan EF Corea
Application kutsuu tietokantaa suoraan ilman omia rajapintoja. Vähemmän koodia.

### C. Muistissa pidetty tallennus tuotannossa
Data pidetään vain prosessin muistissa, ei tietokantaa.

## Päätös

Valitaan **A**. Päällekkäisyyden estävä tarkistus tehdään Applicationissa, ja tietokannassa on lisäksi suoja kilpailutilanteita varten (esim. ehto, joka estää kahden samanaikaisen varauksen tallennuksen samalle pisteelle ja ajalle).

## Seuraukset

**Hyvät**
- Domain ja Application eivät tiedä tietokannasta. Tallennuksen vaihto ensi vuonna koskee vain Infrastructurea.
- Säännöt voi testata ilman tietokantaa ja web-palvelinta muistissa pidetyllä toteutuksella.
- Kääntäjä estää Domainia käyttämästä tietokantaa, koska projektiviittaus puuttuu.

**Huonot**
- Enemmän koodia: rajapinnat ja kaksi toteutusta (tietokanta ja muisti).
- Sama päällekkäisyyssääntö on kahdessa paikassa (Application ja tietokanta). Ne on pidettävä yhdenmukaisina.
- SQLite ei välttämättä riitä usean kampuksen käyttöön. Silloin Infrastructuren toteutus vaihdetaan, ja DB-tason suojan toteutus pitää tehdä uudelleen.

**Miksi ei B:** nopeampi aluksi, mutta säännöt kietoutuisivat tietokantaan, ja asiakkaan vaatimus tallennustavasta riippumattomuudesta ei täyttyisi. Domain-sääntöjen testit vaatisivat tietokannan.

**Miksi ei C:** data katoaa käynnistyksen yhteydessä, joten se ei kelpaa tuotantoon. Sopii vain testeihin.

## Mitä tämä ei ratkaise

- Missä tuotantotietokanta lopulta sijaitsee ensi vuonna.
- Ilmoitusten lähetystapa (oma rajapinta, ks. [arkkitehtuuri.md](../arkkitehtuuri.md)).
