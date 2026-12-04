# GEVOL – Taival

## Kuuntelusta se alkoi

*Onko mahdollista rakentaa järjestelmä, jossa äänentoisto toteutetaan yhtä tinkimättömästi kuin studiossa, mutta jonka käyttö on silti helppoa kaikille perheenjäsenille?* Tämä kysymys sai alkunsa laitteistosta, jossa nämä kaksi asiaa olivat jo lähellä toteutua.

Keväällä 2016 sain mahdollisuuden koekuunnella kotonani viikonlopun ajan Genelec 8351A SAM -monitoriparia. Kytkettyäni kaiuttimet setuppiin ensimmäinen havaintoni oli kaiuttimien hyvin voimakas bassokorostus, jonka alle kaikki muu tuntui peittyvän. Epäilin korostuksen johtuvan takaseinän läheisyydestä sekä toisen kanavan nurkkasijainnista. Aiemmilla lattiakaiuttimilla etäisyyttä takaseinästä oli ollut helppo muuttaa kriittisempää kuuntelua varten, mutta nyt aktiivimonitorit oli sijoitettu leveän TV-tason laidoille, eikä siihen ollut enää samaa mahdollisuutta. Monitorien mukana tulivat huonekalibrointiin vaaditut tarvikkeet GLM-adapterin (Genelec Loudspeaker Manager), mittamikrofonin ja kaapelien muodossa. Kannettavalle tietokoneelle asennetun GLM-ohjelmiston avulla tein ensimmäisen huonekalibroinnin, jonka jälkeen soundimaailma muuttui vähintäänkin dramaattisesti. Kalibrointi vaimensi merkittävästi huonemoodien aiheuttamia korostumia matalilla taajuuksilla, ja tämän johdosta monitorien toisto vastasi paljon paremmin sitä, millaiseksi se oli alun perin suunniteltu. Nyt pystyin kuulemaan myös itse sen, mistä olin lukenut 8351A-monitoreja käsittelevissä arvosteluissa: hyvin tehdyt tallenteet kuulostivat entistä paremmilta ja pieniä yksityiskohtia oli vaivatonta kuulla. Tämä vahvisti myös käsitystäni siitä, mikä monitorien tehtävä ääniammattilaisten työkaluina todellisuudessa on. Positiivinen yllätys oli myös se, että tarkasta toistosta huolimatta monitoreilla pystyi kuuntelemaan ilman kuunteluväsymystä. Ostopäätös syntyikin aika nopeasti, vaikka investoinnin kokoluokka olikin jo aika merkittävä. Nämä olivat *ne* kaiuttimet.

<p align="center">
  <img src="../assets/photos/system/glm-room-calibration.jpg" width="800">
  <br/>
  <em>Esimerkki GLM-huonekorjauksesta tavallisessa olohuoneessa: Genelec 8351A -monitorin mitattu taajuusvaste (punainen), korjaussuodatin (sininen) ja korjattu vaste (vihreä).</em>
</p>

Olin tarkoituksella pyrkinyt rakentamaan kuuntelulaitteiston mahdollisimman yksinkertaiseksi. Striimerinä toimiva Bluesound Node 2 syötti monitoreille digitaalisen signaalin impedanssisovitusmuuntajan kautta, ja äänenvoimakkuutta pystyi säätämään joko Bluesoundin sovelluksesta tai suoraan Spotify Connectin kautta. Käytettävyyden näkökulmasta tilanne oli juuri sellainen, mitä laadukkaalta hifi-laitteistolta toivoinkin. Viikon sisällä tilauksesta sain oman 8351A-monitoriparin kotiini ja jatkoin tutustumista kaiuttimiin ja huonekorjauksen saloihin. Olin erittäin tyytyväinen hankintaani, koska nyt pystyin aidosti keskittymään pelkästään musiikin kuunteluun. Ajan mittaan aloin kuitenkin yhä useammin pistää merkille, että hiljaisemmilla kuunteluvoimakkuuksilla alarekisteri tuntui menettävän liikaa voimaa ja erottelua, eikä varsinkaan elokuvien taustoissa ollut enää samanlaista dynamiikkaa.

Havainto herättikin pohtimaan tarkemmin, missä kohdassa signaaliketjua äänenvoimakkuutta säädetään. Kokeilin asettaa Noden digitaalisen lähdön kiinteälle tasolle ja siirsin voimakkuudensäädön GLM:n kautta tehtäväksi. Ero oli yllättävän suuri, koska nyt samoilla kuunteluvoimakkuuksilla alarekisteri kuulosti paljon selkeämmältä, ja soundissa oli taas tuttua auktoriteettia sekä vaivattomuutta. Kun olin muutaman kerran vaihdellut näiden kahden toimintatilan välillä, kävi minulle selväksi, että GLM:n kautta tehty voimakkuudensäätö tuotti paremman lopputuloksen maltillisilla kuunteluvoimakkuuksilla. Tämän jälkeen en enää halunnut palata säätämään voimakkuutta striimeristä. Tuohon aikaan havainnolleni ei ollut vielä täysin kattavaa teknistä selitystä, mutta epäilin sen liittyvän signaalitasojen hallintaan (gain staging). Tämä herätti kiinnostukseni digitaalisen toistoketjun ja siihen vaikuttavien tekijöiden syvällisempään ymmärtämiseen. Tästä muodostui vuosien mittaan oma pitkäaikainen tutkimusaiheensa, jota olen kutsunut nimellä *The Level Quest*.

