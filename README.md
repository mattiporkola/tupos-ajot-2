# Tupos tutuksi vol 2

Selaimessa toimiva 3D-ajopeli Tupoksen (Liminka) oikeilla kaduilla. Tämä on uusi, erillinen versio
alkuperäisestä [Tupos Ajot](https://github.com/mattiporkola/tupos-ajot) -pelistä.

**Pelaa:** https://mattiporkola.github.io/tupos-ajot-2/

Peli on yksi `index.html`-tiedosto. Vain three.js-kirjasto ladataan CDN:stä, joten ensimmäinen
käynnistys vaatii nettiyhteyden. Toimii tietokoneella ja puhelimessa (kosketusohjaimet).

## Tutuksi-tehtävät ja äänet (26.12.2026)

- **Tutuksi: rastiajo** (valikko → pelitapa): peli antaa Tupoksen oikean paikan nimen ja vihjeen (millainen paikka
  se on), aja perille. 5 rastia kierroksessa, aika ja mitali (kulta/hopea/pronssi), +100 jos löydät ilman nuolta.
  Vihjeet tulevat vähitellen (15 s: katu + suunta ja etäisyys, 35 s: nuoli) tai heti 💡-painikkeesta / N-näppäimellä.
  Vaikeus *Tavallinen* tai *Helppo* (nuoli näkyy heti).
- **Tutuksi: tietovisa**: aja vapaasti; kun ohitat tutun paikan, peli pysähtyy ja kysyy 2–4 vaihtoehdolla
  (mikä paikka tämä on / millainen paikka / millä kadulla ajat). Vastaus napauttamalla tai näppäimillä 1–4.
- Kohteet ovat vain pelin omia OpenStreetMap-nimikohteita (leikkipuistot, koulu, päiväkodit, kirjasto, Sale,
  koirapuistot, uimapaikka, laavu ...). Epävarmat (social_facility) on jätetty pois; paikkoja ei ole keksitty.
- Tulokset tallentuvat laitteelle (localStorage `tuposTutuksi`) ja näkyvät valikossa.
- **Äänet** syntetisoidaan Web Audiolla (ei äänitiedostoja): moottori, jonka kierrokset seuraavat nopeutta
  vaihteineen, vilkku (kääntyessä hitaasti, näkyy myös ruudulla), jarrutus/rengasvinkuna, törmäys, nosturin
  hydrauliikka ja tukijalat sekä kevyt ympäristö (tuuli, sade, linnut). Äänet alkavat ensimmäisestä
  kosketuksesta. Voimakkuus, mykistys ja ympäristöäänet valikossa; ruudun 🔊-painike vaihtaa 100 % → 60 % →
  30 % → mykistetty. Asetus muistetaan.
- Koodi: `src/72-tutuksi.js`, `src/73-aanet.js`. Testi: `node build.mjs --debug && node test/tutuksi.test.mjs`
  (lisäksi `--gfx` ajaa myös gfxtestin). Suorituskykyvertailu vanhaan: `node build.mjs && node test/perf_vertailu.mjs 3 --visa`
  (oikea GPU, CPU hidastettu 4x, laatu Matala, siemennetty Math.random, vanha = `_backup_src_2612/index.html`).
- Suorituskyky 27.12.2026 (Intel UHD, 1280x720, CPU 4x, 3+3 ajoa): paikallaan vanha 31,6 / uusi 31,5 FPS (−0,2 %),
  ajossa vanha 32,7 / uusi 33,1 FPS (+1,3 %), piirtokutsut 279 → 277. Peli ei raskaantunut.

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
   palvelutalot erottuvat omilla väreillään, ja niillä on nimikyltit.
5. **Nosturin käyttö (Liebherr LTM 1060-3.1)**: pysähdy ja paina **T**, niin tukijalat laskeutuvat.
   Ohjaimet kuin Liebherrin joystickeissä: **vasen ohjain = WASD** (A/D kääntö vasemmalle/oikealle, W teleskooppi
   ulos, S sisään) ja **oikea ohjain = nuolet** kuten oikeassa koneessa (vinssi eteen/taakse: ↓ (taakse) vinssi ylös eli nosto,
   ↑ (eteen) vinssi alas eli lasku; puomi sivuille: ← puomi ylös, → puomi alas).
   Liike kiihtyy ja hidastuu pehmeästi. **G** kiinnitys tai irrotus. Vanhat näppäimet Q/E, R/F, Z/X ja V/B toimivat yhä.
   Kosketusnäytöllä nosturia ohjataan kahdella virtuaalisella ohjaimella (analoginen veto).
   LICCON-tyylinen näyttö kertoo säteen, puomin pituuden ja kulman, kuorman, sallitun kuorman ja
   käyttöasteen. Nostotyön ajan LICCON-näyttö on minikartan paikalla oikeassa yläkulmassa ja minikartta
   on piilossa; kun tuet nostetaan ylös, minikartta palaa. Ohjaamokamera näyttää nosturin hytistä. Katso myös kohta 9 (nosturikeikat ja fysiikka).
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
   - **Autokatos, Juhannussauna 12**: valmis katto (2,5 t, 8 × 6 m) nostetaan perustukselta sivuun
     keltaiseen ruutuun. Sitten kolme kirvesmiestä rakentaa rungon (pilarit, palkit ja vinotuet ilmestyvät
     vähitellen, noin 45 s, **H** tai ⏩ nopeuttaa ×6). Lopuksi katto nostetaan rungon päälle merkittyyn
     kohtaan ja asentoon. Kuormaa käännetään **K/L**-näppäimillä, ja lähellä oikeaa kohtaa katto ohjautuu paikalleen.
   - **Hakesiilo, Tupoksen koulu**: 9 m korkea, 4 t siilo nostetaan koulun lämpökeskuksen perustukselle.
     Korkea kuorma heiluu enemmän (pidempi heiluri, vähemmän vaimennusta, tuuli).
   - **Koulun laajennus, Tupoksen koulu**: kuorma-auton lavalta puretaan viisi ontelolaattaa (1,0–1,3 t,
     1,2 × 8 m) perustukselle vierekkäisiin merkittyihin paikkoihin (0/5). Laatta napsahtaa paikalleen, kun
     se on lähellä ja oikeassa asennossa. Lopuksi kuorma-auto lähtee.
   - **Kattoristikot**: satunnaisen kadun varrelle rakennetaan uuden omakotitalon runko (seinät ilman kattoa, 10 × 8 m).
     Kuorma-autossa on kuusi kevyttä kattoristikkoa (0,25 t, 9 m leveä, 2 m korkea). Ristikot nostetaan seinien päälle
     merkittyihin kohtiin 1,2 m välein ja oikeaan suuntaan (**K/L**, tuuli kääntää pitkää kuormaa hieman). Kirvesmies
     kiinnittää jokaisen ristikon (noin 7 s, **H** nopeuttaa) ennen kuin seuraavan voi nostaa (0/6).
   - **Kiuas ja palju (sokkonosto)**: omakotitalon taakse sisäpihalle nostetaan kiuas (0,15 t) ja palju (0,35 t).
     Nosturi seisoo talon edessä tiellä, eikä kuljettaja näe laskupaikkaa suoraan. Merkinantajan ohjeet ovat tällä
     keikalla pakolliset ja näkyvät isolla (N ei piilota niitä). Kuorma pitää nostaa katon yli.
   - **Rekan pelastus ojasta**: 9 t kuorma-auto on kyljellään ojassa tien vieressä. Koukku kiinnitetään yläreunaan, ja
     rekka kääntyy kaatumisreunansa ympäri sitä mukaa kuin koukku nousee (kallistus riippuu koukun korkeudesta
     kiinnityspisteen yläpuolella; puomin kärki pitää viedä kääntöreunan päälle). Tasapainokohdan jälkeen rekka kaatuu
     pyörilleen. Sitten se nostetaan tielle merkittyyn ruutuun. Kääntövaiheessa nosturi kantaa noin puolet painosta,
     ja koko 9 t nosto vaatii lyhyen säteen. Ylikuorma ja kaatuminen toimivat normaalisti.
   - **Joulukuusi, Sale Tupos**: 12 m kuusi (0,6 t, verkotettu) makaa kuorma-auton lavalla. Kiinnitys on latvassa,
     joten kuusi nousee pystyyn tyven ympäri, kun koukku nousee. Pystyssä oleva kuusi lasketaan jalustaan; silloin
     verkko avautuu ja valot syttyvät.
   - **Merkinantaja (radiomies)**: jokaisella nosturikeikalla laskupaikan lähellä seisoo huomioliivinen merkinantaja,
     joka näyttää käsimerkkejä (ylös, alas, stop, kääntö, lähemmäs ja kauemmas, odota) ja antaa radio-ohjeita ruudun
     alareunan laatikossa: esim. "Kääntöä vasemmalle… hitaasti", "Vinssiä alas 2 metriä", "Teleskooppia sisään",
     "Kuorma heiluu – odota", "Stop – hyvä!". Ohjeet lasketaan kuorman ja kohteen erosta, ja teksti vaihtuu
     korkeintaan kerran sekunnissa. Jos kuorma osuu rakennukseen, tulee heti "STOP STOP STOP". Keikan lopussa saa
     pienen bonuksen: +40, jos törmäyksiä ei ollut, ja +30, jos kuorma heilui vähän. **N** näyttää tai piilottaa
     ohjeet (oletuksena ne näkyvät).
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
     pysäytä nostoa. Yli 100 % on ylikuormaa (punainen hälytys). Jos käyttöaste ylittää 115 %, nosturi kaatuu kuorman puolelle (pölyä, tärinää ja ääntä),
     ruudulle tulee "Nosturi kaatui!" ja peli alkaa alusta: pisteet ja keikat nollataan.
   - Kuorma ja koukkupää heiluvat köyden varassa (heilurimalli). Kääntö ja puomin liike saavat kuorman heilumaan.
10. **Muu liikenne** voidaan valita valikosta: päällä (normaali), päällä (vähän) tai pois. Kun liikenne on pois,
   autoja, pyöräilijöitä ja jalankulkijoita ei ole, mutta nopeusrajoitukset ja merkit näkyvät. Valinta tallentuu
   selaimeen ja koskee kaikkia pelitapoja.

Grafiikan laadun voi valita valikosta: **matala** (puhelimien oletus), **normaali** (tietokoneen oletus) tai **korkea**.

## Uutta 24.12.2026: katot ja grafiikka

- **Katot**: rakennuksilla on oikean malliset katot. Kartta-aineistossa ei ole kattotietoja, joten muoto päätellään
  rakennustyypistä, pohjan muodosta ja rakennuksen tunnisteesta (aina sama katto samalle talolle):
  omakoti-, pari- ja rivitaloilla harjakatto pohjan pitkän sivun suuntaan (kaltevuus 18–27°), osalla auma- tai
  pulpettikatto; autotalleilla ja piharakennuksilla matala harja- tai pulpettikatto; Salella, koululla, päiväkodeilla ja
  halleilla tasakatto reunapelteineen (kapeilla pitkillä julkisilla rakennuksilla loiva harjakatto). L-, T- ja U-pohjissa
  siivillä on oma harjansa, epäsäännölliset pohjat saavat tasakaton. Räystäät ylittävät seinän, päätykolmiot ovat seinän
  väriset, osalla omakotitaloista on savupiippu. Tiili- ja peltikatot (musta, harmaa, tiilenpunainen, ruskea, vihreä);
  talvella katoilla on lunta ja sateella pinta kiiltää. Törmäysmallit ovat ennallaan (pohjapiirros), ja nosturin
  kuorman pitää ylittää rakennus harjan korkeudelta. Geometria: `src/15-roofs.js`, testit `node test/roof.test.mjs`.
- **Seinät**: ikkunat, ovet (tien puolella), sokkeli ja värivaihtelu; ikkunoissa on valot illalla ja yöllä.
  Tuttujen paikkojen tunnusvärit (Sale, koulu, päiväkodit) ovat ennallaan.
- **Taivas ja valo**: liukuvärjätty taivas, aurinko tai kuu, liikkuvat pilvet; auringon suunta ja väri vaihtuvat
  vuorokaudenajan mukaan. Selkeään säähän ei ole lisätty sumua tai utua; sade, sumu ja talvi toimivat kuten ennen.
- **Pinnat**: asfaltti, sora ja nurmi proseduraalisilla tekstuureilla, keskiviiva ja reunaviivat pää- ja kokoojateillä,
  talvella lumipinta. **Kasvillisuus**: kuuset, koivut ja männyt uusilla muodoilla ja värivaihtelulla, pihoilla pensaita.
- **Laatuasetus**: *matala* = ei varjoja, pieni piirtotarkkuus, puolet puista yksinkertaisina, ei pensaita;
  *normaali* = varjot pelaajan ympärillä (2048), kaikki puut ja pensaat; *korkea* = tarkemmat ja laajemmat varjot (4096),
  40 % enemmän puita, pensaiden varjot. Katot, taivas ja pintatekstuurit kuuluvat kaikkiin tasoihin.
  Osoiteparametri `?gfx=kevyt|normaali|korkea`.
- Kaikki on proseduraalista (ei kuva- tai mallitiedostoja), ja peli on edelleen yksi `index.html`.
- Testit: `node build.mjs && node check.mjs && node --check _chk.mjs`, `node test/roof.test.mjs` (kattogeometria) ja
  selaintesti `test/gfxtest.js` (laatutasot sekä jokainen sää × vuorokaudenaika ilman konsolivirheitä): aja
  `node build.mjs --debug`, avaa `_debug.html?auto=1`, liitä tiedosto konsoliin ja aja `await GFXT.run()`.
  `_debug.html` sisältää testikoukut (`src/95-debug.js`); julkaistavassa `index.html`:ssä niitä ei ole.

## Uutta 15.12.2026 (erä 2)

- **Päävalikko**: vaihe 1 valitaan isoista korteista *Nosturi* tai *Muu ajoneuvo*. Pelitavat näytetään valinnan mukaan
  (nosturikeikka vain nostureille, pizzalähetti muille). Valinta, ajoneuvo ja pelitapa muistetaan kategorioittain.
- **LTM 1095-5.1 ”Syömähammas”**: viisiakselinen nosturi, 50 m kuusiosainen teleskooppipuomi, max 95 t, tukijalat 7,8 × 8,1 m.
  Kuormitustaulukko on LTM 1060:n pelimalli skaalattuna ×1,9 (pitkällä puomilla jyrkempi vähennys): noin 16 t / 20 m,
  9 t / 30 m ja 3,4 t / 45 m täydellä puomilla. Kaikki nosturikeikat toimivat molemmilla nostureilla.
- **Vastapainojen ballastointi** (molemmat nosturit): kun tukijalat ovat alhaalla, ylävaunu kääntyy 180° taakse,
  vastapainosylinterit laskeutuvat täkillä lepääviin painoihin, nostavat ne ylävaunun perään ja ylävaunu kääntyy takaisin.
  T uudelleen = käänteinen järjestys ennen tukijalkojen nostoa. H nopeuttaa. Ilman vastapainoja sallittu kuorma on vain 5 %.
- **Uusi keikka: Veneen vesillelasku** Tupoksen uimapaikalla. Ranta on pehmeää: ilman tukilevyjä tukijalka uppoaa ja
  nosturi kallistuu – nosta jalat (T) ja aseta tukilevyt (U, 4 × 0,3 t). Vene (3,5 t, 9 m) nostetaan trailerilta veteen
  merkittyyn kohtaan, jossa se jää kellumaan.
- **Huoltoviat** (valikossa päälle/pois, oletus päällä): kaikkipyöräohjauksen (Shift) käyttö rikkoo noin joka neljännellä
  kerralla takapyöräohjauksen hydrauliikkaletkun. Ajo pysähtyy, alle syntyy öljylammikko ja asentaja tulee pitkällä
  Sprinterillä vaihtamaan letkun, lisäämään öljyn ja levittämään imeytysainetta. Noin 40 %:ssa tapauksista tarvitaan
  maanvaihto: kaivinkone kaivaa öljyisen maan kuorma-autoon, toinen kuorma-auto tuo uutta maata ja kaivinkone levittää sen.
  Noin joka kahdeksannella keikalla ajon aikana tulee AdBlue-vika (tehonrajoitus 50 %, merkkivalo LICCONissa), jonka
  asentaja korjaa vaihtamalla ureasuuttimen. Keikan aika pysähtyy huollon ajaksi. H nopeuttaa.
- Korjaus 15.12. klo 20.10 (huoltovikojen jumitus): huoltoajoneuvot (Sprinter, kaivinkone, kuorma-autot) ajavat tieverkkoa
  vain nosturin lähelle asti ja kiertävät sitten nosturin (runko, tukijalat ja ylävaunun takaosa) omalle paikalleen – ne eivät
  enää jää ikuisesti odottamaan nosturin takana. Varmistukset: jumissa 2,5 s → uusi reitti nosturin ympäri, sen jälkeen auto
  pysäköi paikalleen; liian hidas ajo → auto siirtyy suoraan paikalleen; kävely ja koko huolto aikarajoitettu (huolto päättyy
  aina ja ajo palautuu). Debug: `TA.SV.wd` (uudelleenreititykset/siirrot), testiskripti `test/svtest.js`.
- Muutos 15.12. klo 20.30 (realismi letkurikossa): letkun vaihdon ja öljyn lisäyksen jälkeen asentaja pyytää siirtämään
  nosturin pois öljyn päältä (noin oman pituutensa: LTM 1060 ~13 m, LTM 1095 ~16 m). Maahan tulee keltainen kohderuutu ja ajo
  sallitaan max 5 km/h. Jos nosturia ei siirretä 25 s:ssa tai painetaan H, se siirtyy itse hitaasti. Ensisijaisesti eteenpäin
  tietä pitkin, sitten peruuttaen, sivulle (rapuohjaus) tai muuhun vapaaseen kohtaan – ei rakennukseen, veteen, huoltoautoon
  tai kuorman päälle. Tukijalat ulkona → asentaja pyytää nostamaan ne (T), 20 s / H jälkeen ne nousevat automaattisesti.
  Vasta sitten imeytys tai maanvaihto (kaivinkone ja kuorma-autot pysäköivät lammikon ympärille, nosturin uudesta paikasta
  sivuun). Testi: `test/svtest.js` (`SVT.runAll`), 188 ajoa ilman jumeja.
- Testitilassa (`?auto=1`) peli ei kirjoita mitään yhteiseen pistetauluun.

## Uutta 15.12.2026 (erä 3): megakeikka LR 1200 + reaktori

- Uusi nosturikeikka **reaktori** (vain LTM 1095 "Syömähammas", kierrossa harvinaisena, paino 0,3). LTM 1060:lla ajojärjestelijä kertoo, että keikka vaatii Syömähampaan, ja antaa toisen keikan.
- Paikka: Sale Tupoksen itäpiha (vapaa alue n. 76 × 41 m, ei rakennuksia 2 m:n sisällä, ei ajoteitä).
- Vaihe 1 – kokoaminen LTM 1095:llä: 10 rekkaa tulee teitä pitkin kaksi kerrallaan (telat 2 × 18 t, keskiballasti 2 × 10 t, vastapainot 7 × 10 t, puomin juuri 7 m, ristikot 3 × 12 m + 6 m + 3 m, pää 8 m, koukkupylpyrä). Nosturin paikka A (telat ja painot) ja paikka B (puomi pukeille); J siirtää nosturin paikasta toiseen, kun tuet ovat ylhäällä. Osat lukittuvat/tapittuvat merkittyihin kohtiin, merkinantaja numeroi vaiheet ("Vaihe 3/19 – seuraavaksi vasen tela") ja HUD näyttää etenemispalkin.
- Vaihe 2 – LR 1200 nostaa 60 m ristikkopuomin pystyyn (animaatio, H nopeuttaa) ja pelaaja ohjaa LR 1200:aa samoilla ohjaimilla (ei teleskooppia). LICCON: n. 81 t @ 16 m. 76 t reaktori tulee moniakselisella erikoiskuljetuksella ja lasketaan betoniperustukselle.
- Vaihe 3 – purku: LR laskee puomin, LTM 1095 lastaa osat takaisin rekkoihin (ylin vastapaino ensin), rekat lähtevät täysinä.
- Debug: `TA.reaktoriPhase(n)` (1 = alku, 2 = puomi nousee / LR-ohjaus, 3 = reaktori paikallaan → purku, 4 = purku alkaa), `TA.lr` (tila), `TA.rkAuto(k)` (siirtää k seuraavaa osaa paikalleen).
- Korjaus 15.12. klo 15.45: LR 1200 kootaan tiukassa 19 vaiheen järjestyksessä: telat (vasen, oikea) → keskiballasti 2 × 10 t → vuorotellen puomin osa ja vastapainolevy (juuri, paino 1, ristikko 12, paino 2, …, pää, paino 7) → koukkupylpyrä. Puomin juuri tapitetaan ylävaunuun ja jokainen osa lasketaan edellisen eteen. Rekat tuovat osat tarvejärjestyksessä (paino- ja puomirekka vuorotellen) ja pysäköivät kaikki A-paikoille. LTM 1095 nostaa paikalta A kaiken paitsi puomin pään ja koukkupylpyrän (paikka B). Väärää osaa ei voi kiinnittää (merkinantaja kieltää); purku tehdään tarkalleen käänteisessä järjestyksessä. HUD näyttää etenemislistan (✔ / ▶).

## Uutta 16.12.2026: tuulivoimalan asennus LR 1800:lla

- Uusi nosturikeikka **Tuulivoimala: LR 1800** (molemmilla LTM-nostureilla, kierrossa paino 0,4; testissä `?job=tuuli`). Paikka haetaan automaattisesti avoimelta pellolta tien vierestä (ei rakennuksia, ajoteitä eikä vettä n. 150 × 80 m alueella, korkeusero alle 3,5 m).
- LR 1800 -telanosturi seisoo pellolla **valmiiksi koottuna** (84 m pääpuomi + 12 m kiinteä apupuomi). Kun LTM saapuu (tai J), se pysäköidään pellon laitaan ja pelaaja siirtyy LR 1800:n ohjaamoon.
- **Tela-ajo**: T vaihtaa tela-ajon ja nostotilan. Tela-ajossa W/S ajaa eteen/taakse (n. 4 km/h), A/D kääntää telat (myös paikallaan); oikea ohjain (vinssi, puomi) toimii yhä. Telat pysähtyvät esteisiin (perustus, rekat, LTM, maassa olevat osat, rakennukset). Ensin LR 1800 ajetaan keltaiselle nostopaikalle (merkinantaja pysäyttää merkille).
- **Nostot järjestyksessä**: tornin osat 1/4–4/4 (62, 52, 44 ja 36 t, 14 m) → naselli + napa (92 t) → siivet 1/3–3/3 (14 t, 30 m). Tornin osat tulevat rekassa makuullaan ja kääntyvät pystyyn, kun ne nostetaan tarpeeksi korkealle. Naselli käännetään K/L:llä napa nosturia kohti; siipi viedään vaakasuoraan napaan, minkä jälkeen roottori kääntyy 120° seuraavalle siivelle.
- **Rekat** tuovat osat yksi kerrallaan asennusjärjestyksessä (4 tornirekkaa, nasellirekka, 3 pitkää siipirekkaa). Seuraava rekka lähtee tulemaan, kun edellinen on purettu ja lähtenyt. Rekat käyttävät samaa törmäystarkistusta kuin megakeikassa: ne eivät aja nosturin, perustuksen tai toistensa läpi vaan odottavat ("Odotan, nosturi tiellä").
- **Asentajat** (3 hahmoa) kävelevät laipan ympäri, kiipeävät tornin tikkaita sitä mukaa kuin torni kasvaa ja pulttaavat jokaisen liitoksen (tornin laipat, naselli tornin huipulla, siipien juuret) – seuraavaa nostoa ei voi aloittaa ennen kuin he ovat valmiita (H nopeuttaa ×6).
- **Kuormitus**: LICCON-kuormitustaulukko n. 126 t @ 17,5 m, 114 t @ 19,3 m, 100 t @ 22 m, 61 t @ 36 m. Pitkä puomi taipuu enemmän (säde kasvaa kuorman mukana). Naselli on noin 85 %:n nosto nostopaikalta – jos LR 1800 on väärässä paikassa, se ylikuormittuu (yli 100 %) ja kaatuu 115 %:ssa.
- Debug: `TA.tuuliPhase(n)` (1 = uusi keikka, 2 = työmaalla nostopaikalla, 3 = torni valmis, 4 = naselli paikallaan, 5 = valmis), `TA.tvAuto(k)` (k seuraavaa osaa paikalleen), `TA.tv` (tila). Automaattitesti `test/tvtest.js` (`TVT.run()`) ajaa koko keikan oikealla fysiikalla.

## Ohjaus

- Nuolet tai WASD: ajo
- Välilyönti: jarru
- Shift: ajoneuvon erikoiskyky
- C: kameran vaihto (takaa, kaukaa, ohjaamo, ylhäältä)
- M: minikartan mittakaava
- N: Pizzalähetissä seuraava kohde, nosturikeikalla merkinantajan ohjeet näkyviin tai piiloon
- + ja −: zoomaus
- Nosturi: T tukijalat, WASD vasen ohjain, nuolet oikea ohjain, G, K/L (kuorman kääntö) ja H (rakennuksen nopeutus), katso yllä
- U: tukilevyt tukijalkojen alle (venekeikka, pehmeä ranta)
- J tai ⏭ Keikalle: nosturi suoraan nosturikeikan työmaalle
- O tai Backspace (📞-painike): kieltäydy nosturikeikasta, ajojärjestelijä antaa toisen keikan
- T tuulivoimalakeikalla (LR 1800): tela-ajo / nostotila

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
