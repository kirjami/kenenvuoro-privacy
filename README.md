# Kenen vuoro? – Tietosuojaseloste / Privacy Policy

**[Suomeksi](#suomeksi) · [English](#english)**

*Viimeksi päivitetty / Last updated: 10.12.2026*

---

<a id="suomeksi"></a>

# Suomeksi – Tietosuojaseloste

Tämä tietosuojaseloste koskee Android-sovellusta **Kenen vuoro?** (paketti `fi.midestouch.kenenvuoro`), jonka julkaisija on **Mide's Touch** ("kehittäjä").

## Lyhyesti

- Sovellus **ei kerää, tallenna eikä lähetä henkilötietoja kehittäjälle tai millekään palvelimelle.**
- Sovelluksessa ei ole käyttäjätilejä, mainoksia, analytiikkaa eikä kaatumisraportointia.
- Peli-illan tiedot pysyvät pelaajien puhelimissa ja liikkuvat vain saman paikallisverkon (Wi-Fi tai puhelimen hotspot) sisällä.
- Vain jos käytät valinnaista BoardGameGeek-hakua tai kokoelman tuontia, hakemasi pelin nimi tai BGG-käyttäjätunnuksesi lähetetään BoardGameGeekille (ks. alla). Pelaajien nimiä ei lähetetä.

## Mitä tietoja sovellus käsittelee

Sovellus on lautapeli-illan vuoronseuranta. Käsiteltävät tiedot ovat tietoja, jotka käyttäjät itse syöttävät tai jotka syntyvät pelatessa:

- pelaajien nimet ja valinnaiset puhuttavat nimen muodot (esim. isännän, pelaajien ja vieraiden nimet)
- pelaajan väri, paikka pöydässä ja pelin asetukset
- pelattavan pelin nimi (valinnainen) ja BoardGameGeekistä haetut tiedot valitusta pelistä (pelaajamäärä, peliaika, vaikeus)
- pelihistoria: päättyneen pelin nimi, pelaajamäärä, kesto ja kierrokset (ei pelaajien nimiä)
- jos tuot BGG-kokoelman: BGG-käyttäjätunnuksesi ja omistamiesi pelien lista
- pelin aikana syntyvät tiedot: vuorojen kestot, vuoromäärät, hoputukset ja pelin kokonaisaika
- liittymiskoodi, isännän verkko-osoite sekä laitteelle luotu satunnainen tunniste, jonka avulla vieras voi liittyä uudelleen samaan peliin

Nämä tiedot eivät kerro käyttäjän henkilöllisyydestä kehittäjälle. Kehittäjä ei saa tietoja missään vaiheessa.

## Missä tiedot säilyvät

- **Isännän puhelin** tallentaa meneillään olevan peli-illan tilan ja isännän nimen sovelluksen yksityiseen tallennustilaan, jotta peliä voi jatkaa, jos sovellus suljetaan. Lisäksi se muistaa aiemmin pelanneiden nimet ja heidän viimeksi käyttämänsä värin (enintään 60 henkilöä), jotta nimiä voi ehdottaa kirjoitettaessa ja värin voi antaa oletuksena. Muisti on vain laitteella. Isännän puhelin tallentaa myös pelihistorian ja tuodun BGG-kokoelman (tunnus ja pelilista) laitteelle.
- **Vieraan puhelin** tallentaa oman nimensä, isännän osoitteen, liittymiskoodin ja laitetunnisteen, jotta liittyminen onnistuu uudelleen.
- Tiedot on **jätetty pois** Androidin pilvivarmuuskopioinnista ja laitteelta toiselle siirrosta.
- Peli-illan aikana pelin tila (nimet, värit, ajat jne.) lähetetään isännän puhelimesta peliin liittyneille vieraiden puhelimille, jotta kaikki näkevät saman pöydän.

## Verkkoyhteys

Sovellus käyttää internet-oikeutta ensisijaisesti siksi, että puhelimet voivat avata yhteyden toisiinsa **paikallisverkossa**. Yhteys muodostetaan suoraan isännän ja vieraan puhelimen välille liittymiskoodilla (QR-koodi tai käsin syötetty osoite). Sovellus **ei ota yhteyttä kehittäjän palvelimiin.** Yhteydet paikallisverkon ulkopuolelle ovat kaksi:

1. **BoardGameGeek (valinnainen):** kun käyttäjä hakee peliä, hakuteksti (esim. pelin nimi) ja BGG:n pelitunniste lähetetään BoardGameGeekin rajapintaan (`boardgamegeek.com`). Kun käyttäjä tuo kokoelmansa, sille annettu BGG-käyttäjätunnus lähetetään samoin. Yhteys tehdään vain käyttäjän napautuksesta; sovellus ei lähetä pelaajien nimiä, pelitietoja eikä salasanaa (salasanaa ei kysytä lainkaan). BoardGameGeek näkee tavalliseen tapaan laitteen IP-osoitteen, ja sen käsittelyyn sovelletaan [BoardGameGeekin tietosuojakäytäntöä](https://boardgamegeek.com/privacy).
2. **Päivitystarkistus:** kun käyttäjä napauttaa versionumeroa aloitusnäytöllä, sovellus kysyy Google Play -palveluilta (Play Core -kirjasto), onko uusi versio saatavilla. Kysely tehdään vain käyttäjän pyynnöstä, sovellus ei lähetä siinä pelaajien tietoja, ja sen käsittelyyn sovelletaan Googlen tietosuojakäytäntöä.

Huomaa: paikallisverkon yhteyttä ei ole salattu. Liittymiskoodi estää ulkopuolisten liittymisen peliin, mutta samassa verkossa oleva voi periaatteessa nähdä liikenteen. Käytä sovellusta omassa tai luotetussa verkossa (esim. kotona tai oman puhelimen hotspotissa), älä julkisessa Wi-Fissä.

## Käyttöoikeudet

| Oikeus | Käyttötarkoitus |
|---|---|
| Internet ja verkon tila | yhteys paikallisverkossa isännän ja vieraiden välillä; Wi-Fin tunnistus; valinnainen BoardGameGeek-haku ja päivitystarkistus |
| Ilmoitukset | ilmoitus, kun peli on käynnissä taustalla (esim. vieraan vuoro) |
| Etualapalvelu ja herätyslukko | yhteys pysyy auki, kun näyttö sammuu |
| Värinä | vuoro- ja hoputusvärinä vieraan puhelimessa |

Sovellus **ei pyydä kameran, sijainnin, yhteystietojen, mikrofonin eikä tallennustilan käyttöoikeutta.**

## Kolmannen osapuolen osat

- **QR-koodin skannaus:** liittymisessä käytetään Google Play -palveluiden koodiskanneria (Google ML Kit). Skannaus tapahtuu Googlen osassa; sovellus saa vain luetun koodin eikä kuvaa. Googlen oma käsittely noudattaa [Googlen tietosuojakäytäntöä](https://policies.google.com/privacy).
- **Päivitystarkistus:** Google Play -palvelut (Play Core) kertovat, onko sovellukseen saatavilla päivitystä. Tarkistus tehdään vain käyttäjän napautuksesta. Googlen käsittely noudattaa [Googlen tietosuojakäytäntöä](https://policies.google.com/privacy).
- **BoardGameGeek:** pelitietojen haku (pelaajasuositus, peliaika, vaikeus) ja valinnainen kokoelman tuonti BoardGameGeekin XML API 2 -rajapinnasta. Tiedot ovat BoardGameGeekin, ja sovellus näyttää niiden lähteen. Haku ja tuonti ovat käytössä vain, kun sovellus on rakennettu BGG:n sovellustunnisteella.
- **Puhesynteesi:** sovellus lukee vuorot ja hoputukset ääneen laitteeseen asennetulla puhesynteesimoottorilla (usein Google). Teksti (esim. pelaajan nimi) annetaan laitteen puhemoottorille, jonka käsittelyyn vaikuttaa kyseisen moottorin oma käytäntö. Sovellus ei lähetä tekstiä itse mihinkään.

## Tietojen säilytys ja poistaminen

Kehittäjä ei säilytä tietoja. Käyttäjä voi poistaa laitteella olevat tiedot **tyhjentämällä sovelluksen tiedot** (Android: Asetukset → Sovellukset → Kenen vuoro? → Tallennustila → Tyhjennä tiedot) tai **poistamalla sovelluksen**. Tuodun BGG-kokoelman voi poistaa sovelluksen kokoelmanäkymän "Poista kokoelma" -valinnalla. Isäntä voi lisäksi aloittaa uuden peli-illan, jolloin edellisen tallennettu tila korvautuu. Pelihistoria poistuu tyhjentämällä sovelluksen tiedot tai poistamalla sovelluksen.

## Lapset

Sovellus ei ole suunnattu erityisesti alle 13-vuotiaille eikä se kerää tietoja lapsilta tai kenellekään muulle kehittäjän käyttöön.

## Oikeutesi

Koska kehittäjä ei käsittele tai säilytä henkilötietojasi, kehittäjän ei ole mahdollista tunnistaa, hakea tai poistaa niitä. Voit hallita kaikkia tietojasi suoraan laitteellasi kuten yllä on kuvattu. Sinulla on lisäksi oikeus tehdä valitus tietosuojavaltuutetulle (Suomessa: [tietosuoja.fi](https://tietosuoja.fi)).

## Muutokset

Jos sovelluksen tietojenkäsittely muuttuu, tämä seloste päivitetään ja päivityspäivä muutetaan. Merkittävistä muutoksista kerrotaan sovelluksen päivityksen yhteydessä.

## Yhteystiedot

Kysymykset tästä selosteesta: **easytrail.dev@gmail.com**

Mide's Touch

---

<a id="english"></a>

# English – Privacy Policy

This privacy policy applies to the Android app **Kenen vuoro?** ("Whose turn?", package `fi.midestouch.kenenvuoro`), published by **Mide's Touch** (the "developer").

## In short

- The app **does not collect, store or send personal data to the developer or to any server.**
- There are no user accounts, ads, analytics or crash reporting.
- Game-night data stays on the players' phones and travels only within the same local network (Wi-Fi or a phone hotspot).
- Only if you use the optional BoardGameGeek search or collection import, the game name you search for or your BGG username is sent to BoardGameGeek (see below). Player names are not sent.

## What data the app handles

The app is a turn tracker for board game nights. It handles data that users enter themselves or that arises during play:

- player names and optional spoken forms of names (e.g. the host's, players' and guests' names)
- player colour, seat at the table and game settings
- the name of the game being played (optional) and information fetched from BoardGameGeek about the chosen game (player count, play time, complexity)
- game history: the name, player count, duration and rounds of finished games (no player names)
- if you import a BGG collection: your BGG username and the list of games you own
- data created during play: turn durations, turn counts, nudges and total game time
- a join code, the host's network address and a random identifier generated on the device, used so a guest can rejoin the same game

The developer never receives this data.

## Where the data is stored

- **The host's phone** stores the state of the current game night and the host's name in the app's private storage so the game can resume if the app is closed. It also remembers the names of previous players and the colour each last used (up to 60 people) so names can be suggested while typing and the colour can be a default. This memory stays on the device. The host's phone also stores the game history and the imported BGG collection (username and game list) on the device.
- **A guest's phone** stores its own name, the host's address, the join code and the device identifier so it can rejoin.
- This data is **excluded** from Android cloud backup and device-to-device transfer.
- During a game night, the game state (names, colours, times, etc.) is sent from the host's phone to the guests' phones that have joined, so everyone sees the same table.

## Network connection

The app uses the internet permission primarily so that phones can connect to each other on the **local network**. The connection is made directly between the host's and the guest's phone using the join code (a QR code or a manually entered address). The app **does not contact the developer's servers.** There are two kinds of connection outside the local network:

1. **BoardGameGeek (optional):** when the user searches for a game, the search text (for example a game name) and BGG's game identifier are sent to BoardGameGeek's API (`boardgamegeek.com`). When the user imports their collection, the BGG username entered is sent likewise. A connection is made only when the user taps; the app sends no player names, game data or password (no password is asked for at all). BoardGameGeek sees the device's IP address as any web service does, and [BoardGameGeek's privacy policy](https://boardgamegeek.com/privacy) governs its handling.
2. **Update check:** when the user taps the version number on the start screen, the app asks Google Play services (the Play Core library) whether a new version is available. The check is made only on the user's request, the app sends no player data in it, and Google's privacy policy applies to its handling.

Please note: the local network connection is not encrypted. The join code prevents outsiders from joining a game, but someone on the same network could in principle observe the traffic. Use the app on your own or a trusted network (for example at home or on your own phone's hotspot), not on public Wi-Fi.

## Permissions

| Permission | Purpose |
|---|---|
| Internet and network state | connection on the local network between host and guests; Wi-Fi detection; optional BoardGameGeek lookup and the update check |
| Notifications | a notification while a game is running in the background (e.g. a guest's turn) |
| Foreground service and wake lock | keep the connection alive when the screen turns off |
| Vibration | turn and nudge vibration on a guest's phone |

The app **does not request access to the camera, location, contacts, microphone or storage.**

## Third-party components

- **QR code scanning:** joining uses the Google Play services code scanner (Google ML Kit). Scanning is done by Google's component; the app receives only the decoded code, not an image. Google's own processing is governed by [Google's Privacy Policy](https://policies.google.com/privacy).
- **Update check:** Google Play services (Play Core) report whether an update is available. The check is made only when the user taps. Google's handling is governed by [Google's Privacy Policy](https://policies.google.com/privacy).
- **BoardGameGeek:** game information lookup (player recommendation, play time, complexity) and optional collection import from BoardGameGeek's XML API 2. The data belongs to BoardGameGeek and the app credits it as the source. Search and import are available only when the app has been built with BGG's application credentials.
- **Text-to-speech:** the app reads turns and nudges aloud using the text-to-speech engine installed on the device (often Google's). The text (for example a player's name) is given to the device's speech engine, whose own policy governs its processing. The app does not send the text anywhere itself.

## Retention and deletion

The developer retains no data. You can remove the data on your device by **clearing the app's data** (Android: Settings → Apps → Kenen vuoro? → Storage → Clear data) or by **uninstalling the app**. An imported BGG collection can be removed with "Poista kokoelma" (Remove collection) in the collection view. The host can also start a new game night, which replaces the previously saved state. Game history is removed by clearing the app's data or uninstalling.

## Children

The app is not specifically directed at children under 13 and does not collect data from children or from anyone for the developer's use.

## Your rights

Because the developer does not process or retain your personal data, the developer cannot identify, retrieve or delete it. You can manage all your data directly on your device as described above. You also have the right to lodge a complaint with a data protection authority (in Finland: [tietosuoja.fi](https://tietosuoja.fi)).

## Changes

If the app's data handling changes, this policy will be updated and the date changed. Significant changes will be mentioned with an app update.

## Contact

Questions about this policy: **easytrail.dev@gmail.com**

Mide's Touch