Myöhemmin perehdyin muun muassa Genelecin omiin gain stagingia käsitteleviin julkaisuihin, jotka tukivat valitsemaani lähestymistapaa. Olen sittemmin pyrkinyt ymmärtämään, miten äänitteen masterointi, digitaalinen vaimennus, signaalinkäsittely, kaiuttimien ominaisuudet ja kuuntelutilan akustiikka yhdessä määrittelevät sen, kuinka paljon alkuperäisen äänitteen informaatiosta lopulta on kuultavissa normaalissa olohuoneessa. Vaikka tämän kysymyksen perusteellinen selvittäminen jatkuu edelleen, käytännön ratkaisu oli löytynyt jo aikaisessa vaiheessa. Tämä toi kuitenkin mukanaan uuden ongelman: *miten säilyttää striimerin tarjoama käytettävyys, kun äänenvoimakkuutta ei enää säädetäkään striimerissä?*

<p align="center">
  <img src="../assets/photos/system/original-listening-setup.jpg" width="800">
  <br/>
  <em>Alkuperäinen kuuntelulaitteisto vuonna 2016: Genelec 8351A -monitoripari ja Bluesound Node 2 -striimeri.</em>
</p>

GLM:n kautta äänenvoimakkuutta pystyi säätämään myös ilman tietokonetta ja GLM-ohjelmistoa, sillä Genelec tarjosi siihen ratkaisuksi langallisen voimakkuudensäätimen ja langattoman kaukosäätimen. Silti koin isona ongelmana sen, ettei voinut nähdä tai tarkistaa ilman tietokonetta, mille tasolle äänenvoimakkuus oli viimeksi asetettu. Koska striimerin lähtötaso oli nyt kiinteä, monitorien edellinen asetus ratkaisi suoraan, kuinka kovalla äänenvoimakkuudella toisto alkaisi. Tämä aiheuttikin valitettavasti muutaman kerran matkan varrella erittäin ikävän yllätyksen, kun monitorit alkoivat tuutata erittäin kovalla äänenvoimakkuudella. Yhtenä käytettävyyteen ja turvallisuuteen liittyvänä vaatimuksena oli siis pystyä näkemään nykyinen volumetaso ja säätämään se sopivaksi ennen toiston käynnistämistä. Saman piti onnistua myös helposti keneltä tahansa laitteistoa käyttävältä perheenjäseneltä.

Loppuvuodesta 2017 päätin ratkaista seuraavan ei-niin-triviaalin ongelman: *Voisinko pitää voimakkuudensäädön monitoreissa, käyttää tuttua television kaukosäädintä koko laitteiston ohjaamiseen ja nähdä äänenvoimakkuuden asetuksen yhdellä silmäyksellä?*

## V1 — Säätönuppi, jota ohjelma voi kääntää

Ensimmäinen merkittävä läpimurto tapahtui vuoden 2018 alkupuolella, kun tutkin tarkemmin Genelecin langallista äänenvoimakkuudensäädintä. Yleismittarin avulla selvisi, että sähköisessä mielessä kyseessä oli tavallinen kolminapainen analoginen potentiometri. Säädintä kääntämällä yksinkertaisesti muutettiin GLM-adapterin näkemää jännitettä, sillä potentiometri toimi jännitejakajana, joka oli kytketty adapterin sisällä olevaan STM32-mikrokontrolleriin. Jos adapteri odotti potentiometriä, sen tilalle voisi laittaa digitaalisesti ohjattavan potentiometrin ja ikään kuin ”huijata” adapteria luulemaan, että joku on kääntänyt säädintä. Tämä oli ensimmäinen askel kohti GLM:n äänenvoimakkuuden ohjaamista ulkopuolisella laitteella.

<p align="center">
  <img src="../assets/photos/v1/gevol-v1-potentiometer-study.jpg" width="400">
  <br/>
  <em>GLM-adapterin 3,5 mm:n liittimen nastajärjestys ja potentiometristä mitatut jännitteet eri vaimennustasoilla.</em>
</p>

Seuraavaksi piti selvittää, voidaanko säätö saada toimimaan koko toiminta-alueella. Päätin käyttää MCP4161-potentiometriä, jonka liukukoskettimen asennon LPC1768-mikrokontrolleri pystyi asettamaan SPI-väylän kautta. Kirjasin testipenkissä rinnakkain GLM-ohjelmiston ilmoittaman vahvistuksen ja liukukoskettimen asetuksen. Mittaukset osoittivat, että vaikka vaste oli hyvin toistettava, se ei ollut lineaarinen käyttökelpoisella säätöalueella, joka tässä kokoonpanossa ulottui noin −95 dB:stä 0 dB:iin. Mittausdatan pohjalta toteutin kalibroinnin, joka kompensoi vasteen epälineaarisuuden ja mahdollisti äänenvoimakkuuden säätämisen noin 1 dB:n askelin. Tämä oli omassa käyttötarkoituksessani täysin riittävä tarkkuus.

<p align="center">
  <img src="../assets/photos/v1/gevol-v1-digital-potentiometer-linearity.jpg" width="600">
  <br/>
  <em>MCP4161-digitaalipotentiometrin liukukoskettimen asetusarvon ja GLM:n ilmoittaman vahvistuksen mitattu riippuvuus, jota hyödynnettiin GEVOL V1:n äänenvoimakkuudensäädön kalibroinnissa.</em>
