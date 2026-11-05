# Pelihuone

Xamkin pelihuoneen varausjärjestelmä. Opiskelija varaa pelipisteen (PC, Nintendo Switch tai PlayStation) tietyksi ajaksi, henkilökunta järjestää tapahtuman, joka varaa koko tilan, ja kuka tahansa näkee, mikä on vapaana juuri nyt ja tänään. SuperAdmin luo kampuksen ja sen laitteet.

## Tila

**Toistaiseksi vain dokumentaatio.** Koodia ei ole vielä, ja kaikki alla oleva kuvaa sitä, mitä rakennetaan. Dokumentit on tehty niin, että ohjelman voi rakentaa niiden pohjalta (agentilla tai käsin).

## Tekniikka

- **Backend:** C# (.NET 10), ASP.NET Core Web API, EF Core ja SQLite. Neljä projektia (Domain, Application, Infrastructure, API) ja kolme testiprojektia.
- **Frontend:** React ja TypeScript (Vite). Kansiossa `web/`.
- **Kielet:** suomi ja englanti. API on englanniksi.

Tarkemmin: [docs/arkkitehtuuri.md](docs/arkkitehtuuri.md).

## Dokumentit

| Dokumentti | Sisältö |
|------------|---------|
| [docs/Tilaus.md](docs/Tilaus.md) | Asiakkaan antama tieto sellaisenaan. |
| [docs/Havainnot.md](docs/Havainnot.md) | Lisähavainnot tilasta. |
| [docs/Domain.md](docs/Domain.md) | Käsitteet, luokat, liiketoimintasäännöt ja johdetut näkymät. |
| [docs/specs.md](docs/specs.md) | Speksien hakemisto, riippuvuudet ja asiakkaalle suunnatut avoimet kysymykset. |
| [docs/specs/](docs/specs/) | Kymmenen speksiä käyttäytymisestä. |
| [docs/arkkitehtuuri.md](docs/arkkitehtuuri.md) | Backendin ja frontendin rakenne, kiellot ja testit. |
| [docs/rajapinta.md](docs/rajapinta.md) | API:n reitit, kentät ja virhekoodit. |
| [docs/asetukset.md](docs/asetukset.md) | Arvot, jotka eivät ole koodissa. |
| [docs/ui.md](docs/ui.md) | Käyttöliittymän sisältö, kielet ja ulkoasu. |
| [docs/tilan-saannot.md](docs/tilan-saannot.md) | Luonnos tilan säännöistä (suomi ja englanti). |
| [docs/adr/](docs/adr/) | Arkkitehtuuripäätökset ja perustelut. |
| [docs/versiohallinta.md](docs/versiohallinta.md) | Haarat, commitit ja yhdistäminen. |
| [AGENTS.md](AGENTS.md) | Ohje koodausagentille: lukujärjestys, työtapa ja pysähtymisen paikat. |

## Lukujärjestys

Jos aloitat tyhjästä: Tilaus, Domain, specs.md, yksi speksi kerrallaan, arkkitehtuuri, rajapinta, asetukset.

## Rakentaminen

Kun koodi on olemassa, komennot ovat:

```
dotnet build        # backend
dotnet test         # kaikki kolme testiprojektia
cd web
npm install
npm run build
npm run lint
npm test
```

Käynnistykseen tarvitaan asetukset ([docs/asetukset.md](docs/asetukset.md)): vähintään ensimmäisen SuperAdminin sähköposti ja, tuotannossa, sähköpostipalvelun tiedot. Kehitystilassa kirjautumiskoodi kirjoitetaan konsoliin. Ensimmäinen kampus luodaan sovelluksessa, kun SuperAdmin on kirjautunut.

## Käynnistys

**Suunnitelma, ei vielä toimiva ohje.** Koodia ei ole, joten komennot ja osoitteet täsmentyvät, kun projekti on olemassa. Tähän kirjataan silloin todelliset portit ja asetusten avainnimet.

### Ennen ensimmäistä käynnistystä

- Asenna .NET 10 SDK (versio kiinnitetään `global.json`:lla) ja Node LTS (versio kiinnitetään `web/.nvmrc`:llä).
- Aseta asetukset ([docs/asetukset.md](docs/asetukset.md)). Pakolliset:
  - ensimmäisen SuperAdminin sähköposti (`@xamk.fi` tai `@edu.xamk.fi`),
  - sallitut CORS-lähteet eli frontendin osoite (kehityksessä frontendin kehityspalvelin),
  - kirjautumiskoodin tiivisteen suola.
- Tuotannossa lisäksi lähettäjäosoite ja sähköpostipalvelun tiedot. Salaisuudet laitetaan `dotnet user-secrets`:iin tai ympäristömuuttujiin, ei tiedostoihin, jotka menevät versionhallintaan.
- Kehityksessä laita **kehitystila** päälle, jolloin kirjautumiskoodi kirjoitetaan backendin konsoliin eikä oikeaa sähköpostia tarvita. Kehitystilaa ei saa olla päällä tuotannossa, ja käynnistys epäonnistuu, jos se on.

### Käynnistä kehityksessä

```
# 1. backend (tietokanta luodaan ja migraatiot ajetaan käynnistyksessä)
dotnet run --project src/Pelihuone.Api

# 2. frontend toisessa terminaalissa
cd web
npm install
npm run dev
```

Backendin osoite ja portti tulevat projektin `launchSettings.json`:sta ja frontendin Viten kehityspalvelimesta. Frontendin API-osoite luetaan `web/.env.example`:n mukaisesta asetuksesta, joka kopioidaan nimellä `.env.local`.

### Ensimmäinen käyttökerta

Järjestelmässä ei ole valmiina kampusta eikä pelipisteitä, ja käynnistys ei lisää demodataa.

1. Avaa frontend ja pyydä kirjautumiskoodi asetuksiin merkityllä SuperAdminin sähköpostilla. Kehitystilassa koodi näkyy backendin konsolissa.
2. Syötä koodi ja nimi. Käyttäjä saa roolin SuperAdmin ([speksi 004](docs/specs/004-kayttaja-ja-kirjautuminen.md), [005](docs/specs/005-sahkopostikoodi-kirjautuminen.md)).
3. Avaa admin-sivusto, luo kampus (nimi, kaupunki, aikavyöhyke ja aukioloajat) ja lisää pelipisteet ([speksi 010](docs/specs/010-kampus-ja-pelipisteet.md)). Tilauksen mukaan tilassa on 6 konetta, Nintendo Switch ja PlayStation.
4. Tästä lähtien opiskelijat voivat kirjautua koulun sähköpostilla ja varata pisteitä.

### Tietokanta

SQLite-tiedosto syntyy käynnistyksessä, eikä tietokantapalvelinta tarvita ([ADR 0001](docs/adr/0001-tallennuksen-eristys.md)). Tiedosto ei kuulu versionhallintaan. Tiedoston poistaminen nollaa kaiken datan, myös kampuksen ja pelipisteet.

## Avoimet asiat

- Asiakkaan vahvistamattomat oletukset on koottu tiedostoon [docs/specs.md](docs/specs.md).
- Tilan säännöt ([docs/tilan-saannot.md](docs/tilan-saannot.md)) ovat luonnos.
- Xamkin logoja ei ole, joten ulkoasu on keltainen ja musta ([docs/ui.md](docs/ui.md)).
