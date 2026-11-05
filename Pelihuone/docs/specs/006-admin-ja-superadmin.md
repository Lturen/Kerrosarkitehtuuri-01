# 006 – Admin ja superadmin

Lähteet: [Tilaus.md](../Tilaus.md), [Domain.md](../Domain.md), [asetukset.md](../asetukset.md). Täydentää speksejä [004](004-kayttaja-ja-kirjautuminen.md) ja [005](005-sahkopostikoodi-kirjautuminen.md).

Tilaus: "Superadmin joka voi lisätä admin oikeuksia, admin sivusto ylläpitäjille."

## Tavoite

SuperAdmin antaa ja poistaa Admin-oikeuksia. Admin ja SuperAdmin pääsevät admin-sivustolle, jossa ylläpidetään uutisia, pelejä ja toivepyyntöjä sekä järjestetään tapahtumia. Roolimuutokset kirjataan jäljitettävästi.

## Oletukset

| # | Oletus | Tila |
|---|---|---|
| O1 | Roolit ovat järjestyksessä: Opiskelija < Henkilökunta < Admin < SuperAdmin. "Tai ylempi" tarkoittaa tätä järjestystä, joten Admin ja SuperAdmin voivat myös järjestää tapahtumia (K4). | Päätetty |
| O2 | SuperAdmin-rooli tulee vain asetuksista (004 O5). Sovelluksessa sitä ei voi antaa eikä poistaa (K12). | Päätetty |
| O3 | Admin-rooli voidaan antaa vain käyttäjälle, jolla on jo tili eli joka on kirjautunut vähintään kerran. Roolia ei anneta ennakkoon pelkälle sähköpostille. | Odottaa asiakkaan vahvistusta |
| O4 | Kun Admin-rooli poistetaan, käyttäjän rooli palautuu sähköpostin päätteen mukaiseen alkurooliin (K9). | Päätetty |
| O5 | Admin-sivusto: Admin ja SuperAdmin hallitsevat uutisia ([007](007-uutiset.md)), pelejä ja toivepyyntöjä ([008](008-pelilista-ja-toivepyynnot.md)) ja tapahtumia ([002](002-jarjesta-tapahtuma.md)). Vain SuperAdmin näkee käyttäjälistan, hallitsee rooleja, näkee roolimuutoshistorian ja hallinnoi kampuksia ja pelipisteitä ([010](010-kampus-ja-pelipisteet.md)). | Odottaa asiakkaan vahvistusta |
| O6 | Adminilla ei ole oikeutta perua toisten varauksia tässä versiossa (V9 pätee kaikille). | Odottaa asiakkaan vahvistusta |
| O7 | Asetuksia ([asetukset.md](../asetukset.md)) ei muokata admin-sivustolta, vaan ne ovat tiedostossa tai ympäristössä. | Päätetty |
| O8 | Roolin muutos tulee voimaan heti ilman uutta kirjautumista (005 O8). | Päätetty |
| O9 | Roolimuutoshistoriaa ei voi muokata eikä poistaa. | Päätetty |
| O10 | Jos SuperAdmin-sähköposti poistetaan asetuksista, käyttäjän rooli palautuu alkurooliin seuraavalla pyynnöllä. | Päätetty |

## Käyttäjätarinat

- SuperAdminina haluan antaa Admin-oikeudet luotetuille henkilöille ja poistaa ne, kun tarve loppuu.
- Adminina haluan hallita uutisia, pelejä ja toivepyyntöjä, jotta tila pysyy ajan tasalla.
- SuperAdminina haluan nähdä, kuka on antanut kenelle oikeuksia ja milloin.

## Hyväksymiskriteerit

### Onnistuneet tilanteet

**A1. SuperAdmin antaa Admin-oikeuden henkilökunnalle**
- Given käyttäjä `opettaja@xamk.fi` on roolissa Henkilökunta ja SuperAdmin on kirjautunut
- When SuperAdmin antaa hänelle roolin Admin
- Then käyttäjän rooli on Admin (K3, K13)

**A2. Admin-oikeus opiskelijalle**
- Given käyttäjä `matti@edu.xamk.fi` on roolissa Opiskelija
- When SuperAdmin antaa hänelle roolin Admin
- Then rooli on Admin (O1)

**A3. Muutos tulee voimaan heti**
- Given käyttäjällä on voimassa oleva istunto
- When SuperAdmin antaa hänelle roolin Admin
- Then hänen seuraava pyyntönsä samalla istunnolla käsitellään roolilla Admin (005 A8)

**A4. Admin-oikeuden poisto palauttaa alkuroolin**
- Given `matti@edu.xamk.fi` on Admin
- When SuperAdmin poistaa Admin-roolin
- Then rooli on Opiskelija (O4, K9)

**A5. Alkurooli henkilökunnalle**
- Given `opettaja@xamk.fi` on Admin
- When SuperAdmin poistaa Admin-roolin
- Then rooli on Henkilökunta (O4, K9)

**A6. Roolimuutos kirjataan**
- Given SuperAdmin antaa tai poistaa Admin-roolin
- When muutos on tehty
- Then historiaan syntyy rivi: muutoksen tekijä, kohdekäyttäjä, vanha rooli, uusi rooli ja aika (K14)

**A7. Roolimuutoshistorian katselu**
- Given historiassa on useita rivejä
- When SuperAdmin avaa historian
- Then rivit näkyvät uusin ensin