</p>

Vanhassa Topfieldin digiboksissa oli valmiiksi kolme prototyypissä tarvitsemaani asiaa: kotelo, nelinumeroinen 7-segmenttinäyttö ja IR-vastaanotin. Alkuperäisen näyttöpaneelin 8052-ohjaimen käyttämästä protokollasta ei ollut saatavilla julkista dokumentaatiota, enkä halunnut käyttää tarpeettomasti aikaa sen selvittämiseen (reverse engineering). Irrotin ohjaimen piirilevyltä ja rakensin sen tilalle adapterin, jonka kautta LPC1768-mikrokontrolleri pystyi ohjaamaan olemassa olevaa 7-segmenttinäyttöä sekä ottamaan näytteitä IR-vastaanottimen signaalista. Kotelossa oli myös riittävästi tilaa GLM-adapterille ja LPC1768-mikrokontrollerin ympärille rakennetulle kytkentälevylle.

Topfield pääsi siis takaisin TV-tasolle, mutta tällä kertaa täysin uudessa roolissa. Näin syntyi oma järjestelmänsä, jolle annoin nimen GEVOL (GEnius VOLume), osittain Genelecin nimen (GENius ELECtronics) innoittamana.

GEVOLin omalla laiteohjelmistolla oli kaksi tehtävää, joilla oli hyvin erilaiset ajoitusvaatimukset. Kaukosäätimen IR-pulsseista piti ottaa näytteitä ja näyttöä päivittää säännöllisin välein. IR-komennot piti tulkita ja voimakkuusasetus päivittää sitä mukaa kuin komentoja tuli. Kokeilin aluksi toteuttaa nämä toiminnot reaaliaikakäyttöjärjestelmän erillisissä säikeissä, mutta säikeiden synkronointi lisäsi ohjelmiston monimutkaisuutta tuomatta juurikaan käytännön hyötyä. Yksinkertaisemmassa ratkaisussa ajastimet huolehtivat näytteenoton ja näytön virkistyksen täsmällisestä ajoituksesta. Yhden pääsilmukan varaan rakennettu ohjelmisto tulkitsi vastaanotetut IR-komennot, muutti digitaalisen potentiometrin asetusta ja päivitti näytöllä näkyvän äänenvoimakkuuslukeman.

Kesän 2018 aikana testipenkissä tehdystä kokeilusta kehittyi lopulta toimiva laite, jota pystyi käyttämään kotisohvalta käsin. Television kaukosäädin sääti nyt monitorien voimakkuutta GLM-adapterin kautta ja näytöltä pystyi näkemään nykyisen volumetason. Digitaalinen ääni kulki edelleen suoraan striimeristä kaiuttimille säilyttäen alkuperäisen signaalin täyden dynamiikan.

<p align="center">
  <img src="../assets/photos/v1/gevol-v1-front-and-inside.jpg" width="800">
  <br/>
  <em>GEVOL V1 kesäkuussa 2018 — uusiokäyttöön otetussa Topfieldin kotelossa ovat alkuperäinen GLM-adapteri, LPC1768-pohjainen elektroniikka ja toimiva äänenvoimakkuusnäyttö.</em>
</p>

## V2 — Mistä tietää, milloin lähde soi?

Seuraava haaste liittyi digitaalisten äänilähteiden välillä vaihtamiseen. Esimerkiksi siirtyminen musiikin kuuntelusta television katseluun vaati turhan usein ylimääräistä säätämistä, koska striimerin automaattinen tulonvalinta ei aina toiminut halutulla tavalla. Tämä vaikeutti päivittäistä käyttöä varsinkin muiden perheenjäsenten osalta. Halusin GEVOLin toimivan älykkäänä audiohubina, joka valitsisi sisääntulon automaattisesti, kun toisto jostakin lähteestä aloitettiin. Seuraavan version prototyyppi osasi jo vaihtaa S/PDIF-tuloa mikrokontrollerin ohjaamana, mutta piti vielä selvittää, milloin automaattinen vaihto *pitäisi* tehdä.

Lähdin tutkimaan asiaa AK4118-piiriin perustuvalla vastaanotinkortilla, jossa oli kolme digitaalista sisääntuloa. Pienten muutosten jälkeen sain kortin kytkettyä mikrokontrolleriin I²C-väylän kautta. Näin pystyin lukemaan vastaanottimen tilatietoja, kuten signaalin lukitustilan, näytteenottotaajuuden ja formaatin. Tämä vaikutti aluksi lupaavalta, kunnes vastaan tuli fundamentaalinen ongelma: lähde saattoi lähettää kelvollisia S/PDIF-kehyksiä vielä toiston pysäyttämisen jälkeen eli vastaanotin pysyi lukittuneena, vaikka itse data oli pelkkää hiljaisuutta (digital silence). Vastaanottimen lukitustieto ei siis itsessään riittänyt aktiivisen äänilähteen tunnistamiseen. GEVOL olisi saattanut pitää hiljaisuutta lähettävän tulon valittuna, vaikka toisesta lähteestä olisi jo aloitettu toisto.

<p align="center">
  <img src="../assets/photos/v2/gevol-v2-spdif-decoder-study.jpg" width="800">
  <br/>
  <em>V2:n digitaalisen audiosignaalin reitityksen varhaisia käsinkirjoitettuja suunnittelumuistiinpanoja, joissa hahmottuvat S/PDIF-signaalipolut ja laitteiston ohjausliitännät.</em>
