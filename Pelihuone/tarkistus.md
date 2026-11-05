# Tarkistus — pelihuoneen varausjärjestelmä

Työloki päätöksistä. Dokumentit kirjoitettiin yhdessä tekoälyn (Claude) kanssa, ja tähän on kirjattu, mitä kierroksilla löytyi ja mitä asialle tehtiin. Jos kurssi vaatii, tämä poistetaan reposta ennen koeajoa; kopio jää kirjoittajalle.

Päivämäärä: 2026-11-05.

## Oma kierros (ennen tekoälyn tarkistusta)

Kirjoittajan omat havainnot dokumenttien tekemisen aikana. Täydennä tähän lisää, jos muistat muita.

| # | Löytö | Tyyppi |
|---|-------|--------|
| 1 | Käyttäjien toivomuslomake puuttui: speksi 008 salli toiveet vain peleistä, vaikka piti voida toivoa myös muuta | Speksistä puuttui vaatimus |
| 2 | Kampus ja pelipisteet olivat konfiguraatiossa, vaikka SuperAdminin pitää voida luoda ne ja lisätä ja poistaa laitteita | Väärä paikka asialle |
| 3 | Versiohallinnassa oli vain feature-haara ja `main`. Puuttui `development`, ja `main`iin yhdistäminen vasta testatun jälkeen | Prosessiaukko |
| 4 | `Dataa.md` oli tyhjä ja turha | Turha tiedosto |

## Tekoälyn löydöt

**Speksien kirjoitus — säännöt, jotka puuttuivat Domain.md:stä**
- Varauksen peruminen: mikään sääntö ei estänyt toisen varauksen perumista (nyt V9).
- Päällekkäiset tapahtumat: tapahtuma varaa koko tilan, mutta kahden samanaikaisen tapahtuman esto puuttui (nyt T5).
- Menneisyys ja ennakkovarausaika: speksi viittasi tähän väärään sääntöön tai pelkkään asetukseen (nyt V14).

**Sisäänkirjaus ja raukeaminen**
- "Vapaana nyt" laski vain tilan *Aktiivinen*, joten sisäänkirjattu varaus olisi näkynyt vapaana. Näkymät päivitettiin laskemaan myös *Käytetty*.

**Kirjautuminen**
- Rooli annetaan sähköpostin päätteestä, joten ilman omistuksen vahvistusta kuka tahansa voisi kirjoittaa `rehtori@xamk.fi` ja saada henkilökunnan oikeudet. Ratkaisuksi tuli sähköpostikoodi.
- Vastaus koodin pyyntöön ei saa paljastaa, onko käyttäjällä tiliä. Poikkeus on uuden käyttäjän nimen kysyminen vahvistusvaiheessa, ja se hyväksyttiin tietoisesti.
- JWT estäisi roolin muutoksen voimaantulon heti ja istunnon mitätöinnin uloskirjautuessa.

**Arkkitehtuuri ja rajapinta**
- Annettu arkkitehtuuripohja kuvasi eri projektia (säännöt 1–25, `Suspension`, `FaultReport`, `MoveBooking`, Discord-viestit). Se sovitettiin tähän projektiin Domain.md:n tunnuksilla, ja ei-speksatut osat poistettiin.
- SQLiten uniikki-indeksi (pelipiste, alku) ei estä kaikkia päällekkäisyyksiä. Varsinainen suoja on tarkistus ja tallennus samassa transaktiossa, ja indeksi on lisäturva.
- Frontendin aukot rajapinnassa: `GET /api/me` (rooli ei saa tulla tokenista), `GET /api/settings` (luvut eivät saa olla koodissa) ja varauksen liput `canCancel` ja `canCheckIn` (frontend ei laske aikaa itse).
- Kenttien ja reittien kieli ei ollut päätetty. Päätös: API englanniksi.

**Versiohallinta**
- GitHubin omat suojaukset eivät osaa rajoittaa, mistä haarasta PR tulee. Tarvitaan Actions-tarkistus tai paikallinen koukku, ja se on ristiriidassa arkkitehtuurin rajauksen "Ei CI:tä" kanssa. Kirjattu avoimeksi.
- Squash `development`ista `main`iin saisi haarat erkaantumaan, joten sinne käytetään merge committia.

**Ristiintarkistus skriptillä (lopuksi)**
- 54 Domain-sääntöä: jokainen on viitattu vähintään yhdessä speksissä, eikä mitään määrittelemätöntä sääntöä viitata.
- Rikkinäisiä linkkejä: 0.
- Löytyi: vanhentuneet viittaukset (002 H9 ja H14 viittasivat T1:een, 001 H19 ei viitannut mihinkään sääntöön), sekaisin menneet roolien nimet (`Student`, `Staff`, suomenkieliset) ja puuttuvat use caset `/me`:lle ja `/settings`:lle arkkitehtuurissa.

## Päätökset

