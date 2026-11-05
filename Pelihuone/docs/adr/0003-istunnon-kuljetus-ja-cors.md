# ADR 0003 – Istunnon kuljetus ja CORS

Tila: ehdotettu
Päivämäärä: 2026-11-05

## Konteksti

Frontend (React) ja API ovat erillisiä sovelluksia, jotka voivat toimia eri osoitteissa. Kirjautumisen jälkeen käyttäjällä on istunto, joka on voimassa 30 päivää ([ADR 0002](0002-kirjautuminen-sahkopostikoodilla.md)). Ratkaistavaa on, miten istunnon tunniste kulkee selaimen ja palvelimen välillä ja mitkä lähteet saavat kutsua API:a.

## Vaihtoehdot

### A. Istunnon tunniste `Authorization: Bearer` -otsikossa, tallennus selaimen `localStorage`:een
Frontend lähettää tunnisteen joka pyynnössä otsikossa. Tunniste on satunnainen merkkijono, jonka palvelin tunnistaa omasta tallennuksestaan.

### B. Istunnon tunniste `HttpOnly`-evästeessä
Palvelin asettaa evästeen. Selain lähettää sen automaattisesti. JavaScript ei näe tunnistetta.

### C. JWT-token
Palvelin allekirjoittaa tokenin, eikä sen tarkistus vaadi tallennusta.

## Päätös

Valitaan **A**. CORS sallii vain asetuksissa luetellut lähteet ([asetukset.md](../asetukset.md)). Wildcard (`*`) ei ole sallittu.

## Seuraukset

**Hyvät**
- Yksinkertainen erillisen frontendin kanssa: ei evästeiden `SameSite`-, domain- eikä HTTPS-rajoituksia kehityksessä.
- Ei CSRF-riskiä, koska selain ei lähetä otsikkoa automaattisesti.
- Uloskirjautuminen mitätöi istunnon palvelimella heti, koska tunniste on satunnainen eikä JWT ([arkkitehtuuri.md](../arkkitehtuuri.md): ei JWT-kirjastoa).
- Roolin muutos tulee voimaan heti, koska rooli luetaan tietokannasta joka pyynnöllä (K10).

**Huonot**
- `localStorage` on luettavissa JavaScriptillä. XSS-hyökkäys voisi varastaa tunnisteen. Riskiä vähentää, että uutiset ja muu sisältö on pelkkää tekstiä (U2) ja frontend ei käytä `dangerouslySetInnerHTML`:ää (arkkitehtuuri.md, Frontendin kiellot 6 ja 8).
- Frontendin on lisättävä otsikko joka pyyntöön, ja se tapahtuu yhdessä paikassa (`api/client.ts`).
- Varastettu tunniste toimii, kunnes se vanhenee tai käyttäjä kirjautuu ulos.

**Miksi ei B:** evästeet vaativat `SameSite`- ja CSRF-suojauksen ja saman verkkotunnuksen tai tarkan CORS-kättelyn. Tämä on enemmän asetettavaa erillisen kehityspalvelimen kanssa. B on parempi XSS-suojaus, mutta tässä sisältö on tekstiä ja uhka on pienempi.

**Miksi ei C:** ei voida mitätöidä ennen vanhenemista ilman estolistaa, ja rooli jäisi vanhaksi. Tämä rikkoisi K10:n.

## Mitä tämä ei ratkaise

- Tietoturvaotsikoita (CSP, HSTS) ja HTTPS:n käyttöönottoa palvelimella.
- Tunnisteen kierrätystä (refresh). Voimassaolon päätyttyä pyydetään uusi koodi.