</p>

Ratkaisu löytyi seuraamalla tilanvaihdoksia vastaanottimen dekoodatussa sarjamuotoisessa audiosignaalissa. Kun laiteohjelmisto laski tilanvaihdosten määrän lyhyellä aikavälillä, se pystyi erottamaan jatkuvan digitaalisen hiljaisuuden aktiivisesta signaalista. Lopullisessa V2:ssa AK4113-pohjainen kortti huolehti tunnistuksesta ja tilatiedoista, ja erillinen kytkinkortti reititti signaalin. Automaattinen tulonvalinta perustui nyt tulojen aktiivisuuteen ja niille määriteltyyn prioriteettijärjestykseen. Järjestelmä valitsi aktiivisista lähteistä aina korkeimmalle priorisoidun ja siirtyi sen hiljennyttyä seuraavaan aktiiviseen lähteeseen. Halutessani pystyin edelleen valitsemaan tulon myös manuaalisesti.

Laite osasi nyt siis vaihtaa tuloa itsenäisesti, mutta lisäksi piti myös nähdä, minkä se oli valinnut. Siinä missä V1 näytti ainoastaan äänenvoimakkuuden, uuden version graafisella TFT-näytöllä pystyin esittämään valitun lähteen ja äänenvoimakkuuden rinnakkain sekä toteuttamaan erillisen näkymän tulonvalintaa varten. Kiertosäätimen painaminen tai kiertäminen saattoi tarkoittaa normaalikäytössä yhtä ja sisääntuloa valitessa toista. Mallinsin nämä tilanteet tilakoneella, jotta ohjelmisto osasi tulkita käyttäjän valinnat sen mukaan, mikä näkymä oli aktiivinen.

Sekä tulosignaalin tunnistus että käyttölaitteet tuottivat nyt tapahtumia. Signaalin muutos ja käyttäjän etupaneelista tekemä valinta saattoivat saapua ajallisesti lähes yhtä aikaa. Tapahtumien käsittely ja päätöksenteko keskitettiin yhteen ohjelmiston osaan, jossa käyttäjän tekemät valinnat olivat automaattista tulonvalintaa tärkeämpiä. Näyttö päivittyi vastaamaan järjestelmän uutta tilaa kertoen lopputuloksen.

Keväällä 2019 valmistunut alumiinikoteloitu V2 korvasi Topfieldin koteloon rakennetun V1-prototyypin, joka oli toiminut moitteettomasti päivittäisessä käytössä vajaan vuoden. Monitorien äänenvoimakkuuden säädön lisäksi GEVOL huolehti nyt automaattisesta lähteenvalinnasta ja tarjosi käyttäjälle aiempaa kattavampaa tietoa järjestelmän tilasta.

<p align="center">
  <img src="../assets/photos/v2/gevol-v2-internal-layout.jpg" width="800">
  <br/>
  <em>GEVOL V2:n sisäinen rakenne — modulaarinen laitteistototeutus, jossa yhdistyvät valmiit moduulit, käsin rakennettu elektroniikka ja erillisjohtimilla toteutetut kytkennät.</em>
</p>

<p align="center">
  <img src="../assets/photos/v2/gevol-v2-final.jpg" width="800">
  <br/>
  <em>Valmis GEVOL V2 vuonna 2019. Alumiinikoteloon rakennetun laitteen graafinen TFT-näyttö kertoo valitun lähteen, signaalin tilan ja äänenvoimakkuuden.</em>
</p>

## V3 — Laitteesta alustaksi

Sanotaan, että tyytyväisyys tappaa kehityksen. Aloin seuraavaksi pohtia, voisiko laitetta ohjata myös muilla tavoin etupaneelin ja kaukosäätimen lisäksi. V2:lla tehdyt ensimmäiset verkkokokeilut osoittivat, että laitteen ohjaaminen esimerkiksi selaimen kautta oli mahdollista. Verkkotoimintojen laajentaminen olisi kuitenkin lisännyt merkittävästi olemassa olevan mikrokontrolleripohjaisen toteutuksen monimutkaisuutta. Linux-pohjainen Raspberry Pi tarjosi puolestaan valmiin verkkopinon, USB-laitetuen sekä mahdollisuuden ajaa suoratoisto-ohjelmistoa GEVOLin rinnalla. Kysymys oli lähinnä siitä, miten hyödyntää näitä mahdollisuuksia, mutta säilyttää samalla laitteen tuttu toimintatapa.

Mikrokontrolleripohjaisessa toteutuksessa esimerkiksi painikkeiden tilan näytteenotto oli perustunut laitteistoajastimen tarjoamaan täsmälliseen ajoitukseen. Linuxin käyttäjätilassa ajettavalla sovelluksella ei kuitenkaan ollut käytettävissään vastaavia ajoitustakuita. Painikkeiden tilan jatkuvan näytteenoton sijaan hyödynsin Linuxin tarjoamia syötetapahtumia, mutta säilytin järjestelmän päätöksenteon keskitettynä sovelluksen pääsilmukkaan. Verkko- ja laiteoperaatiot saattoivat tapahtua erillisissä säikeissä, jotka välittivät tapahtumat pääsilmukalle. Etupaneelin painikkeesta ja selaimesta annetut komennot voitiin näin käsitellä sovelluksessa samalla tavalla.

