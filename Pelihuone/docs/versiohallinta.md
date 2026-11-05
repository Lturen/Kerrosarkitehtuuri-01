# Versiohallinta — Pelihuone

Tämä dokumentti kertoo, miten Gitiä käytetään tässä projektissa. Malli on kolmiportainen: työ tehdään feature-haarassa, siitä yhdistetään `development`-haaraan, ja `development` viedään `main`iin vasta, kun se on testattu ja todettu toimivaksi.

```
feature  →  development  →  main
```

Agentin yleiset ohjeet ovat tiedostossa [AGENTS.md](../AGENTS.md). Jos ne ja tämä tiedosto ovat ristiriidassa, kysy käyttäjältä.

## Haarat

| Haara | Tarkoitus | Mihin yhdistetään |
|-------|-----------|-------------------|
| `main` | Vakaa, testattu ja toimivaksi todettu versio. Vain tänne päätyy se, minkä voi antaa käyttöön. | – |
| `development` | Yhdistelmä kaikista valmiista featureista. Aina käännettävä ja testit läpäisevä. | `main` (PR) |
| `spec/<numero>-<nimi>` | Yksi speksi kaikissa kerroksissa. Esimerkiksi `spec/001-varaa-pelipiste`. | `development` |
| `fix/<kuvaus>` | Korjaus, joka ei kuulu yksittäiseen speksiin. Esimerkiksi `fix/varauksen-peruutus-raja`. | `development` |
| `docs/<kuvaus>` | Pelkkä dokumenttimuutos ilman koodia. Esimerkiksi `docs/domain-uusi-saanto`. | `development` |

Näitä kolmea viimeistä sanotaan yhteisesti **feature-haaroiksi**.

- Feature-haara tehdään aina `development`ista, ei `main`ista.
- Feature-haara poistetaan, kun se on yhdistetty.
- Haaroja ei tehdä projektin osille (Domain, Application, Infrastructure, API). Ne ovat projekteja koodissa. Yksi speksi koskee usein kaikkia kerroksia, ja ne kuuluvat samaan haaraan.
- Feature-haara on lyhytikäinen. Jos speksi on liian iso yhdeksi haaraksi, pilko se.
- Frontend (`web/`, React) on samassa repossa ja samassa haarassa kuin backend: yksi speksi koskee molempia, jos se muuttaa rajapintaa.

## Yhdistämissäännöt

Suunta on aina sama: feature → `development` → `main`. Yhtään vaihetta ei ohiteta.

### Feature → development

Yhdistetään, kun:
- speksin kaikki A- ja H-kriteerit menevät läpi,
- `dotnet build` antaa `0 Warning(s)` ja `dotnet test` menee läpi (frontendin testit mukaan lukien, kun frontend on olemassa),
- speksi, Domain.md, rajapinta.md ja asetukset.md vastaavat koodia.

Yhdistämistapa on **squash**, jolloin `development`issa on yksi commit per speksi. Squash-commitin viesti noudattaa commit-sääntöjä: `001: varaa pelipiste`.

Jos feature-haara on jäänyt `development`ista jälkeen, päivitä se ennen yhdistämistä (`git rebase development` tai `git merge development`) ja aja testit uudelleen.

### Development → main

Tämä on **julkaisu**. Pull request `main`iin tehdään vasta, kun `development` on testattu ja todettu toimivaksi:

- `dotnet build` antaa `0 Warning(s)` ja `dotnet test` menee läpi kaikissa projekteissa.
- Julkaisuun kuuluvien speksien hyväksymiskriteerit on ajettu HTTP:llä oikeaa tietokantaa vasten (samoilla pyynnöillä kuin `Api.Tests`) ja todettu toimiviksi.
- Dokumentit vastaavat koodia, eikä avoimia ristiriitoja ole.
- Käyttäjä (ei agentti) on hyväksynyt julkaisun.

Yhdistämistapa on **merge commit**, ei squash. Squash `development`ista `main`iin saisi haarat erkaantumaan, ja jokaisesta julkaisusta tulisi turhia ristiriitoja. `main` saa siis vain merge-committeja `development`ista.

Julkaisun jälkeen `main`iin lisätään tagi (`v0.1.0` jne.).

### Kiireellinen korjaus

Jos `main`issa on vika, joka ei voi odottaa seuraavaa julkaisua: tee `fix/`-haara `main`ista, tee PR `main`iin, ja yhdistä `main` heti takaisin `development`iin. Normaalisti tätä ei tarvita.

## Estot

Tavoite: feature-haarasta ei voi viedä mitään suoraan `main`iin, eikä kukaan voi työntää suoraan `main`iin tai `development`iin.

| Haara | Suora push | Force push ja poisto | Mitä vaaditaan |
|-------|------------|----------------------|----------------|
| `main` | Estetty | Estetty | PR, ja PR:n lähdehaara on `development`. Testit läpi. |
| `development` | Estetty | Estetty | PR feature-haarasta. Testit läpi. |