| Löytö | Päätös | Miksi |
|-------|--------|-------|
| Oma 1: toivomuslomake puuttui | Korjattu | Toivepyyntö laajennettiin kategorioihin peli, varuste ja muu (speksi 008). Entiteetti nimettiin `Wish`. |
| Oma 2: kampus konfiguraatiossa | Korjattu | Uusi speksi 010: SuperAdmin luo kampuksen ja laitteet sovelluksessa. Säännöt C1–C6. |
| Oma 3: haaramalli | Korjattu | `feature → development → main`, ja PR `main`iin vasta testatusta `development`ista (`versiohallinta.md`). |
| Oma 4: `Dataa.md` | Poistettu | Turha tiedosto. |
| AI: V9 puuttui | Korjattu | Lisätty Domain.md:hen ja speksiin 001 H19. |
| AI: T5 puuttui | Korjattu | Lisätty Domain.md:hen ja speksiin 002 H9 ja H14. |
| AI: V14 puuttui | Korjattu | Lisätty Domain.md:hen (`Booking.Create(slot, now, policy)`). Speksin 001 viittaukset korjattu. |
| AI: "vapaana" ei huomioinut sisäänkirjausta | Korjattu | Domain.md:n näkymät laskevat tilat Aktiivinen ja Käytetty. |
| AI: rooli väärennettävissä ilman vahvistusta | Korjattu | Kirjautuminen sähköpostikoodilla (ADR 0002, speksi 005). |
| AI: salasana ensimmäisen koodin jälkeen | **Hylätty** | Salasana toisi hajautuksen, palautuksen ja lukituksen, ja palautus vaatisi koodin joka tapauksessa. Opiskelijat kirjautuvat harvoin, joten hyöty on pieni (ADR 0002). |
| AI: JWT istuntotunnisteeksi | **Hylätty** | Rikkoisi roolin heti voimaantulon ja mitätöinnin (K10, ADR 0003). |
| AI: haara per kerros (Domain, Application, …) | **Hylätty** | Yksi speksi koskee usein kaikkia kerroksia. Haara tehdään speksille. |
| AI: squash `development`ista `main`iin | **Hylätty** | Haarat erkaantuisivat. Käytetään merge committia. |
| AI: Pelihuone omaksi repokseen | **Hylätty** | Tiedostot annetaan opettajalle tarkastettavaksi, joten oma repo ei ole tarpeen. |
| AI: dokumentit pois `docs/`-kansiosta | **Ei tehty** | Kurssi odottaa polut `docs/arkkitehtuuri.md`, `docs/rajapinta.md` ja `docs/adr/0001-*.md`. |
| AI: frontend-aukot rajapinnassa | Korjattu | Lisätty `GET /api/me`, `GET /api/settings`, liput `canCancel` ja `canCheckIn` sekä kampusten reitit. |
| AI: arkkitehtuuripohjan ylimääräiset osat | Korjattu | Poistettu `Suspension`, `FaultReport`, `MoveBooking` ym. Kello `IClock` Domainiin, virhekoodit englanniksi. |
| AI: Actions-tarkistus lähdehaaralle | Kysytään käyttäjältä | Vaatii rajauksen "Ei CI:tä" muuttamisen. Kirjattu `versiohallinta.md`:n avoimiin kysymyksiin. |
| AI: asiakkaan vahvistamattomat oletukset | Kysytään asiakkaalta | Koottu `docs/specs.md`:hen. Toimivat oletusarvoilla, ja arvot ovat asetuksia. |

## Prosessihuomio

Domain.md tyhjeni hetkeksi, kun siirrettävä rivijärjestys yritettiin tehdä PowerShell-skriptillä ja funktion nimi `R` osui aliakseen (`Invoke-History`). Tiedosto kirjoitettiin uudelleen alkuperäisestä sisällöstä ja kaikista siihen tehdyistä muutoksista. Tulosta verrattiin versionhallinnan versioon, eikä alkuperäisestä sisällöstä puuttunut mitään. Jälkeenpäin rivien siirto on tehty tarkistuksin ennen kirjoitusta.

## Vielä tekemättä

- **Kuivaharjoitus uudella agentilla:** pyydä tuoretta agenttia aloittamaan speksi 010 pelkän `AGENTS.md`:n ja `docs/`-kansion pohjalta. Kirjaa, mitä se joutuu arvaamaan. Tämä on paras tapa löytää loput aukot, eikä sitä ole vielä tehty.
- **Asiakkaan vastaukset:** aukioloajat, ketjutus, ilmoitusten kanava, sisäänkirjauksen ikkunat ja tilan säännöt ([specs.md](docs/specs.md), [tilan-saannot.md](docs/tilan-saannot.md)).
- **Englanninkieliset käyttöliittymätekstit:** kirjoittamatta.
- **Xamkin logot ja värit:** ei saatavilla, ulkoasu on keltainen ja musta.