Muokatuilla vastaanotinmoduuleilla tehdyt kokeilut olivat osoittaneet, mitä ominaisuuksia digitaalitulojen elektroniikalta tarvitsin. V3:ssa integroin AK4113:n ympärille rakennetun elektroniikan itse suunnittelemalleni pääpiirilevylle, jonka valmistutin JLCPCB:llä. Harmikseni ensimmäisellä levyversiolla Raspberry Pi ei saanut yhteyttä vastaanotinpiiriin, koska piirin ohjausliitännän toimintatila oli jäänyt määrittämättä laitteistotasolla. Pienellä korjausjohtimella sain piirin asetettua I²C-tilaan ja pystyin jatkamaan kehitystä samalla piirilevyllä. Seuraavassa levyversiossa myös AES/EBU-lähtö siirtyi pääpiirilevylle ja näyttö sekä käyttölaitteet sijoitettiin etupaneelin omalle piirilevylle.

<p align="center">
  <img src="../assets/photos/v3/gevol-v3-main-pcb-v1.0-with-aes-board.jpg" width="800">
  <br/>
  <em>GEVOL V3:n ensimmäinen itse suunniteltu pääpiirilevy Raspberry Pi:n päällä. AES/EBU-lähtö on vielä toteutettu erillisellä käsin rakennetulla piirilevyllä.</em>
</p>

Laitekotelosta tuli myös osa suunnittelua. Opettelin käyttämään 3D-CADia, jotta pystyin sijoittamaan piirilevyt, kohdistamaan takapaneelin liittimet ja määrittelemään näytön upotuksen ennen alumiinipaneelien koneistusta.

<p align="center">
  <img src="../assets/photos/v3/gevol-v3-enclosure-3d-design.jpg" width="800">
  <br/>
  <em>GEVOL V3:n kotelon varhaiset 3D-CAD-mallit, joiden avulla suunnittelin elektroniikan, näytön, käyttölaitteiden ja takapaneelin liittimien mekaanisen integroinnin.</em>
</p>

Ensimmäisen V3-laitteen käyttöönotossa tuli kuitenkin vastaan uusia haasteita. Sopivissa olosuhteissa kotelon koskettaminen aiheutti ESD-häiriön, joka nollasi AK4113:n. Tämän jälkeen laite ei enää tunnistanut digitaalista signaalia ennen uudelleenkäynnistystä. Onneksi vian juurisyy löytyi melko nopeasti, ja elektroniikan ja kotelon välistä maadoitusta parantamalla ongelma saatiin poistettua. Merkittävin laitteistotason suunnitteluvirhe oli kuitenkin pääpiirilevyllä Raspberry Pi:n 5 V:n syöttöön mitoitetun kuparivedon liian pieni leveys ja siitä aiheutuva jännitehäviö virrankulutuksen kasvaessa. Tämän korjaaminen vaati ylimääräisen virtajohtimen juottamisen piirilevylle alkuperäisen vedon rinnalle.

<p align="center">
  <img src="../assets/photos/v3/gevol-v3-final-assembly-inside.jpg" width="800">
  <br/>
  <em>GEVOL V3:n uudistettu laitteisto, jossa integroitu pääpiirilevy ja erillinen etupaneelin piirilevy on suunniteltu sopimaan alumiinikoteloon.</em>
</p>

Digitaalinen potentiometri oli ratkaissut alkuperäisen äänenvoimakkuudensäätöön liittyvän ongelman. USB-liitännän myötä tarjoutui kuitenkin mahdollisuus tutkia, voisiko GEVOL kommunikoida suoraan GLM-adapterin kanssa. Seurasin Genelecin oman ohjelmiston ja adapterin välistä liikennettä ymmärtääkseni, miten ne viestivät keskenään. Selvittämäni protokollan pohjalta toteutin GLM-adapterin ohjauksen omana ohjelmistokomponenttinaan. GEVOL pystyi nyt lähettämään voimakkuus- ja mykistyskomennot suoraan adapterin kautta. Lisäksi pystyin nyt ohjaamaan monitorien valmiustilaan siirtymistä ja herättämistä. Monitorien ohjaaminen onnistui nyt yhtenäisellä tavalla riippumatta siitä, annettiinko komento etupaneelista, IR-kaukosäätimellä vai verkkokäyttöliittymästä.

GLM:n USB-ohjausprotokollan selvittäminen oli yksi V3:n kehitystyön merkittävimmistä läpimurroista. Digitaalisen potentiometrin asettamat rajoitukset poistuivat, ja käytettävissä oli nyt koko äänenvoimakkuuden säätöalue täsmällisin 0,5 dB:n askelin. Päädyin kuitenkin käyttämään edelleen 1 dB:n askelkokoa, jonka voisi tarvittaessa määritellä laitteen asetuksissa.

Myöhemmin toteutin vielä viimeisen merkittävän kehitysaskeleen: striimeritoiminnallisuuden tuomisen osaksi GEVOLia. V3:n pääpiirilevyä suunnitellessani olin jo varautunut tähän mahdollisuuteen jättämällä ylimääräisen S/PDIF-tulon sisäistä äänilähdettä varten. Striimeritoiminnallisuuden toteutin integroimalla GEVOL-ohjelmiston Volumio 3 -ympäristöön. Volumiolle kehittämäni GEVOL-plugin ohjasi äänenvoimakkuuskomennot GLM:lle sen sijaan, että audiosignaalia olisi vaimennettu ALSAn ohjelmistopohjaisella voimakkuudensäädöllä. Näin sain takaisin ominaisuuden, josta olin pitänyt alkuperäisessä Bluesound-kokoonpanossa: pystyin taas säätämään voimakkuutta suoraan suoratoistosovelluksesta, mutta lopullinen voimakkuudensäätö tehtiin vasta monitoreissa.

