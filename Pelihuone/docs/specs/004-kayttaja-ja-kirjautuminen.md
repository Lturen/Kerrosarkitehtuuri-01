# 004 – Käyttäjä ja kirjautuminen

Lähteet: [Tilaus.md](../Tilaus.md), [Domain.md](../Domain.md), [asetukset.md](../asetukset.md). Speksit [001](001-varaa-pelipiste.md), [002](002-jarjesta-tapahtuma.md) ja [003](003-kirjaudu-sisaan-ja-raukeaminen.md) olettavat kirjautuneen käyttäjän. Tämä speksi kuvaa, miten käyttäjä syntyy ja tunnistetaan.

Tilaus: "Kirjautuminen järjestelmään: Koulun sähköposti. Tähän tulee kirjautumistunnus. Tarkistus sähköpostissa, sisällettävä 'xamk, edu.xamk'."

## Tavoite

Koulun sähköpostilla voi kirjautua järjestelmään. Ensimmäisellä kirjautumisella käyttäjälle syntyy tili ja rooli sähköpostin päätteen mukaan. Muut kuin koulun sähköpostit hylätään.

## Oletukset

| # | Oletus | Tila |
|---|---|---|
| O1 | Sallitut päätteet ovat `@xamk.fi` ja `@edu.xamk.fi`. Tarkistus tehdään päätteestä, ei `contains`-haulla (K2). | Päätetty (Domain.md) |
| O2 | Tili syntyy automaattisesti ensimmäisellä onnistuneella kirjautumisella. Ylläpito ei luo tilejä käsin. | Odottaa asiakkaan vahvistusta |
| O3 | Rooli annetaan päätteen mukaan: `@edu.xamk.fi` → Opiskelija, `@xamk.fi` → Henkilökunta. | Odottaa asiakkaan vahvistusta |
| O4 | Admin ja SuperAdmin -roolit annetaan vain erikseen (K3). Niiden antaminen on oma speksinsä. | Päätetty |
| O5 | Ensimmäinen SuperAdmin tulee asetuksista ([asetukset.md](../asetukset.md)), ei järjestelmän luomasta oletustilistä. Kun sähköposti on asetuksissa, käyttäjä saa roolin SuperAdmin ensimmäisellä kirjautumisella. | Odottaa asiakkaan vahvistusta |
| O6 | Sähköposti normalisoidaan: välilyönnit reunoilta poistetaan ja kirjainkoko ei merkitse (`Matti@Edu.Xamk.fi` ja `matti@edu.xamk.fi` ovat sama käyttäjä). | Päätetty |
| O7 | Ensimmäisellä kirjautumisella käyttäjältä kysytään nimi. Puhelinnumero on vapaaehtoinen. | Odottaa asiakkaan vahvistusta |
| O8 | Kulkulätkän tunniste (KulkulätkäId) tallennetaan, jos se annetaan, mutta sitä ei käytetä mihinkään tässä versiossa. | Päätetty |
| O9 | Kirjautumisen tapa on sähköpostiin lähetettävä kertakäyttökoodi ilman salasanaa. Se on kuvattu speksissä [005](005-sahkopostikoodi-kirjautuminen.md) ja [ADR 0002](../adr/0002-kirjautuminen-sahkopostikoodilla.md). Tämä speksi kuvaa, kuka saa tilin ja roolin. | Päätetty |
| O10 | Käyttäjälle on yksi tili. Sähköpostin vaihto ei kuulu tähän versioon. | Päätetty |

## Käyttäjätarinat

- Opiskelijana haluan kirjautua koulun sähköpostilla, jotta voin varata pelipisteen.
- Henkilökunnan jäsenenä haluan kirjautua omalla sähköpostillani ja saada oikeuden järjestää tapahtumia.
- Ylläpitäjänä haluan, että vain koulun väki pääsee varaamaan.

## Hyväksymiskriteerit

### Onnistuneet tilanteet

**A1. Opiskelija kirjautuu ensimmäisen kerran**
- Given järjestelmässä ei ole käyttäjää `matti@edu.xamk.fi`
- When hän kirjautuu tällä sähköpostilla ja antaa nimen "Matti Meikäläinen"
- Then käyttäjälle syntyy tili roolilla Opiskelija, ja hän on kirjautunut sisään (K1, K2, O3)

**A2. Henkilökunta kirjautuu ensimmäisen kerran**
- Given järjestelmässä ei ole käyttäjää `opettaja@xamk.fi`
- When hän kirjautuu tällä sähköpostilla
- Then tilille annetaan rooli Henkilökunta, ja hän voi luoda tapahtuman (O3, 002 K4)

**A3. Palaava käyttäjä**
- Given käyttäjä `matti@edu.xamk.fi` on jo olemassa
- When hän kirjautuu uudelleen
- Then kirjautuminen onnistuu samalle tilille, uutta tiliä ei luoda eikä nimeä kysytä uudelleen (K1)

**A4. Sähköpostin kirjainkoko ei merkitse**
- Given käyttäjä `matti@edu.xamk.fi` on olemassa
- When joku kirjautuu osoitteella ` Matti@EDU.xamk.fi ` (isot kirjaimet ja välilyönnit)
- Then hänet tunnistetaan samaksi käyttäjäksi eikä uutta tiliä synny (O6)

