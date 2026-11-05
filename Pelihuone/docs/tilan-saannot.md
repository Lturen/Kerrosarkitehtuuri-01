# Tilan säännöt – Pelihuone

**Luonnos. Asiakkaan on vahvistettava ja täydennettävä sisältö ennen julkaisua.**

Tämä on lähde sivulle "Tilan säännöt" ([ui.md](ui.md)). Havainnot sanovat: "Tilakäyttäytymisen säännöt sovelluksessa saatavilla" ja "Tilassa puhdistusliinoja pintojen pyyhintään" ([Havainnot.md](Havainnot.md)). Muut kohdat tulevat järjestelmän omista säännöistä, joten ne ovat tosia riippumatta siitä, mitä asiakas vielä lisää.

Sivun tekstit tallennetaan käännöstiedostoihin (`fi.json` ja `en.json`). Luvut (esimerkiksi sisäänkirjauksen ikkuna) haetaan asetuksista ([asetukset.md](asetukset.md)), jotta ne eivät vanhene tekstissä.

## Suomeksi

### Ennen tuloa
- Varaa pelipiste etukäteen sovelluksessa. Varauksessa valitaan pelipisteen numero ja aika.
- Varauksen kesto on vähintään {minBookingMinutes} minuuttia ja enintään {maxBookingMinutes} minuuttia.
- Voit varata vain yhden pelipisteen kerrallaan. Peräkkäisiä varauksia ei voi ketjuttaa.
- Jos et pääse paikalle, peru varaus ennen sen alkua. Silloin piste vapautuu muille.
- Tapahtuman aikana tila on varattu kokonaan, eikä yksittäisvarauksia voi tehdä.

### Saapuessasi
- Kirjaudu sisään varaukseesi sovelluksessa {checkInOpensMinutesBefore} minuuttia ennen alkua ja viimeistään {checkInGraceMinutes} minuuttia alkamisen jälkeen. Jos et kirjaudu sisään, varaus raukeaa ja piste vapautuu muille.
- Käytä vain varaamaasi pelipistettä varauksesi aikana.

### Käytön jälkeen
- Pyyhi käyttämäsi pinnat tilassa olevilla puhdistusliinoilla.
- Jätä pelipiste siistiksi seuraavalle käyttäjälle.

### Asiakkaan täydennettävät kohdat
- Ruoka ja juoma tilassa.
- Melu ja käyttäytyminen.
- Laitteiden käyttö (omat tallennukset, ohjelmien asennus, laitteiden irrottaminen).
- Vierailijat ja ei-opiskelijat.
- Mitä tehdään, jos laite on rikki.

## In English

### Before you come
- Book a gaming station in advance in the app. You choose the station number and time.
- A booking lasts at least {minBookingMinutes} minutes and at most {maxBookingMinutes} minutes.
- You can book only one station at a time. Back-to-back bookings cannot be chained.
- If you cannot make it, cancel before the booking starts. The station is then free for others.
- During an event the whole room is reserved, and individual bookings cannot be made.

### When you arrive
- Check in to your booking in the app from {checkInOpensMinutesBefore} minutes before it starts until {checkInGraceMinutes} minutes after it starts. If you do not check in, the booking expires and the station is freed for others.
- Use only the station you booked during your booking.

### After use
- Wipe the surfaces you used with the cleaning cloths provided in the room.
- Leave the station tidy for the next user.

### To be completed by the customer
- Food and drink in the room.
- Noise and behaviour.
- Use of equipment (own saves, installing software, unplugging devices).
- Visitors and non-students.
- What to do if equipment is broken.