<p align="center">
  <img src="../assets/photos/v3/gevol-v3-final-assembly-with-spdif-hat.jpg" width="800">
  <br/>
  <em>GEVOL V3:n S/PDIF-audio-HAT, jonka kautta integroidun striimerin digitaalinen lähtö on kytketty takaisin GEVOLin tulopiiriin.</em>
</p>

Ensimmäinen V3-laite valmistui vuoden 2021 alkupuolella ja korvasi ansiokkaasti lähes kaksi vuotta palvelleen V2-laitteen. Tämä sama laite on edelleen päivittäisessä käytössä tätä kirjoitettaessa yli viisi vuotta myöhemmin. Toimintavarmuus on ollut erittäin hyvä, ja ne harvat kerrat, jolloin laite on jouduttu käynnistämään uudelleen toimintahäiriön vuoksi, ovat liittyneet Volumio OS:n ongelmiin. Yhtenä ohjelmistoarkkitehtuurin vahvuutena on puolestaan ollut se, että olen pystynyt vuosien mittaan kehittämään laitteen toiminnallisuutta asteittain ilman muutoksia sen elektroniikkaan.

Vuosina 2021–2022 valmistin myös muutamia laitteita ja myin ne muille Genelec-harrastajille. Covid-19-pandemian ja sen aiheuttaman komponenttipulan vuoksi projekti jäi kuitenkin joksikin aikaa hieman pienemmälle prioriteetille.

<p align="center">
  <img src="../assets/photos/v3/gevol-v3-rear-panel-final.jpg" width="800">
  <br/>
  <em>Valmiin GEVOL V3:n takapaneeli, jossa näkyvät digitaalisen audion ja järjestelmän liitännät.</em>
</p>

<p align="center">
  <img src="../assets/photos/v3/gevol-v3-final.jpg" width="800">
  <br/>
  <em>Valmiin GEVOL V3:n etupaneeli, jossa on graafinen näyttö, kiertosäädin ja valaistu tilailmaisin.</em>
</p>

Vaikka alkuperäiset tavoitteet olivat nyt toteutuneet, kehitystyö ei suinkaan päättynyt tähän. Vuosien aikana syntyi uusia ajatuksia siitä, millainen GEVOL voisi tulevaisuudessa olla ja miten sen arkkitehtuuri voisi tukea näiden ajatusten toteuttamista.

## Kestävää kehitystä

V3:n osoittauduttua pitkäikäiseksi ja toimintavarmaksi ratkaisuksi aloin vähitellen pohtia GEVOLin tulevaisuutta hieman erilaisesta näkökulmasta. Uusien ominaisuuksien lisäämisen sijaan minua alkoi kiinnostaa se, kuinka pitkälle järjestelmää voisi kehittää ilman, että toimiviksi osoittautuneita asioita joutuisi rakentamaan uudelleen.

Tässä kehitysvaiheessa hyödynsin myös ensimmäistä kertaa tekoälyavusteisia työkaluja GEVOL-projektissa. Tekoälystä tuli hyödyllinen sparrauskumppani erilaisten arkkitehtuurivaihtoehtojen tutkimisessa, suunnitteluratkaisujen arvioinnissa ja toteutuksen viimeistelyssä. Koska olin suunnitellut ja toteuttanut aiemmat laitesukupolvet itse, minulla oli jo syvällinen ymmärrys järjestelmästä, mikä antoi hyvän pohjan näiden työkalujen tehokkaalle hyödyntämiselle.

Monet ideat olivat ehtineet kypsyä, joten nyt oli aika tarkastella ohjelmistoa kokonaisvaltaisemmin arkkitehtuurin näkökulmasta. Refaktoroinnin ensisijaisena tavoitteena oli selkeyttää komponenttien vastuita, toiminnallisia rajauksia sekä omistus- ja riippuvuussuhteita. Samalla voitiin parantaa ohjelmiston yleistä laatua ja ylläpidettävyyttä. Muutosten myötä sovellusytimelle voitiin määritellä selkeät rajapinnat, joiden kautta siihen olisi jatkossa mahdollista liittää erilaisia käyttöliittymiä ja laitteistototeutuksia. Tämä avaa mahdollisuuksia kokonaan uudenlaisille laitekokoonpanoille ja kehitysalustoille.

Aikaisemmissa ohjelmistoversioissa hyväksi osoittautunutta keskitetyn päätöksenteon periaatetta vahvistettiin edelleen. Uudistetussa arkkitehtuurissa järjestelmän tilan hallinta on keskitetyn ohjaussilmukan vastuulla, ja muut komponentit välittävät sille havaintoja tai muutospyyntöjä. Ohjaussilmukka soveltaa järjestelmän toimintaa ohjaavia sääntöjä ja välittää päivitetyn tilan käyttöliittymille. Päätös siitä, *milloin* lähde vaihdetaan, tehdään sovelluksessa. Laiteajuri puolestaan huolehtii siitä, *miten* vaihto toteutetaan laitteistossa. Etupaneeli noudattaa samaa työnjakoa: se esimerkiksi tulkitsee kiertosäätimen liikkeen muutospyynnöksi ja näyttää sovelluksen ilmoittaman äänenvoimakkuuden.

