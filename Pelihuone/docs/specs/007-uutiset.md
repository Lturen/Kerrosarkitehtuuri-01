# 007 – Uutiset

Lähteet: [Tilaus.md](../Tilaus.md), [Domain.md](../Domain.md), [asetukset.md](../asetukset.md). Roolit ja admin-sivusto: [006](006-admin-ja-superadmin.md).

Tilaus: "Pelitilan uutiset etusivulla."

## Tavoite

Ylläpitäjä (Admin tai SuperAdmin) julkaisee pelitilan uutisia, ja ne näkyvät kaikille etusivulla.

## Oletukset

| # | Oletus | Tila |
|---|---|---|
| O1 | Uutiset näkyvät kaikille, myös kirjautumattomille. | Päätetty |
| O2 | Etusivu näyttää enintään 5 uusinta uutista, uusin ensin. Vanhemmat löytyvät uutislistasta. | Odottaa asiakkaan vahvistusta |
| O3 | Otsikko on 1–100 merkkiä ja sisältö 1–5000 merkkiä. Sisältö on pelkkää tekstiä: rivinvaihdot säilyvät, mutta HTML ja muu merkintä näytetään sellaisenaan tekstinä. | Päätetty |
| O4 | Uutinen julkaistaan heti tallennettaessa. Ajastettua julkaisua ei ole. | Odottaa asiakkaan vahvistusta |
| O5 | Kuka tahansa Admin tai SuperAdmin voi muokata ja poistaa kenen tahansa uutista. | Odottaa asiakkaan vahvistusta |
| O6 | Julkaisuaika ja kirjoittaja asetetaan palvelimella. Muokkaus päivittää muokkausajan, mutta ei julkaisuaikaa tai kirjoittajaa. | Päätetty |
| O7 | Uutinen kirjoitetaan yhdellä kielellä, eikä sitä käännetä. Käyttöliittymän kielivalinta ei vaikuta uutisen sisältöön. | Odottaa asiakkaan vahvistusta |
| O8 | Poistettu uutinen poistuu kokonaan. Arkistoa tai palautusta ei ole. | Päätetty |

## Käyttäjätarinat

- Kävijänä haluan nähdä etusivulla pelitilan ajankohtaiset uutiset.
- Ylläpitäjänä haluan julkaista, muokata ja poistaa uutisia.

## Hyväksymiskriteerit

### Onnistuneet tilanteet

**A1. Admin julkaisee uutisen**
- Given käyttäjä on Admin
- When hän julkaisee uutisen otsikolla "Uusi peli: Mario Kart" ja sisällöllä "Switchille on tullut uusi peli."
- Then uutinen tallennetaan, julkaisuaika on palvelimen nykyhetki ja kirjoittaja on kyseinen Admin, ja uutinen näkyy etusivulla ylimpänä (U1, U3)

**A2. SuperAdmin voi julkaista**
- Given käyttäjä on SuperAdmin
- When hän julkaisee uutisen
- Then uutinen julkaistaan (006 O1)

**A3. Uutiset ovat kaikkien nähtävillä**
- Given käyttäjä ei ole kirjautunut
- When hän avaa etusivun
- Then uutiset näkyvät (O1)

**A4. Järjestys ja määrä**
- Given uutisia on 7
- When kuka tahansa avaa etusivun
- Then näkyvät 5 uusinta, uusin ensin (U4)

**A5. Koko uutislista**
- Given uutisia on 7
- When kuka tahansa avaa uutislistan
- Then kaikki 7 näkyvät uusin ensin (O2)

**A6. Yksittäisen uutisen katselu**
- Given uutinen on olemassa
- When kuka tahansa avaa uutisen
- Then näkyvät otsikko, sisältö, julkaisuaika ja kirjoittajan nimi

**A7. Muokkaus**
- Given uutinen on julkaistu
- When Admin muokkaa otsikkoa ja sisältöä
- Then uudet tiedot tallentuvat, muokkausaika päivittyy ja julkaisuaika ja kirjoittaja pysyvät ennallaan (O6)

**A8. Toinen ylläpitäjä muokkaa**
- Given uutisen on kirjoittanut Admin A
- When Admin B muokkaa sitä
- Then muokkaus onnistuu ja kirjoittaja pysyy A:na (O5, O6)

**A9. Poisto**
- Given uutinen on julkaistu
- When Admin poistaa sen
- Then uutinen poistuu etusivulta ja listasta (O8)

**A10. Raja-arvot**
- Given Admin julkaisee uutisen
- When otsikko on 1 tai 100 merkkiä ja sisältö 1 tai 5000 merkkiä
- Then uutinen hyväksytään (U2)

**A11. Merkintä näkyy tekstinä**
- Given Admin julkaisee uutisen, jonka sisältö on `<b>Hei</b> <script>x</script>`
- When uutinen näytetään
- Then sisältö näkyy sellaisenaan tekstinä eikä sitä tulkita HTML:ksi (O3)

**A12. Ei uutisia**
- Given uutisia ei ole
- When kuka tahansa avaa etusivun
- Then uutisosio kertoo, ettei uutisia ole, eikä virhettä tule

### Hylkäykset

| # | Given | When | Then | Sääntö |
|---|---|---|---|---|
| H1 | Käyttäjä on Opiskelija tai Henkilökunta | yrittää julkaista uutisen | hylätään: ei oikeutta | U1 |
| H2 | Käyttäjä ei ole kirjautunut | yrittää julkaista uutisen | hylätään: kirjautuminen vaaditaan | U1 |
| H3 | – | otsikko puuttuu tai on pelkkiä välilyöntejä | hylätään: otsikko on pakollinen | U2 |
| H4 | – | sisältö puuttuu tai on pelkkiä välilyöntejä | hylätään: sisältö on pakollinen | U2 |
| H5 | – | otsikko on 101 merkkiä | hylätään: otsikko liian pitkä | U2 |
| H6 | – | sisältö on 5001 merkkiä | hylätään: sisältö liian pitkä | U2 |
| H7 | Käyttäjä on Opiskelija | yrittää muokata tai poistaa uutisen | hylätään: ei oikeutta | U1 |
| H8 | Uutista ei ole olemassa | muokataan tai poistetaan tunnisteella 999 | hylätään: uutista ei löydy | – |
| H9 | Admin julkaisee uutisen | pyynnössä on mukana julkaisuaika tai kirjoittaja | annetut arvot ohitetaan, palvelin asettaa ne | U3 |
| H10 | Uutinen on poistettu | joku avaa sen vanhalla osoitteella | hylätään: uutista ei löydy | O8 |
| H11 | Kaksi ylläpitäjää poistaa saman uutisen samanaikaisesti | molemmat pyynnöt saapuvat | toinen onnistuu ja toinen saa virheen "ei löydy" | – |

## Ei-tavoitteet

Tämä speksi ei kata seuraavia:

- Uutisen ajastettu julkaisu, luonnokset ja arkisto (O4, O8).
- Kuvat, liitteet, muotoilu ja linkit (O3).
- Uutisen käännökset FI/EN (O7).
- Kommentit, tykkäykset ja jakaminen.
- Ilmoitus uudesta uutisesta sähköpostitse.
- Muokkaushistoria ja versiot.
- Uutisten haku ja suodatus.
- Ulkoasu (Xamkin värit, [ui.md](../ui.md)).
- Tallennustapa ja teknologia.

## Jäljitettävyys

| Sääntö | Kriteerit |
|---|---|
| U1 | A1, H1, H2, H7 |
| U2 | A10, H3, H4, H5, H6 |
| U3 | A1, A7, H9 |
| U4 | A4 |