Estot kerroksittain, koska ne eivät kaikki ole sama asia:

1. **Ei suoraa pushia, ei force pushia, ei poistoa.** GitHubin branch protection tai ruleset tekee tämän `main`ille ja `development`ille. Tämä estää myös sen, ettei feature-haaraa voi työntää suoraan `main`iin.
2. **Pelkkä `development` voi mennä `main`iin.** GitHubin omat asetukset eivät osaa rajoittaa, *mistä haarasta* PR tulee. Se vaatii pienen tarkistuksen: GitHub Actions -työnkulku, joka epäonnistuu, jos PR:n kohde on `main` ja lähde ei ole `development` (`github.head_ref`), ja jonka läpimeno asetetaan pakolliseksi tarkistukseksi. Vaihtoehto ilman Actionsia on paikallinen `pre-push`-koukku (`.githooks/`), joka estää pushin `main`iin muusta kuin `development`ista; se suojaa vain, jos koukku on käytössä koneella.
3. **Testit läpi ennen yhdistämistä.** Pakollinen tarkistus PR:ssä. Se vaatii saman Actions-työnkulun, joka ajaa `dotnet build` ja `dotnet test`. [arkkitehtuuri.md](arkkitehtuuri.md) sanoo tällä hetkellä "Ei CI:tä". Jos kohdat 2 ja 3 halutaan automaattisiksi, tämä rajaus pitää muuttaa: se olisi pieni poikkeus, ei täysi CI-putki.
4. **Agentti.** Agentti ei tee committeja eikä pusheja ilman, että käyttäjä pyytää. Estot suojaavat silti tilanteessa, jossa niin pyydetään vahingossa.

Käytännössä suojaukset ovat voimassa vasta, kun repo on GitHubissa ja asetukset on tehty sinne. Paikallisesti pelkkä sopimus ja koukku ovat ainoat estot.

## Commitit

- Viestit suomeksi.
- Speksin työssä viestin alussa speksin numero: `001: hylkää päällekkäisen varauksen`.
- Dokumenttimuutoksissa alussa `docs:`: `docs: lisää sääntö V14 Domain.md:hen`.
- Yksi commit yhtä asiaa kohden. Esimerkiksi yksi kriteeriryhmä testeineen tai yksi sääntö.
- Ensimmäinen rivi enintään noin 70 merkkiä, ja se kertoo mitä muuttui. Jos syy ei ole ilmeinen, kirjoita se tyhjän rivin jälkeen.
- Jokainen commit kääntyy ja testit menevät läpi (`dotnet build`, `dotnet test`). Rikkinäistä välitilaa ei committoida.
- Aja `dotnet format` ennen committia.
- Agentti ei tee committia tai pushia ilman, että käyttäjä pyytää sitä.

## Dokumentit ja koodi

- Dokumenttimuutos, jonka koodimuutos vaatii (esimerkiksi uusi sääntö tai virhekoodi), tehdään samaan haaraan ja mieluiten samaan committiin kuin koodi.
- Jos koodia tehdessä selviää, että speksi tai sääntö on väärin, muutos tehdään dokumenttiin eikä koodia tehdä siitä poikkeavaksi.
- Domain.md:n sääntöä ei muuteta hiljaa. Muutos kirjataan commit-viestiin.

## Mitä ei committoida

- Salaisuudet: SMTP-tunnukset, kirjautumiskoodin suola ja tietokannan yhteystiedot. Ne ovat `dotnet user-secrets`:ssä tai ympäristömuuttujissa.
- Tietokantatiedostot (`*.db`, `*.db-shm`, `*.db-wal`).
- Käännöstuotteet (`bin/`, `obj/`, `node_modules/`, `dist/`) ja IDE:n asetukset (`.vs/`, `.idea/`).
- Paikalliset asetustiedostot (`appsettings.*.local.json`, `.env.local`).

Nämä on lueteltava `.gitignore`-tiedostossa. Jos salaisuus joutuu vahingossa committiin, ota se heti pois käytöstä (vaihda tunnus). Pelkkä tiedoston poisto uudesta commitista ei riitä, koska se on yhä historiassa.

## Avoimet kysymykset

- Pelihuone pysyy osana kurssin repoa, koska tiedostot annetaan opettajalle tarkastettavaksi (päätetty). Haarojen ja commit-viestien etuliitteeksi sopii silloin `pelihuone`, ja haarasuojaukset koskevat koko repoa.
- Tehdäänkö GitHub Actions -työnkulku, joka tarkistaa lähdehaaran ja ajaa testit (ks. Estot, kohdat 2 ja 3)? Se vaatii arkkitehtuuri.md:n rajauksen "Ei CI:tä" muuttamisen.
