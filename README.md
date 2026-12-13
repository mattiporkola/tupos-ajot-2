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
   Ohjaimet: **Q/E** kääntö, **R/F** puomi, **Z/X** teleskooppi, **V/B** koukku ja **G** kiinnitys tai irrotus.
   LICCON-tyylinen näyttö kertoo säteen, puomin pituuden ja kulman, kuorman, sallitun kuorman ja
   käyttöasteen. Uudessa pelitavassa **Nosturikeikka** ajetaan työmaalle ja nostetaan 5 tonnin kontti
   merkitylle paikalle. Ylikuorma (yli 100 %) keskeyttää noston. Ohjaamokamera näyttää nosturin hytistä.
6. **Uudet ajoneuvot**:
   - **Traktori ja peräkärry**: kärry kääntyy nivelestä. Erikoiskykynä on tasauspyörästön lukko.
   - **Lumiaura-auto**: talvella laskettu aura jättää tielle puhtaan ja pitävän uran, josta saa pisteitä.
   - **Potkukelkka**: paras lumella. Erikoiskykynä ovat vauhtipotkut.
7. **Omat valinnat**: ajoneuvon väri, vanteiden väri ja ääni (esim. Anglian urheilupakoputki tai mopon
   viritysosat). Valinnat tallentuvat selaimeen.

Grafiikan voi valita valikosta: **kevyt** puhelimille tai **normaali**.

## Ohjaus

- Nuolet tai WASD: ajo
- Välilyönti: jarru
- Shift: ajoneuvon erikoiskyky
- C: kameran vaihto (takaa, kaukaa, ohjaamo, ylhäältä)
- + ja −: zoomaus
- Nosturi: T, Q/E, R/F, Z/X, V/B ja G (katso yllä)

Puhelimessa käytetään ruudun painikkeita. Nosturitilassa näkyy oma painikepaneeli.

## Tietolähteet ja lisenssit

- **Kartta-aineisto** (tiet, rakennukset, vesistöt, paikat ja nopeusrajoitukset):
  © OpenStreetMapin tekijät, [ODbL 1.0](https://opendatacommons.org/licenses/odbl/), haettu Overpass API:lla.
- **Korkeusmalli**: Copernicus DEM GLO-30. © DLR e.V. 2010–2014 ja © Airbus Defence and Space GmbH
  2014–2018, toimitettu COPERNICUS-ohjelman puitteissa Euroopan unionin ja ESA:n toimesta. Pintamallista on
  erotettu maanpinta suodattamalla. Korkeuksia on korostettu 1,8-kertaisiksi, koska Tupos on hyvin tasaista.
  Malli kattaa noin ±1,6 km keskipisteestä, ja sen ulkopuolella käytetään reunan korkeuksia.
- **3D-kirjasto**: [three.js](https://threejs.org/) (MIT-lisenssi).
- Ajoneuvomallit on tehty koodissa itse. Nosturin kuormitustaulukko on yksinkertaistettu pelimalli, ei
  valmistajan virallinen taulukko.
