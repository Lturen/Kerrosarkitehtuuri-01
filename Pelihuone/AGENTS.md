# AGENTS.md — Pelihuone

Ohje koodausagentille. Tämä tiedosto kertoo, miten täällä työskennellään. Se ei toista sääntöjä eikä speksejä, vaan osoittaa niihin. Jos tämä ja jokin dokumentti ovat ristiriidassa, älä ratkaise sitä itse (ks. Pysähtymisen paikat).

## Projekti

Xamkin pelihuoneen varausjärjestelmä: opiskelija varaa pelipisteen, henkilökunta järjestää koko tilan varaavan tapahtuman, kuka tahansa näkee vapaana olevat pisteet. Backend on C# (.NET 10) kansioissa `src/` ja `tests/`. Frontend on React ja TypeScript kansiossa `web/`. Molemmat ovat samassa repossa ja rakennetaan samojen speksien mukaan.

## Lue tässä järjestyksessä

1. [docs/Tilaus.md](docs/Tilaus.md) ja [docs/Havainnot.md](docs/Havainnot.md): mitä asiakas pyysi.
2. [docs/Domain.md](docs/Domain.md): käsitteet ja säännöt (K, V, T, U, P, N). Säännön Paikka kertoo, missä kerroksessa se valvotaan.
3. [docs/specs/](docs/specs/): käyttäytyminen Given–When–Then-kriteereinä (A = onnistuu, H = hylätään) ja ei-tavoitteet.
4. [docs/arkkitehtuuri.md](docs/arkkitehtuuri.md): backendin projektit, riippuvuudet, konventiot, kiellot ja testit sekä osio Frontend (React).
5. [docs/rajapinta.md](docs/rajapinta.md): reitit, kentät, statuskoodit ja virhekoodit.
6. [docs/asetukset.md](docs/asetukset.md): arvot, jotka eivät saa olla koodissa.
7. [docs/adr/](docs/adr/): tehdyt arkkitehtuuripäätökset ja miksi.
8. [docs/ui.md](docs/ui.md): frontendin sisältö (sivut, kielet, ulkoasu, tilat). Backendin ei tarvitse toteuttaa sitä.
9. [docs/versiohallinta.md](docs/versiohallinta.md): haarat, commitit ja yhdistäminen.

## Mikä dokumentti voittaa

| Asia | Ratkaisee |
|------|-----------|
| Sääntö ja sen paikka | Domain.md |
| Käyttäytyminen, kriteerit, rajaukset | specs/ |
| Projektit, kansiot, kiellot, konventiot | arkkitehtuuri.md |
| Reitit, kentät, statuskoodit, virhekoodit | rajapinta.md |
| Luvut (kestot, rajat, ajat) | asetukset.md |

Jos kaksi dokumenttia sanoo eri asian samasta, se on pysähtymisen paikka.

## Työtapa

- **Yksi speksi kerrallaan.** Tee vain se, minkä kriteerit speksi nimeää. Älä lisää ominaisuuksia, joita ei ole speksissä tai jotka on rajattu ei-tavoitteisiin.
- **Testi ensin.** Kirjoita speksin kriteereistä testit (taso määräytyy säännön Paikasta, ks. arkkitehtuuri.md, Testit) ja sitten koodi, joka ne läpäisee. Speksi on valmis, kun sen kaikki A- ja H-kriteerit menevät läpi.
- **Ehdotettu järjestys:** 004, 005, 010, 001, 002, 003, 006, 009, 007, 008. Kirjautuminen ensin, koska muut tarvitsevat käyttäjän, ja kampus ja pelipisteet (010) ennen varauksia, koska ilman niitä ei ole mitä varata. Kerroksittain: ensin Domain, sitten Application, sitten Infrastructure ja API. Kun speksin backend on valmis, tehdään sen frontend-sivut (`web/`) rajapinta.md:n sopimuksen mukaan.
- **Pidä dokumentit totuudessa.** Jos koodia tehdessä käy ilmi, että speksi, sääntö tai rajapinta on väärin tai puutteellinen, ehdota muutosta dokumenttiin. Älä muuta koodia dokumentista poikkeavaksi hiljaa.