Yksi merkittävimmistä rakenteellisista muutoksista liittyi jo V2:ssa käyttöön otettuun tilakoneeseen. Aikaisemmassa toteutuksessa tapahtumien käsittely oli osittain sidoksissa käyttöliittymän aktiiviseen näkymään. Uudistetussa arkkitehtuurissa tilakoneen toiminta perustuu sen sijaan ensisijaisesti sovellusytimen sisäiseen toimintatilaan. Käyttöliittymän tehtävänä on välittää käyttäjän toiminnasta syntyviä tapahtumia sovellukselle ja esittää sovelluksen sille välittämä tilatieto.

Tämän muutoksen myötä järjestelmän toimintalogiikka ei enää samalla tavalla riipu siitä, millaisella käyttöliittymällä laitetta ohjataan. Samaa sovellusydintä voidaan hyödyntää erilaisissa käyttöliittymätoteutuksissa ilman, että järjestelmän toimintaa ohjaavia sääntöjä tarvitsee toteuttaa uudelleen.

```mermaid
flowchart LR
    UI["Käyttöliittymät"]
    INPUT["Järjestelmätapahtumat"]
    CORE["Sovellusydin<br/>Tila, toimintalogiikka ja säännöt"]
    HW["Laitteistoadapterit"]

    UI -->|Käyttäjän toimintapyynnöt| CORE
    INPUT -->|Tapahtumat| CORE
    CORE -->|Tilapäivitykset| UI
    CORE -->|Komennot| HW
```

*Sovelluslogiikan, käyttöliittymien ja laitteistokohtaisten toteutusten erottaminen uudistetussa GEVOL-arkkitehtuurissa.*

Jo V3:n kehitystyössä olin hyödyntänyt osittain simuloitua ympäristöä yksittäisten ohjelmistokomponenttien kehittämiseen ja testaamiseen Windows- tai Linux-ympäristöissä. Ohjelmiston kääntäminen ja toistuvat kehitys- ja testauskierrokset Raspberry Pi:llä olivat melko hitaita, joten kehitystyötä pystyi nopeuttamaan merkittävästi hyödyntämällä host-ympäristöä.

Arkkitehtuuriuudistuksen yhteydessä vein host-simuloinnin loppuun saakka. Laitteistokohtaiset komponentit voitiin nyt korvata simuloiduilla toteutuksilla muuttamatta sovellusydintä. Näin pystyin kehittämään ja testaamaan järjestelmän toimintalogiikkaa ja käyttöliittymää kokonaisuutena ilman varsinaista kohdelaitteistoa. SDL-kirjastoon perustuvan näyttöajurin avulla pystyin kehittämään myös TFT-näytön ohjauskirjastoa, fontteja ja muuta grafiikkaa ilman fyysistä näyttöä. Kyseessä ei ollut erillinen simulaatiota varten rakennettu sovellus, vaan sama ohjelmisto erilaisella komponenttikokoonpanolla.

Host-simuloinnin lisäksi rakensin virtualisoituun ympäristöön erilliset käännöspalvelimet (build nodes), joiden avulla pystyin ristiinkääntämään ohjelmiston tehokkaalla pöytä-PC:llä eri kohdealustoille huomattavasti nopeammin kuin kääntämällä sen suoraan kohdelaitteistolla.

Uudistettu arkkitehtuuri tarjoaa mielenkiintoisia mahdollisuuksia myös laitteiston jatkokehitykselle. Esimerkiksi natiivilla S/PDIF-lähdöllä varustetun laitealustan hyödyntäminen poistaisi erillisen audio-HATin tarpeen (HiFiBerry Digi2 Pro). Itsenäisesti toimiva mikrokontrolleripohjainen etupaneeli puolestaan mahdollistaisi kokonaan uudenlaisten näyttömoduulien ja käyttöliittymäteknologioiden hyödyntämisen ilman merkittäviä muutoksia sovellusytimeen.

Uudistettua ohjelmistoa on testattu olemassa olevalla V3-laitteistolla, joskaan GLM-ohjaus ei sisältynyt kyseiseen testaukseen. Kattava validointi päivittäisessä käytössä on vielä edessä. Arkkitehtuurin kehittäminen ei kuitenkaan ole edellyttänyt uuden laitesukupolven rakentamista.

Arkkitehtuuriuudistuksen myötä GEVOLin kehittämistä ei enää tarvitse samalla tavalla sitoa yksittäisiin laitesukupolviin. Ohjelmistoa ja fyysistä laitetta voidaan kehittää eri tahdissa, ja uusia teknologioita voidaan hyödyntää ilman, että järjestelmän hyväksi osoittautuneita toimintaperiaatteita tarvitsee muuttaa. Näin GEVOL voi jatkaa kehittymistään myös silloin, kun sen taustalla olevat teknologiat vaihtuvat.

<p align="center">
  <img src="../assets/photos/v4/gevol-v4-design-draft.jpg" width="800">
  <br/>
  <em>Tekoälyavusteisesti laadittu minimalistinen suunnittelukonsepti seuraavan sukupolven GEVOLista.</em>
</p>

## Takaisin olohuoneeseen