**A8. Käyttäjälistan haku**
- Given järjestelmässä on käyttäjiä
- When SuperAdmin hakee hakusanalla `matti`
- Then listassa näkyvät käyttäjät, joiden nimessä tai sähköpostissa hakusana esiintyy (kirjainkoolla ei ole väliä), ja jokaisen rooli

**A9. Haku ilman tuloksia**
- Given mikään käyttäjä ei vastaa hakusanaa
- When SuperAdmin hakee
- Then lista on tyhjä eikä virhettä tule

**A10. Admin-sivuston pääsy**
- Given käyttäjä on roolissa Admin tai SuperAdmin
- When hän avaa admin-sivuston
- Then hän näkee uutisten, pelien, toivepyyntöjen ja tapahtumien hallinnan. Käyttäjälistan, roolit ja kampusten hallinnan näkee vain SuperAdmin (K15)

**A11. SuperAdmin voi tehdä kaiken, minkä Admin voi**
- Given käyttäjä on SuperAdmin
- When hän järjestää tapahtuman tai julkaisee uutisen
- Then toiminto onnistuu (O1, K4)

**A12. Admin-oikeuden menetys vaikuttaa heti**
- Given Admin on kirjautuneena admin-sivustolla
- When SuperAdmin poistaa hänen Admin-roolinsa
- Then hänen seuraava admin-pyyntönsä hylätään (K15)

**A13. SuperAdmin-sähköposti poistuu asetuksista**
- Given käyttäjällä on rooli SuperAdmin asetusten perusteella
- When hänen sähköpostinsa poistetaan asetuksista
- Then seuraavalla pyynnöllä hänen roolinsa on alkurooli (O10)

### Hylkäykset

| # | Given | When | Then | Sääntö |
|---|---|---|---|---|
| H1 | Käyttäjä on Admin | yrittää antaa toiselle Admin-roolin | hylätään: vain SuperAdmin voi antaa roolin | K3 |
| H2 | Käyttäjä on Opiskelija tai Henkilökunta | yrittää antaa tai poistaa roolin | hylätään: ei oikeutta | K3, K15 |
| H3 | Käyttäjä ei ole kirjautunut | yrittää antaa roolin | hylätään: kirjautuminen vaaditaan | K3 |
| H4 | Kohdekäyttäjää ei ole olemassa | SuperAdmin antaa roolin tuntemattomalle sähköpostille | hylätään: käyttäjää ei löydy, vastaus kertoo, että käyttäjän on kirjauduttava ensin | O3 |
| H5 | Kohde on jo Admin | SuperAdmin antaa Admin-roolin uudelleen | hylätään: käyttäjä on jo Admin | K13 |
| H6 | Kohde ei ole Admin | SuperAdmin yrittää poistaa Admin-roolin | hylätään: käyttäjä ei ole Admin | K13 |
| H7 | – | SuperAdmin yrittää antaa SuperAdmin-roolin | hylätään: SuperAdmin-rooli tulee vain asetuksista | K12 |
| H8 | Kohde on SuperAdmin | SuperAdmin yrittää poistaa SuperAdmin-roolin (omansa tai toisen) | hylätään: SuperAdmin-rooli tulee vain asetuksista | K12 |
| H9 | – | roolia Henkilökunta tai Opiskelija yritetään asettaa käsin | hylätään: ne annetaan sähköpostin päätteestä | K9, K13 |
| H10 | Käyttäjä on Opiskelija tai Henkilökunta | avaa admin-sivuston | hylätään: ei oikeutta | K15 |
| H11 | Käyttäjä on Admin | avaa käyttäjälistan, roolit tai historian | hylätään: vain SuperAdmin | K15 |
| H12 | Kaksi SuperAdminia antaa saman käyttäjän roolin samanaikaisesti | molemmat pyynnöt saapuvat yhtä aikaa | vain toinen onnistuu, toinen saa virheen "jo Admin" | K13 |
| H13 | Historian rivi on olemassa | joku yrittää muokata tai poistaa sitä | ei ole toimintoa, pyyntö hylätään | O9 |
| H14 | Admin | yrittää perua toisen käyttäjän varauksen | hylätään: voi perua vain oman varauksen | V9, O6 |

## Ei-tavoitteet

Tämä speksi ei kata seuraavia:

- Uutisten, pelien ja toivepyyntöjen sisältö (speksit [007](007-uutiset.md) ja [008](008-pelilista-ja-toivepyynnot.md)).
- Roolin Henkilökunta antaminen käsin. Se tulee sähköpostin päätteestä.
- Rooliehdotukset, hyväksymisprosessit ja määräaikaiset roolit.
- Admin-oikeuksien antaminen ennen kuin käyttäjä on kirjautunut (O3).
- Käyttäjän esto, poisto ja deaktivointi.
- Asetusten muokkaus sivustolta (O7).
- Muiden varausten peruminen adminin toimesta (O6).
- Historian vienti ja haku. Historia vain luetaan listana.
- Ilmoitus käyttäjälle roolin muutoksesta.
- Tallennustapa ja teknologia.

## Jäljitettävyys

| Sääntö | Kriteerit |
|---|---|
| K3 | A1, H1, H2, H3 |
| K4 | A11 |
| K9 | A4, A5, H9 |
| K12 | A13, H7, H8 |
| K13 | A1, A2, A4, A5, H5, H6, H9, H12 |
| K14 | A6, A7 |
| K15 | A8, A10, A12, H2, H10, H11 |
| V9 | H14 |
