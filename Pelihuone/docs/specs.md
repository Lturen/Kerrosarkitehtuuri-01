# Speksit – Pelihuone

Speksit kuvaavat järjestelmän käyttäytymisen Given–When–Then-kriteereinä. Jokaisessa speksissä on tavoite, oletukset, käyttäjätarinat, onnistuvat tilanteet (A), hylkäykset (H) ja ei-tavoitteet. Säännöt on kuvattu tiedostossa [Domain.md](Domain.md) ja viittaukset speksiin tehdään niiden tunnuksilla.

Speksit ovat kansiossa [specs/](specs/). Rakennusjärjestys on kirjattu tiedostoon [AGENTS.md](../AGENTS.md).

## Speksit

| # | Speksi | Mitä se kuvaa | Pääsäännöt |
|---|--------|---------------|------------|
| 001 | [Varaa pelipiste](specs/001-varaa-pelipiste.md) | Opiskelija varaa pelipisteen ja peruu sen, ja kuka tahansa näkee vapaana olevat pisteet. | V1–V9, V14, K2 |
| 002 | [Järjestä tapahtuma](specs/002-jarjesta-tapahtuma.md) | Henkilökunta varaa koko tilan tapahtumalle, päällekkäiset varaukset peruuntuvat ja ilmoitukset lähtevät. | K4, T1–T5 |
| 003 | [Kirjaudu sisään ja raukeaminen](specs/003-kirjaudu-sisaan-ja-raukeaminen.md) | Käyttäjä kirjautuu sisään varaukseensa, ja kirjaamaton varaus raukeaa. | V10–V13 |
| 004 | [Käyttäjä ja kirjautuminen](specs/004-kayttaja-ja-kirjautuminen.md) | Tilin ja roolin synty koulun sähköpostista. | K1, K2, K9 |
| 005 | [Kirjautuminen sähköpostikoodilla](specs/005-sahkopostikoodi-kirjautuminen.md) | Sähköpostin omistuksen todistaminen koodilla ja istunto. | K5–K8, K10, K11 |
| 006 | [Admin ja SuperAdmin](specs/006-admin-ja-superadmin.md) | Admin-oikeuksien anto ja poisto, admin-sivusto ja roolimuutosten kirjaus. | K3, K12–K15 |
| 007 | [Uutiset](specs/007-uutiset.md) | Ylläpitäjä julkaisee uutisia, ja ne näkyvät etusivulla. | U1–U4 |
| 008 | [Pelilista ja toivepyynnöt](specs/008-pelilista-ja-toivepyynnot.md) | Pelilista pelipisteittäin sekä käyttäjän toivepyynnöt peleistä, varusteista ja muusta. | P1–P7 |
| 009 | [Kalenteri](specs/009-kalenteri.md) | Aktiiviset varaukset ja tapahtumat kalenterinäkymässä. | N1–N3 |
| 010 | [Kampus ja pelipisteet](specs/010-kampus-ja-pelipisteet.md) | SuperAdmin luo kampuksen ja laitteet sekä lisää ja poistaa pelipisteitä. | C1–C6 |

## Riippuvuudet

- **010 ennen varauksia:** varaus tarvitsee kampuksen ja pelipisteen.
- **004 ja 005 ennen kaikkea muuta, mikä vaatii käyttäjän.**
- **003** vaatii varauksen (001), ja **002** vaatii kampuksen (010) ja varaukset (001).
- **009** lukee varaukset ja tapahtumat, joten se tulee niiden jälkeen.
- **006** vaatii kirjautumisen (004) ja roolit.

## Oletukset, jotka odottavat asiakkaan vahvistusta

Jokaisella speksillä on oletukset, joilla työ voi edetä. Seuraavat on merkitty "Odottaa asiakkaan vahvistusta". Ne toimivat oletusarvoilla, ja arvot ovat asetuksia ([asetukset.md](asetukset.md)), joten muutos ei vaadi koodimuutosta.

| Speksi | Oletus |
|--------|--------|
| 001 | O1 aukioloajat ma–pe 08:00–20:00. O2 ketjutuksen määritelmä. O3 ennakkovarausaika 14 päivää. |
| 002 | O1 aukioloajat. O2 tapahtuma varaa aina kaikki pelipisteet. O3 "koko päivän tapahtuma" tarkoittaa koko aukioloaikaa. O4 tapahtuma mahtuu yhteen päivään. O6 peruuntuvat myös varaukset, jotka alkavat ennen tapahtumaa ja jatkuvat sen aikaan. |
| 003 | O1 sisäänkirjaus aikaisintaan 10 min ennen alkua. O2 viimeistään 15 min alun jälkeen. O3 rauennut varaus vapauttaa pisteen. |
| 004 | O2 tili syntyy ensimmäisellä kirjautumisella. O3 rooli päätteen mukaan. O5 ensimmäinen SuperAdmin asetuksista. O7 nimi kysytään ensimmäisellä kerralla. |
| 005 | O6 istunto 30 päivää. O12 viestin kieli suomi. |
| 006 | O3 Admin vain olemassa olevalle käyttäjälle. O5 admin-sivuston sisältö. O6 admin ei peru toisten varauksia. |
| 007 | O2 etusivulla 5 uutista. O4 julkaisu heti. O5 kuka tahansa ylläpitäjä muokkaa kenen tahansa uutista. O7 uutiset eivät käänny. |
| 008 | O6 hyväksyntä ei toteuta toivetta automaattisesti. O7 enintään 5 avointa toivetta. |
| 009 | O3 kalenterin enimmäisaikaväli 31 päivää. O4 nimien näkyvyys. |
| 010 | O2 kampuksen pakolliset tiedot. O5 pisteen poisto estyy tulevilta varauksilta. O8 aukioloaikojen muutos koskee vain uusia varauksia. |

## Avoimet kysymykset asiakkaalle

Koottu [Domain.md](Domain.md):n ja [asetukset.md](asetukset.md):n avoimista kysymyksistä:

- Mitkä ovat kampuksen oikeat aukioloajat? Poikkeavatko ne päivittäin tai kampuksittain?
- Mitä ketjutus tarkoittaa tarkasti (peräkkäiset varaukset samalle henkilölle vai samalle koneelle)?
- Kuinka pitkälle eteenpäin voi varata?
- Onko sisäänkirjauksen aikaikkuna (10 min ennen, 15 min jälkeen) sopiva? Miten sisäänkirjaus tehdään (sovelluksen painike vai kulkulätkä)?
- Mikä on sanktio tyhjistä varauksista? Rajattu pois nykyisistä speksistä.
- Varaako tapahtuma aina kaikki kampuksen pelipisteet?
- Onko istunnon pituus 30 päivää sopiva? Riittääkö sähköpostikoodi ilman salasanaa?
- Kuuluuko oven pääsynhallinta (kulkulätkä) tähän järjestelmään vai vain aukioloaikojen noudattaminen?
- Pitäisikö vähimmäis- ja enimmäiskeston olla asetuksia vai kiinteitä? Tilaus kutsuu niitä ehdottomiksi.
- Kuka saa muuttaa asetuksia: vain SuperAdmin vai myös Admin?
- Mitkä ovat kampuksen tilan säännöt ([tilan-saannot.md](tilan-saannot.md))?
- Mikä on ilmoitusten kanava (sähköposti, sovellus, molemmat)?