Vaikka GEVOL sai alkunsa harrasteprojektina, sen kehittäminen on vaatinut vuosien mittaan pitkäjänteisyyttä, keskittymistä ja harkittuja suunnittelupäätöksiä. Suuri osa kehitystyöstä tapahtui aikaisin aamulla tai myöhään illalla, usein täyden työpäivän jälkeen. Toisinaan sopivan ratkaisun löytäminen vaati pitkäkestoista tutkimista ja kokeilemista, kun taas joskus vaikealtakin vaikuttanut ongelma ratkesi nopeasti systemaattisella lähestymistavalla. Välillä parasta, mitä projektin edistämiseksi saattoi tehdä, oli ottaa siihen hetkeksi etäisyyttä.

Jälkikäteen tarkasteltuna monet projektin aikana tehdyistä keskeisistä suunnitteluratkaisuista ovat osoittautuneet onnistuneiksi. Digitaalisen audiosignaalin säilyttäminen muokkaamattomana, signaali- ja ohjauspolkujen erottaminen toisistaan sekä pyrkimys yksinkertaiseen mutta joustavaan arkkitehtuuriin ovat kantaneet läpi eri laitesukupolvien.

Vaikka tekniset tavoitteet ovat ohjanneet kehitystyötä alusta lähtien, projektin suurin henkilökohtainen anti on ollut mahdollisuus laajentaa omaa osaamistani ja haastaa itseäni uusilla sekä tuntemattomilla osaamisalueilla. Alun perin varsin yksinkertaisesta elektroniikkakokeilusta kasvoi vuosien mittaan kokonaisuus, jossa yhdistyivät elektroniikkasuunnittelu, sulautetut järjestelmät, Linux, verkkoteknologiat, ohjelmistoarkkitehtuuri ja mekaniikkasuunnittelu. Erityisen opettavaista oli ymmärtää, miten nämä kaikki saadaan toimimaan yhdessä.

Ohjelmistokehitykseen on nykyisin saatavilla valtavasti tietoa ja valmiita ratkaisuja erilaisten kirjastojen ja avoimen lähdekoodin projektien muodossa. Usein valmiista ratkaisusta kuitenkin puuttui jokin pieni, mutta GEVOLin kannalta merkityksellinen yksityiskohta tai ominaisuus. Valitsin jo projektin alkumetreillä hieman vaivalloisemman tien suunnitella ja toteuttaa keskeiset ratkaisut itse, sillä näin pystyin myös oppimaan enemmän. Pelkästä tiedosta ei ole hyötyä, ellei sitä osaa soveltaa. En tietenkään väitä keksineeni kaikkea uudelleen, mutta tutkimalla ja kokeilemalla löysin moniin ongelmiin yksinkertaisemman ja juuri tätä projektia paremmin palvelevan ratkaisun.

Erityisesti sulautettujen järjestelmien ohjelmistokehityksessä yhtenä tavoitteenani on ollut myös uudelleenkäytettävyys. Samoja toiminnallisuuksia tarvitaan usein muissakin projekteissa, varsinkin silloin, kun käytetään samantyyppisiä kehitysalustoja. Osana tätä kehitystyötä jatkokehitin omaa laitteistoabstraktiokirjastoani (Hardware Abstraction Layer, HAL), jonka tavoitteena oli mahdollistaa saman sovelluskoodin hyödyntäminen erilaisilla laitealustoilla, kuten Raspberry Pi:llä, ESP32:lla tai STM32:lla. Näin yksittäiseen projektiin käytetty kehitystyö hyödyttää myös tulevia projekteja.

Projektin aikana konkretisoitui myös se, kuinka pitkä matka ensimmäisestä toimivasta prototyypistä on valmiiseen ja viimeisteltyyn laitteeseen. Muutamassa illassa voi saada aikaan paljon koodia ja toimivia teknisiä ratkaisuja, mutta proof-of-concept on vasta lähtökohta varsinaiselle tuotekehitykselle. GEVOLin kehittäminen laajemmalle käyttäjäkunnalle tarkoitetuksi kaupalliseksi tuotteeksi asettaisi kokonaisuudelle vielä omat lisävaatimuksensa, vaikka siitä ei varsinaisesti kovin kaukana etenkään toiminnallisuuden puolesta ollakaan.

Nyt olohuoneessa musiikkia kuunnellessani minun ei tarvitse juurikaan ajatella sitä teknologiaa, joka mahdollistaa laitteiston toiminnan. Voin keskittyä siihen, mistä koko projekti sai aikanaan alkunsa – musiikin kuunteluun ja vaivattomaan käyttökokemukseen.

Projektin palkinto onkin ollut kaksijakoinen: toimintavarma, tinkimätöntä äänentoistoa palveleva järjestelmä sekä sen rakentamisesta kertynyt kokemus ja ymmärrys, joita olen voinut osin hyödyntää myös työelämässä.

Ja lopuksi vielä klassinen klisee, jonka voin kuitenkin rehellisesti todeta pitävän paikkansa: merkityksellisintä ei ollut pelkästään valmis laite vaan *taival*, jonka kuljin sen toteuttamiseksi.

---

*Tämä kirjoitus perustuu alkuperäiseen suomenkieliseen käsikirjoitukseeni ja projektin dokumentaatioon. Kirjoituksen editoinnissa ja englanninkielisen version kääntämisessä on hyödynnetty tekoälyä.*