**A5. Ensimmäinen SuperAdmin**
- Given asetuksissa on SuperAdmin-sähköposti `paaadmin@xamk.fi` eikä käyttäjää ole vielä
- When hän kirjautuu ensimmäistä kertaa
- Then tilille annetaan rooli SuperAdmin (O5)

**A6. Rooli säilyy kirjautumisten välillä**
- Given käyttäjällä on rooli Admin
- When hän kirjautuu uudelleen
- Then rooli on yhä Admin eikä sitä nollata päätteen mukaiseksi (O4)

**A7. Vapaaehtoiset tiedot**
- Given uusi käyttäjä kirjautuu ensimmäisen kerran
- When hän antaa nimen mutta ei puhelinnumeroa eikä kulkulätkän tunnistetta
- Then tili luodaan ilman niitä (O7, O8)

**A8. Kirjautumaton käyttäjä näkee julkiset näkymät**
- Given käyttäjä ei ole kirjautunut
- When hän avaa näkymän "vapaana nyt" tai kalenterin
- Then näkymät toimivat (001 A5 ja A6). Varaaminen vaatii kirjautumisen.

### Hylkäykset

Jokainen hylkäys antaa selkeän virheilmoituksen, eikä tiliä luoda tai kirjautumista tehdä.

| # | Given | When | Then | Sääntö |
|---|---|---|---|---|
| H1 | – | kirjaudutaan osoitteella `matti@gmail.com` | hylätään: vain koulun sähköposti kelpaa | K2 |
| H2 | – | kirjaudutaan osoitteella `matti@xamk.fi.example.com` | hylätään: pääte ei täsmää | K2 |
| H3 | – | kirjaudutaan osoitteella `xamk.fi@gmail.com` | hylätään: pääte ei ole `@xamk.fi` | K2 |
| H4 | – | kirjaudutaan osoitteella `matti@opiskelija.xamk.fi` | hylätään: alidomain ei ole sallittu | K2 |
| H5 | – | kirjaudutaan osoitteella `matti@edu.xamk.fi.` (piste lopussa) tai `@edu.xamk.fi` ilman paikallista osaa | hylätään: virheellinen sähköposti | K2 |
| H6 | – | sähköposti on tyhjä tai ei sisällä `@`-merkkiä | hylätään: virheellinen sähköposti | K2 |
| H7 | – | kirjaudutaan osoitteella, jossa on kaksi `@`-merkkiä (`a@b@xamk.fi`) | hylätään: virheellinen sähköposti | K2 |
| H8 | Käyttäjä on uusi | nimi puuttuu ensimmäisellä kirjautumisella | hylätään: nimi on pakollinen | O7 |
| H9 | Kaksi pyyntöä samalle uudelle sähköpostille saapuu samanaikaisesti | molemmat yrittävät luoda tilin | vain yksi tili syntyy, toinen pyyntö tunnistaa jo luodun tilin eikä luo toista | K1 |
| H10 | Osoite on SuperAdmin-asetuksissa | joku yrittää kirjautua sillä antamatta oikeaa koodia | kirjautuminen hylätään eikä SuperAdmin-oikeutta anneta | O5, 005 H3 |
| H11 | Käyttäjä ei ole kirjautunut | yrittää varata pelipisteen | hylätään: kirjautuminen vaaditaan | 001 |
| H12 | Kirjautunut käyttäjä on Opiskelija | yrittää muuttaa oman roolinsa | hylätään: rooleja ei voi muuttaa itse | K3 |
| H13 | Puhelinnumero on annettu muodossa, joka ei ole numero | tallennetaan | hylätään: virheellinen puhelinnumero | – |

## Ei-tavoitteet

Tämä speksi ei kata seuraavia:

- Koodin lähetys, vahvistus ja istunto. Ne on kuvattu speksissä [005](005-sahkopostikoodi-kirjautuminen.md).
- Admin-oikeuksien antaminen ja poisto sekä admin-sivusto. Ne ovat oma speksinsä (K3).
- Käyttäjän poisto, tilin deaktivointi ja tietojen poisto (esim. GDPR-pyynnöt).
- Sähköpostin vaihto (O10) ja nimen tai puhelinnumeron muokkaus. Kirjautuminen luo tilin, mutta profiilin muokkausta ei vielä ole.
- Kulkulätkän käyttö huoneeseen pääsyyn (O8).
- Vierailijat ja muut kuin koulun sähköpostit.
- Salasanat. Niitä ei ole ([ADR 0002](../adr/0002-kirjautuminen-sahkopostikoodilla.md)).
- Kielivalinta (FI/EN) ja ulkoasu.
- Tallennustapa ja teknologia.

## Jäljitettävyys

| Sääntö | Kriteerit |
|---|---|
| K1 | A1, A3, A4, H9 |
| K2 | A1, H1, H2, H3, H4, H5, H6, H7 |
| K3 | H12 |
| K4 | A2 (rooli saadaan Henkilökunta) |