## Komennot

```
dotnet build                                      →  Build succeeded. 0 Warning(s) 0 Error(s)
dotnet test                                       →  Passed! kaikki kolme testiprojektia
dotnet test tests/Pelihuone.Domain.Tests          →  Passed!, ei web-palvelinta eikä tietokantaa
dotnet test --filter "FullyQualifiedName~Spec001" →  spec 001:n kriteerit
dotnet format                                     →  ennen jokaista committia

cd web
npm run build                                     →  virheetön, ei TypeScript-virheitä
npm run lint                                      →  0 virhettä
npm test                                          →  Passed
```

Varoitukset ovat virheitä. Työ ei ole valmis, jos `dotnet build` antaa varoituksia, `dotnet test` epäonnistuu tai frontendin `npm run build`, `npm run lint` tai `npm test` epäonnistuu.

## Pysähtymisen paikat

Pysähdy ja kysy käyttäjältä, älä jatka omin päin, jos:

- tarvitset uuden NuGet- tai npm-paketin, uuden kansion tai uuden projektin (arkkitehtuuri.md, Teknologiat ja Kansiorakenne);
- speksin oletus on merkitty "Auki" tai asetukselle ei ole arvoa;
- kaksi dokumenttia on ristiriidassa tai säännön Paikka on epäselvä;
- Domain.md:n sääntöä pitäisi muuttaa tai uusi sääntö tarvitaan;
- testi ei mene läpi etkä keksi syytä, tai olet poistamassa tai ohittamassa testiä, jotta se menisi läpi;
- joudut tekemään jotain, mitä arkkitehtuuri.md:n kiellot estävät.

## Tärkeimmät kiellot

Koko lista on [arkkitehtuuri.md](docs/arkkitehtuuri.md):ssä (Kiellot). Näihin törmää helpoimmin:

- Ei sääntöjä controllerissa, eikä API ohita use casea.
- Ei järjestelmän kelloa Domainissa tai Applicationissa. Aika tulee `IClock`:sta, ja testissä kello on kiinteä.
- Ei lukuja koodissa. Kestot, rajat ja ajat tulevat asetuksista.
- Ei tallennettua "vapaana"-tilaa, rauennutta tilaa tai kalenteria. Ne lasketaan.
- Ei taustaprosesseja.
- Ei kirjautumiskoodia selväkielisenä, ei koodia, tiivistettä tai muiden sähköposteja vastauksissa eikä lokissa.
- Ei Domain-luokkia API:n vastauksissa. Vastaus on DTO.
- Ei roolin lukemista istunnosta. Rooli haetaan käyttäjätiedoista joka pyynnöllä.
- Ei EF Corea Domainissa tai Applicationissa.
- Ei `var`-avainsanaa, ja jokaisella julkisella jäsenellä on XML-kommentti suomeksi.

Frontendin kiellot ovat arkkitehtuuri.md:n osiossa Frontend (React). Tärkeimmät: ei liiketoimintasääntöjä, ei kovakoodattua tekstiä eikä lukuja, ei ajan laskemista selaimen kellolla ja ei `dangerouslySetInnerHTML`:ää.

## Kielet ja nimet

Tunnisteet koodissa englanniksi Domain.md:n Koodissa-sarakkeesta (esim. `GameStation`, `RoomEvent`). API on kokonaan englanniksi: reitit, kentät, arvot ja virhekoodit ([rajapinta.md](docs/rajapinta.md)). Virheviestit (`message`), kommentit, testien kuvaukset ja commit-viestit suomeksi, asiakkaan sanoin. Käyttöliittymän tekstit ovat suomeksi ja englanniksi käännöstiedostoissa.

## Commitit

- Älä tee committia tai pushia ilman, että käyttäjä pyytää sitä.
- Kun commit pyydetään: pieni commit kerrallaan, yksi speksi tai kriteeriryhmä. Viesti suomeksi, ja siinä speksin numero (esim. `001: hylkää päällekkäisen varauksen`).
- Älä committaa salaisuuksia (SMTP-tunnuksia, suolaa). Ne ovat `dotnet user-secrets`:ssä.
