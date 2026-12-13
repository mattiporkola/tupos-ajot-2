# Tupos Ajot 2

Selaimessa toimiva 3D-ajopeli Tupoksen (Liminka) oikeilla kaduilla. Tämä on uusi, erillinen versio
alkuperäisestä [Tupos Ajot](https://github.com/mattiporkola/tupos-ajot) -pelistä.

**Pelaa:** https://mattiporkola.github.io/tupos-ajot-2/

Peli on yksi `index.html`-tiedosto. Vain three.js-kirjasto ladataan CDN:stä, joten ensimmäinen
käynnistys vaatii nettiyhteyden. Toimii tietokoneella ja puhelimessa (kosketusohjaimet).

## Uutta versiossa 2

1. **Vuorokaudenaika ja sää**: aamu, päivä, ilta tai yö sekä selkeä, sade, sumu tai talvi.
   - Yöllä taivas on tumma ja tähtikirkas. Ajoneuvoilla on ajovalot, ja teiden varsilla palavat katuvalot
     (lähimmät valaisimet valaisevat oikeasti).
   - Sateella näkyy vesisade ja märät, tummat tiet, ja pito heikkenee.
   - Sumussa näkyvyys on vain noin sata metriä.
   - Talvella maa, katot ja kuuset ovat lumessa, lunta sataa ja keli on liukas: sivuttaispito on heikompi
     ja jarrutusmatka pitempi. Pääteiden pinta on aurattu harmaaksi, mutta tonttikadut ovat lumisia.
2. **Oikea maasto**: maanpinnan korkeudet tulevat Copernicus DEM GLO-30 -korkeusmallista. Ajoneuvot, tiet,
   talot, puut ja kyltit seuraavat maanpintaa, ja ylä- ja alamäet vaikuttavat vauhtiin hieman.
3. **Liikenne**: autot ajavat tieverkolla, pyöräilijät pyöräteillä ja jalankulkijat kävelyteillä. Törmäys
   pysäyttää ja maksaa pisteitä. Nopeusrajoitusmerkit tulevat OpenStreetMapista (oletuksena 40 km/h
   asuinkaduilla ja 30 km/h koulun lähellä, jossa on myös lapsia-varoitusmerkki). Ruudulla näkyy voimassa
   oleva rajoitus. Ylinopeudesta tulee varoitus ja pieni pistemenetys.
4. **Tutut paikat**: Sale Tupos, Tupoksen koulu, lähikirjasto, neuvola, hammashoitola, päiväkodit ja
   palvelutalot erottuvat omilla väreillään, ja niillä on nimikyltit. Koti osoitteessa Juhannussauna 12 on
   merkitty Koti-kyltillä.
5. **Nosturin käyttö (Liebherr LTM 1060-3.1)**: pysähdy ja paina **T**, niin tukijalat laskeutuvat.
   Ohjaimet kuin Liebherrin joystickeissä: **vasen ohjain = WASD** (A/D kääntö vasemmalle/oikealle, W teleskooppi
   ulos, S sisään) ja **oikea ohjain = nuolet** kuten oikeassa koneessa (oletus: ↑ vinssi ylös eli nosto, ↓ vinssi
   alas eli lasku, ← puomi ylös, → puomi alas). Valikon kohdasta **Oikean ohjaimen asettelu** voi valita vaihtoehdon
   (↑ puomi alas, ↓ puomi ylös, ← vinssi ylös, → vinssi alas). Uusi oletus otetaan kerran käyttöön kaikille, myös
   niille, jotka olivat aiemmin valinneet jonkin asettelun.
   Liike kiihtyy ja hidastuu pehmeästi. **G** kiinnitys tai irrotus. Vanhat näppäimet Q/E, R/F, Z/X ja V/B toimivat yhä.
   Kosketusnäytöllä nosturia ohjataan kahdella virtuaalisella ohjaimella (analoginen veto).
   LICCON-tyylinen näyttö kertoo säteen, puomin pituuden ja kulman, kuorman, sallitun kuorman ja
   käyttöasteen. Ohjaamokamera näyttää nosturin hytistä. Katso myös kohta 9 (nosturikeikat ja fysiikka).
6. **Uudet ajoneuvot**:
   - **Traktori ja peräkärry**: kärry kääntyy nivelestä. Erikoiskykynä on tasauspyörästön lukko.
   - **Lumiaura-auto**: talvella laskettu aura jättää tielle puhtaan ja pitävän uran, josta saa pisteitä.
   - **Potkukelkka**: paras lumella. Erikoiskykynä ovat vauhtipotkut.
7. **Omat valinnat**: ajoneuvon väri, vanteiden väri ja ääni (esim. Anglian urheilupakoputki tai mopon
   viritysosat). Valinnat tallentuvat selaimeen.

8. **🍕 Pizzalähetti** (uusi pelitapa): kartta ulottuu nyt Limingan keskustaan asti, ja Tupoksentie,
   Raahentie (vt 8) ja keskustan kadut ovat ajettavissa. Pelaaja aloittaa Limingan Pizza & Kebabin edestä
   (nimikyltti, mainospylväs ja punainen noutoympyrä).
   - Pysähdy noutoympyrään, niin saat 1–3 tilausta oikeisiin Tupoksen osoitteisiin. Tilaukset voi toimittaa
     missä järjestyksessä tahansa: **N** tai 🍕-nappi vaihtaa kohdetta, ja nuoli ja majakka näyttävät valitun kohteen.
   - Jokaisella pizzalla on lämpömittari, joka laskee ajan kuluessa. Talvella ja sateella lämpö laskee
     nopeammin. Kolarit, äkkijarrutukset ja maastoajo heikentävät pizzan laatua.
   - Juomaraha ja pisteet riippuvat toimitusajasta, lämmöstä ja laadusta. Kun kaikki tilaukset on viety,
     palaa pizzeriaan hakemaan seuraavat. Aikarajat tiukkenevat joka kierroksella.
   - Peli päättyy, jos pizza jäähtyy kylmäksi tai epäonnistumisia (myöhästymiset ja pilalle menneet pizzat)
     kertyy kolme.
   - Mopo on oletusajoneuvo, ja sen takatelineessä on pizzalaatikko. Anglian katolla on PIZZA-kyltti.
     Myös muilla ajoneuvoilla voi ajaa.
   - Minikartan mittakaavaa vaihdetaan **M**-näppäimellä tai Kartta-napista (lähikartta, Tupos tai koko kartta).
     Pizzalähetissä minikartalla näkyy myös reitti kohteeseen.

9. **Nosturikeikat** (pelitapa Nosturikeikka, vain LTM): keikat vaihtuvat satunnaisesti, ja jokaisella on oma
   työmaa, kuormat, nostovälineet ja mitalirajat.
   - **Kontti 5 t**: kontti merkitylle paikalle satunnaisen kadun varrella.
   - **Autokatos, Juhannussauna 12** (koti): valmis katto (2,5 t, 8 × 6 m) nostetaan perustukselta sivuun
     keltaiseen ruutuun. Sitten kolme kirvesmiestä rakentaa rungon (pilarit, palkit ja vinotuet ilmestyvät
     vähitellen, noin 45 s, **H** tai ⏩ nopeuttaa ×6). Lopuksi katto nostetaan rungon päälle merkittyyn
     kohtaan ja asentoon. Kuormaa käännetään **K/L**-näppäimillä, ja lähellä oikeaa kohtaa katto ohjautuu paikalleen.
   - **Hakesiilo, Tupoksen koulu**: 9 m korkea, 4 t siilo nostetaan koulun lämpökeskuksen perustukselle.
     Korkea kuorma heiluu enemmän (pidempi heiluri, vähemmän vaimennusta, tuuli).
   - **Koulun laajennus, Tupoksen koulu**: kuorma-auton lavalta puretaan viisi ontelolaattaa (1,0–1,3 t,
     1,2 × 8 m) perustukselle vierekkäisiin merkittyihin paikkoihin (0/5). Laatta napsahtaa paikalleen, kun
     se on lähellä ja oikeassa asennossa. Lopuksi kuorma-auto lähtee.
   - **⏭ Keikalle (J)**: ajon voi ohittaa. J tai ⏭ Keikalle -painike siirtää nosturin suoraan työmaan
     pystytyspaikalle oikeaan suuntaan pysähdyksiin, tukijalat ylhäällä (lasket ne itse T:llä). Muu liikenne siirtyy
     pois paikalta. Keikan aika alkaa saapumisesta, ja tavoiteaika sisältää vain työmaaosuuden, joten siirrosta
     ei tule rangaistusta. Siirto ei onnistu, jos kuorma on koukussa tai tukijalat ovat alhaalla. Valmiin keikan
     jälkeen nosta tukijalat (T) ja paina J, niin pääset suoraan seuraavalle keikalle.
   - **📞 En lähde tälle keikalle (O tai Backspace)**: ajojärjestelijälle voi soittaa ja kieltäytyä keikasta. Ajojärjestelijä
     antaa keikan toiselle ja antaa heti seuraavan, eri tyyppisen keikan. Kieltäytymisestä ei menetä pisteitä. Kuorman pitää
     olla irti koukusta. Jos tukijalat ovat alhaalla, nosturi palautetaan ajoasentoon ja työmaa (kuormat, kuorma-auto,
     kirvesmiehet ja merkinnät) poistetaan. Uudelle keikalle pääsee suoraan J:llä (⏭ Keikalle).
   - **Törmäykset**: koukku, köysi ja kuorma osuvat vain oikeisiin kappaleisiin (maa, perustukset, autokatoksen laatta ja
     runko, kuorma-auton lava ja muut kuormat). Nimikyltit, tekstit, merkinnät ja majakat eivät ole esteitä, ja työmaan
     kyltit himmenevät, kun koukku tulee lähelle. Kohdistusapu vetää kuorman paikalleen vain loppulaskussa, kun
     kääntö, puomi ja teleskooppi ovat paikallaan. Se ei tartu kuormaan, kun sitä siirretään työmaan yli.
   - **Puomin taipuma**: puomi taipuu kuormamomentin ja teleskoopin pituuden mukaan, joten todellinen säde
     kasvaa noin 1–3 % ja käyttöaste nousee kuorman irrotessa maasta. LICCON näyttää nimellisen ja todellisen
     säteen sekä taipuman.
   - **Ylikuorma**: varoitus 90 %:ssa (keltainen) ja 100 %:ssa (punainen, merkkiääni). Momentinrajoitin ei
     pysäytä nostoa. Jos käyttöaste ylittää 100 %, nosturi kaatuu kuorman puolelle (pölyä, tärinää ja ääntä),
     ruudulle tulee "Nosturi kaatui!" ja peli alkaa alusta: pisteet ja keikat nollataan.
   - Kuorma ja koukkupää heiluvat köyden varassa (heilurimalli). Kääntö ja puomin liike saavat kuorman heilumaan.
10. **Muu liikenne** voidaan valita valikosta: päällä (normaali), päällä (vähän) tai pois. Kun liikenne on pois,
   autoja, pyöräilijöitä ja jalankulkijoita ei ole, mutta nopeusrajoitukset ja merkit näkyvät. Valinta tallentuu
   selaimeen ja koskee kaikkia pelitapoja.

Grafiikan voi valita valikosta: **kevyt** puhelimille tai **normaali**.

## Ohjaus

- Nuolet tai WASD: ajo
- Välilyönti: jarru
- Shift: ajoneuvon erikoiskyky
- C: kameran vaihto (takaa, kaukaa, ohjaamo, ylhäältä)
- M: minikartan mittakaava
- N: Pizzalähetissä seuraava kohde
- + ja −: zoomaus
- Nosturi: T tukijalat, WASD vasen ohjain, nuolet oikea ohjain, G, K/L (kuorman kääntö) ja H (rakennuksen nopeutus), katso yllä
- J tai ⏭ Keikalle: nosturi suoraan nosturikeikan työmaalle
- O tai Backspace (📞-painike): kieltäydy nosturikeikasta, ajojärjestelijä antaa toisen keikan

Puhelimessa käytetään ruudun painikkeita. Nosturitilassa näkyy kaksi virtuaalista ohjainta ja painikepaneeli.

## Tietolähteet ja lisenssit

- **Kartta-aineisto** (tiet, rakennukset, vesistöt, paikat ja nopeusrajoitukset):
  © OpenStreetMapin tekijät, [ODbL 1.0](https://opendatacommons.org/licenses/odbl/), haettu Overpass API:lla.
- **Korkeusmalli**: Copernicus DEM GLO-30. © DLR e.V. 2010–2014 ja © Airbus Defence and Space GmbH
  2014–2018, toimitettu COPERNICUS-ohjelman puitteissa Euroopan unionin ja ESA:n toimesta. Pintamallista on
  erotettu maanpinta suodattamalla. Korkeuksia on korostettu 1,8-kertaisiksi, koska Tupos on hyvin tasaista.
  Malli kattaa noin ±1,6 km keskipisteestä. Sen ulkopuolella, esimerkiksi Limingan keskustan suunnalla,
  maasto tasoittuu vähitellen reunan keskikorkeuteen.
- **Limingan Pizza & Kebab** ei löytynyt OpenStreetMapista (Nominatim- ja Overpass-haku 13.12.2026). Pelissä
  pizzeria on sijoitettu oletuksena Limingan keskustaan Kauppakadun ja Meijerintien kulmaan (OSM-rakennus 934650534).
  Sijainti on pelin oletus eikä välttämättä vastaa liikkeen todellista paikkaa.
- **3D-kirjasto**: [three.js](https://threejs.org/) (MIT-lisenssi).
- Tupoksen koulun lämpökeskukseksi on oletettu koulun lähin pieni piharakennus (40–250 m²). Tieto on pelin
  oletus, ei OpenStreetMapista.
- Ajoneuvomallit on tehty koodissa itse. Nosturin kuormitustaulukko on yksinkertaistettu pelimalli, ei
  valmistajan virallinen taulukko.
