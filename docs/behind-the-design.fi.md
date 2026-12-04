# GEVOL – Pinnan alla

GEVOLin toimintaperiaatteen ymmärtämiseksi on ensin ymmärrettävä ongelma, jota sillä pyritään ratkaisemaan. Ongelma ei alun perin paljastunut teknisiä dokumentteja lukemalla, vaan musiikkia kuuntelemalla.

GEVOL on Genelec SAM -monitorien ympärille suunniteltu digitaalisen äänentoistojärjestelmän ohjain. Se yhdistää usean digitaalisen äänilähteen valinnan, monitorien äänenvoimakkuudensäädön ja eri ohjaustavat yhdeksi järjestelmäksi. Vaikka siinä on myös sisäinen striimeri, ei striimeri itsessään määrittele laitteen toimintaperiaatetta.

Tämä kirjoitus käsittelee keskeisiä suunnitteluratkaisuja niiden nykyisessä muodossa. Fyysisenä laitteistona on päivittäisessä käytössä oleva GEVOL V3, kun taas ohjelmistoarkkitehtuurin kuvaus perustuu uudistettuun koodipohjaan. Arkkitehtuurin kehittäminen ei ole edellyttänyt uuden laitteen rakentamista, mutta uudistetun ohjelmiston kattava validointi päivittäisessä käytössä on vielä edessä. Projektin kehityshistoriasta kertoo erillinen kirjoitus [The Journey](the-journey.fi.md).

## Suunnittelufilosofia

Olohuoneen äänentoistolaitteistossa äänenlaadun ja käytettävyyden vaatimukset voivat toisinaan joutua ristiriitaan keskenään. Oman laitteistoni kohdalla esimerkiksi striimerin tarjoama käytön helppous ja halu säätää äänenvoimakkuutta vasta monitoreissa johtivat tilanteeseen, jossa näitä kahta asiaa ei ollut mahdollista saada sellaisenaan samassa kokoonpanossa. GEVOLin suunnittelussa pyrkimyksenä on ollut sovittaa nämä tavoitteet yhteen siten, ettei päivittäinen käyttö vaadi käyttäjältä ymmärrystä järjestelmän teknisestä toteutuksesta.

**Yhtenä keskeisenä lähtökohtana on pitää digitaalisen audiosignaalin reititys erillään sen toistoon liittyvästä ohjauksesta. Toinen on pyrkiä poistamaan käyttäjältä mahdollisimman paljon sellaisia toimenpiteitä, jotka järjestelmä voi tehdä luotettavasti itse.** Esimerkiksi television katseluun siirtymisen ei pitäisi edellyttää eri laitteiden asetusten muuttamista tai usean kaukosäätimen käyttämistä.

Yksinkertaisuus ei tässä tarkoita ominaisuuksien puutetta. Se tarkoittaa ennemminkin sitä, että järjestelmän toiminta on ennakoitavaa ja että sen sisäisillä komponenteilla on selkeästi määritellyt tehtävät. Joustavuus puolestaan syntyy mahdollisuudesta vaihtaa yksittäinen komponentti tai integroida uusi teknologia ilman, että toimiviksi osoittautuneita ratkaisuja on rakennettava uudelleen.

## Kaksi erillistä polkua

Äänentoistojärjestelmää suunniteltaessa on hyvä pohtia, missä kohdassa signaaliketjua erilaiset signaalinkäsittelyyn liittyvät toiminnot on tarkoituksenmukaista toteuttaa. Jos digitaalinen signaalinkäsittely ja huonekorjaus tehdään kaiuttimia syöttävässä laitteessa, on luontevaa huolehtia siellä myös äänenvoimakkuudensäädöstä. Tällaisia ratkaisuja ovat esimerkiksi Volumion CamillaDSP-pohjainen FusionDSP-lisäosa, Dirac Live -huonekorjausta hyödyntävät miniDSP-audioprosessorit sekä vaativiin monikanavajärjestelmiin suunnitellut Trinnov AV-prosessorit.

Genelecin SAM-järjestelmässä lähestymistapa on kuitenkin erilainen. Signaalinkäsittely on hajautettu monitoreihin ja subwoofereihin, mutta koko järjestelmän kalibrointi ja ohjaus tapahtuvat keskitetysti GLM:n avulla. Tämän arkkitehtuurin edut korostuvat erityisesti laajoissa monikanavajärjestelmissä, joissa useiden kaiuttimien ja subwooferien taajuusvasteet, tasot ja ajallinen yhteensovitus voidaan hallita yhtenä kokonaisuutena. Kahden kanavan stereojärjestelmässä vastaavat toiminnot on puolestaan suhteellisen helppoa toteuttaa myös keskitetyssä audioprosessorissa.

Genelecin SAM-monitoreissa äänenvoimakkuudensäätö tehdään digitaalisen signaalinkäsittelyn viimeisenä vaiheena ennen DA-muunnosta. GEVOLin lähtökohtana on hyödyntää tätä ominaisuutta ja välittää monitoreille alkuperäisellä tasolla oleva digitaalinen audiosignaali, jolloin kuunteluvoimakkuuden säätäminen ei muuta signaalitasoa ennen monitorien omaa signaalinkäsittelyä.

Kyse on siis signaalitasojen hallinnasta (*gain staging*) osana koko toistoketjua, ei siitä, etteikö digitaalista vaimennusta voitaisi toteuttaa laadukkaasti muuallakin. Vaimennuksen vaikutukset riippuvat muun muassa äänitteen dynamiikasta, käytettävissä olevasta bittisyvyydestä, signaalinkäsittelyn toteutuksesta ja kuunteluolosuhteista. GEVOLissa ei pyritä ratkaisemaan näitä kaikkia kysymyksiä uudella audionkäsittelyalgoritmilla, vaan hyödyntämään olemassa olevan järjestelmän ominaisuuksia mahdollisimman tarkoituksenmukaisesti ja välttämään ylimääräistä vaimennusta kohdassa, jossa sitä ei tarvita.

GEVOLin ulkoiset digitaalitulot reititetään AK4113-piirin kautta. Digitaalisen audion ohjaaminen ulostuloon tapahtuu laitteistotasolla, eikä GEVOLin ohjaussovelluksen tarvitse lukea tai käsitellä PCM-näytteitä. Linux-ympäristön vastuulle jää se, minkä tulon signaali välitetään eteenpäin ja millä äänenvoimakkuudella monitorit sitä toistavat. Äänenvoimakkuus- ja mykistyskomennot välitetään USB-liitännän kautta GLM-adapterille, joka kommunikoi monitorien kanssa erillisessä ohjausverkossa.

GEVOLissa on ulkoisten äänilähteiden lisäksi myös sisäinen striimeri. Volumio 3 toimii samalla Raspberry Pi -alustalla kuin GEVOLin ohjaussovellus. HiFiBerry Digi2 Pro tuottaa sisäiselle striimerille digitaalisen S/PDIF-lähdön, joka on kytketty pääpiirilevylle suunnitteluvaiheessa varattuun neljänteen digitaalituloon. Näin myös striimeri on GEVOLin kannalta yksi äänilähde muiden joukossa.

Volumioon toteuttamani GEVOL-plugin välittää suoratoistosovellusten voimakkuuskomennot GEVOLille. Audiosignaalia ei tarkoituksella vaimenneta ALSAn ohjelmistopohjaisella voimakkuudensäädöllä. Käyttäjä voi silti säätää äänenvoimakkuutta tutusta sovelluksestaan samalla tavalla kuin sellaisessa järjestelmässä, jossa striimeri itse tekee vaimennuksen.

```mermaid
flowchart TB
    SRC["Digitaaliset äänilähteet<br/>(Ulkoiset / sisäinen striimeri)"]
    ROUTER["AK4113<br/>Audioreititys"]
    OUT["Galvaanisesti erotetut lähdöt<br/>(AES/EBU · S/PDIF)"]
    SAM["Genelec SAM<br/>(DSP ja voimakkuudensäätö)"]

    UI["Ohjaustavat<br/>(Etupaneeli · IR · HTTP · Volumio)"]
    CTRL["GEVOL<br/>Ohjaussovellus"]
    GLM["GLM-adapteri"]

    SRC --> ROUTER --> OUT -->|AES/EBU| SAM

    UI -.-> CTRL
    CTRL -.->|Tulonvalinta| ROUTER
    CTRL -.-> GLM
    GLM -.->|Monitorien ohjaus| SAM

```

*GEVOLin digitaalinen audiopolku (yhtenäiset nuolet) ja siitä erillinen ohjauspolku (katkoviivanuolet). Audiosignaali kulkee laitteistotasolla sovelluksen vastatessa järjestelmän ohjauksesta.*

## Älykästä ohjausta, yksinkertaista käyttöä

Päivittäisessä käytössä käyttäjän ei normaalisti tarvitse valita äänilähdettä lainkaan. **Riittää, että hän alkaa käyttää sitä laitetta, jonka äänen haluaa kuulla, olipa kyseessä televisio, ulkoinen soitin (Blu-ray/CD) tai GEVOLin sisäinen striimeri.** GEVOL tunnistaa aktiiviset äänilähteet ja valitsee niistä automaattisesti korkeimman prioriteetin omaavan lähteen. Kun kyseinen lähde lakkaa olemasta aktiivinen, järjestelmä siirtyy seuraavaan aktiiviseen lähteeseen. Käyttäjä voi tarvittaessa muuttaa lähteiden prioriteettijärjestystä tai valita lähteen manuaalisesti.

Vastaanottimen lukittuminen digitaaliseen audiosignaaliin ei vielä kerro, onko äänilähteessä käynnissä varsinainen audiotoisto. Lähde voi lähettää kelvollista S/PDIF-signaalia myös silloin, kun toisto ei ole käynnissä. Tästä syystä GEVOL tarkkailee vastaanottimen dekoodatun audiodatasignaalin tilanvaihdoksia ja käyttää niiden aktiivisuutta osana päättelyä siitä, onko tulossa kuunneltavaa. Tämä ratkaisu mahdollistaa automaattisen lähteenvalinnan myös silloin, kun kyseinen äänilähde ei lopeta digitaalisen signaalin lähettämistä.

Samanlainen ajattelutapa koskee myös virranhallintaa. Kun aktiivista äänilähdettä ei enää ole, digitaalinen ulostulosignaali voidaan deaktivoida. Näin monitoreille ei jää jatkuvasti digitaalista hiljaisuutta lähettävää tuloa, vaan monitorien oma valmiustilatoiminto (ISS) voi hoitaa virransäästön. Monitorien valmiustilaan siirtymistä ja herättämistä voidaan lisäksi ohjata erikseen GLM:n kautta.

Äänenvoimakkuuden asetus näkyy etupaneelissa asteikolla 0–99, joka vastaa vaimennusta välillä −99..0 dB yhden desibelin askelin. Näytettävä lukema on järjestelmän voimakkuusasetus, ei mittaus kuuntelupaikan äänenpainetasosta. Olennaista on, että asetuksen voi nähdä ja muuttaa jo ennen toiston käynnistämistä.

Etupaneelin kiertosäätimen lisäksi järjestelmää voi ohjata opetetulla IR-kaukosäätimellä, verkkokäyttöliittymästä tai HTTP-rajapinnan kautta. Striimerin integroinnin myötä myös suoratoistosovelluksesta annetut voimakkuuskomennot noudattavat samaa ohjausmallia. Ohjaustavasta riippumatta tavoitteena on, että järjestelmä tekee saman asian ja että käyttöliittymissä näkyy yhtenäinen tieto sen tilasta.

## Laitteistoarkkitehtuuri

GEVOL V3:n laitteisto perustuu Raspberry Pi 3B+ -alustaan, itse suunniteltuun pääpiirilevyyn sekä erilliseen etupaneelin piirilevyyn. Raspberry Pi:n valintaa puolsivat Linuxin tarjoamat valmiit verkko- ja USB-toiminnot sekä tarvittavat oheislaiteväylät. Ne tekevät mahdolliseksi sekä ulkoisten järjestelmien integroinnin että oman striimerin ajamisen samalla alustalla ilman erillistä mikro-ohjainpohjaista verkkoratkaisua.

Pääpiirilevyllä sijaitsevat AK4113:n ympärille rakennetut digitaalisen audion vastaanotto- ja reitityspiirit, tulot, lähtöasteet sekä virransyötön elektroniikka. Monitorit voidaan kytkeä suoraan AES/EBU-liitännän kautta, jolloin signaaliketjussa ei tarvita erillistä ulkoista impedanssisovitusmuuntajaa. Piirilevyyn on integroitu lisäksi S/PDIF-lähtö ja varaus sisäisen striimerin tulokytkentää varten.

Molemmat digitaaliset audiolähdöt, AES/EBU ja S/PDIF, on toteutettu galvaanisesti erotettuina. Näin ehkäistään audioliitäntöjen kautta muodostuvia maasilmukoita ja vähennetään laitteiden välisten maapotentiaalierojen aiheuttamia häiriöitä.

Etupaneelin erottamisella omalle piirilevylleen saatiin elektroniikan mekaanisesta integroinnista selkeämpi. Näyttö, kiertosäädin, painikkeet, IR-vastaanotin ja merkkivalot ovat paikallisesti etupaneelissa, ja piirilevyt yhdistetään yhdellä lattakaapelilla. Tämä on tehnyt laitteesta helpommin koottavan ja mahdollistanut sen, että etupaneelin fyysistä toteutusta voi kehittää pääpiirilevystä erillään.

<p align="center">
  <img src="../assets/photos/v3/gevol-v3-final-assembly-inside.jpg" width="800">
  <br/>
  <em>GEVOL V3:n sisäinen rakenne, jossa pääpiirilevy ja erillinen etupaneelin piirilevy on sovitettu alumiinikoteloon.</em>
</p>

Piirilevyt on suunniteltu EasyEDA:lla ja valmistettu JLCPCB:llä. Valmiiseen alumiinikoteloon suunnitellut omat koneistetut etu- ja takapaneelit määrittelevät puolestaan piirilevyjen ja liittimien fyysisen sijoittelun. Laitteisto ei siis ole vain kokoelma yhteen kytkettyjä moduuleita, vaan elektroniikka ja mekaniikka on sovitettu toisiinsa.

Nykyisen laitteiston keskeiset ominaisuudet:

| Ominaisuus | Toteutus |
| --- | --- |
| Tuettu laitealusta | Raspberry Pi 3B+ |
| Ulkoiset digitaalitulot | 2 × koaksiaalinen S/PDIF, 1 × optinen S/PDIF |
| Sisäinen digitaalitulo | S/PDIF, varattu striimerille |
| Digitaaliset ulostulot | AES/EBU ja S/PDIF |
| Audioformaatti | PCM, enintään 24 bit / 192 kHz |
| Validoidut näytteenottotaajuudet | 44,1 / 48 / 88,2 / 96 / 176,4 / 192 kHz |
| Monitorien ohjaus | Genelec GLM USB -adapteri |
| Paikallinen käyttöliittymä | Graafinen TFT-näyttö, kiertosäädin, painikkeet ja IR |
| Sisäinen striimeri | Volumio 3, HiFiBerry Digi2 Pro |

## Ohjelmistoarkkitehtuuri

GEVOLin ohjelmistoarkkitehtuurissa keskeisin raja ei kulje käyttöliittymän ja muun sovelluksen välillä, vaan järjestelmän toimintaa ohjaavien sääntöjen (*policy*) ja niiden toteuttamiseen tarvittavien mekanismien (*mechanism*) välillä. Ajatuksena on, että laitteiston tai käyttöliittymän vaihtuminen ei itsessään muuta järjestelmän tapaa toimia.

Sovellusydin omistaa järjestelmän ajonaikaisen tilan. Näitä tilatietoja ovat esimerkiksi valittu lähde, automaattisen tulonvalinnan tila, tulojen aktiivisuus sekä äänenvoimakkuuden ja mykistyksen asetukset. Muut komponentit eivät tee näihin itsenäisesti muutoksia, vaan järjestelmän tapahtumat käsitellään keskitetysti yhden ohjaussilmukan kautta.

Tapahtumien tarkoitus on välittää joko havainnosta syntyvää tietoa tai käyttäjän tekemä toimintapyyntö. Esimerkiksi tieto siitä, että jossakin digitaalitulossa on havaittu toimintaa, ei vielä ole päätös vaihtaa kyseiseen tuloon. Ohjaussilmukka käyttää ajantasaista tietoa tuloista ja niiden prioriteeteista arvioidakseen, mikä lähde pitäisi valita. Vasta tämän jälkeen se pyytää laiteajuria toteuttamaan valinnan fyysisessä laitteistossa.

Tämän työnjaon ansiosta automaattisen tulonvalinnan säännöt voidaan määritellä ja testata ilman varsinaista digitaalisen audion vastaanotinpiiriä. Vastaavasti vastaanotinpiirin tilalle voidaan myöhemmin ottaa toinen toteutus ilman, että tulonvalinnan sääntöjä tarvitsee toteuttaa uudelleen.

Myös käyttöliittymät noudattavat samaa periaatetta. Etupaneeli muodostaa kiertosäätimen liikkeestä toimintapyynnön, mutta varsinainen äänenvoimakkuus ja sitä koskevat säännöt ovat sovellusytimen vastuulla. Saatuaan tiedon järjestelmän päivittyneestä tilasta etupaneeli voi näyttää uuden voimakkuuslukeman haluamallaan tavalla. Verkkokäyttöliittymä hyödyntää samaa tilaa omassa esitystavassaan.

```mermaid
flowchart TB
    UI["Etupaneeli ja HTTP-rajapinta"]
    SVC["Palvelut<br/>IR, S/PDIF ja muut havainnot"]
    EQ["Tapahtumajono"]
    CORE["Sovellusydin<br/>Keskitetty ohjaussilmukka,<br/>ajonaikainen tila ja toimintalogiikka"]
    DRV["Laiteajurit ja alustakohtaiset toteutukset"]
    HW["Fyysinen laitteisto"]

    UI -->|Toimintapyynnöt| EQ
    SVC -->|Havainnot ja tapahtumat| EQ
    EQ --> CORE
    CORE -->|Tilapäivitykset| UI
    CORE -->|Palvelujen ajoitus ja ohjaus| SVC
    CORE -->|Laitteiden ohjaus rajapintojen kautta| DRV
    SVC -->|Laitteiston tilakyselyt| DRV
    DRV <--> HW
```

*Ohjelmistoarkkitehtuurin periaatteellinen rakenne. Sovellusydin vastaa järjestelmän tilasta ja toiminnasta, kun taas palvelut, käyttöliittymät ja laiteajurit vastaavat omista rajatuista tehtävistään.*

Ohjelmistossa myös toistuvien palvelutehtävien ajoitusta on keskitetty. Linuxin käyttäjätilassa ajettavalta sovellukselta ei vaadita mikrosekuntitason vasteaikoja, sillä digitaalisen audiosignaalin välittäminen tapahtuu sovelluksesta riippumatta. Sen sijaan olennaista on, että tapahtumat käsitellään johdonmukaisesti ja että tilamuutosten keskinäinen järjestys on ymmärrettävissä.

Tällainen rakenne helpottaa koko järjestelmän toiminnan hahmottamista. Sen sijaan, että mahdollisia ongelmia jouduttaisiin etsimään rinnakkaisten säikeiden tai käyttöliittymien välisistä riippuvuussuhteista, voidaan ensisijaisesti tarkastella, millaisia tapahtumia järjestelmään saapuu ja mitä tilamuutoksia ne aiheuttavat.

## Suunniteltu kestämään

Sulautettujen järjestelmien kehittämisessä on ollut jo pitkään yhtenä tavoitteenani mahdollisimman suuri riippumattomuus varsinaisesta kohdelaitteistosta. Jos sovelluksen toimintalogiikkaa voidaan kehittää ja testata tavallisella pöytätietokoneella, jokaista ohjelmistomuutosta varten ei tarvitse käyttää fyysistä laitetta, kääntää ohjelmistoa kohdelaitteella tai siirtää uutta ohjelmistoversiota sinne.

GEVOLin uudistetussa ohjelmistossa laitteistokohtaiset toteutukset valitaan sovellusta muodostettaessa. Sovellusytimen ja palveluiden käyttämät rajapinnat säilyvät samoina riippumatta siitä, onko niiden takana oikea laite vai simuloitu toteutus. Omassa kehitysympäristössäni sovellusta voidaan ajaa Windowsissa tai Linuxissa. TFT-näyttö voidaan esimerkiksi korvata SDL-pohjaisella näytöllä ja digitaalitulojen tilamuutokset simuloidulla vastaanotinpiirillä. Itse sovelluslogiikka ja tapahtumien käsittely ovat samoja kuin kohdelaitteella.

Host-simulointi ei kuitenkaan korvaa todellisella laitteistolla tehtävää validointia. Esimerkiksi sähköisiä ominaisuuksia, fyysisten väylien ajoitusta ja kaikkia ulkoisten laitteiden yhteistoimintaan liittyviä tilanteita ei voida todentaa simuloidussa ympäristössä. Arkkitehtuurin ansiosta järjestelmän varsinainen sovelluslogiikka voidaan kuitenkin kehittää ja testata kokonaisuudessaan ilman fyysistä kohdelaitteistoa.

Kehitystyötä on nopeutettu myös virtualisoiduilla ristiinkäännösympäristöillä. Niissä ohjelmisto voidaan kääntää tehokkaalla tietokoneella eri kohdealustoille ja testata varsinainen laitetoteutus sen jälkeen. Seuraava luonteva askel on täydentää host-ympäristöä automaattisilla järjestelmätason testeillä, joiden avulla järjestelmän toimintalogiikkaa ja rajapintoja voidaan testata toistettavasti. 

Tulevaisuuden laitteistovalinnat eivät näin ole enää yhtä vahvasti sidoksissa yksittäisiin komponentteihin. Esimerkiksi natiivilla S/PDIF-lähdöllä varustetun laitealustan käyttäminen voisi tehdä erillisen audio-HATin tarpeettomaksi. Tällaista ratkaisua olen jo evaluoinut Libre Computer AML-S905X-CC (Le Potato) -kortilla, mutta sen integrointi järjestelmään ja validointi ovat vielä tekemättä. Vaihtoehto on kiinnostava myös laitteen komponenttikustannusten näkökulmasta, sillä pelkän HiFiBerry Digi2 Pro -kortin hinnalla voi hankkia kokonaisen SBC-alustan. Uudempien ja suorituskykyisempien Raspberry Pi -mallien käyttäminen ei myöskään välttämättä ole perusteltua GEVOLin varsin maltilliset laskentatehovaatimukset huomioon ottaen.

Toinen kiinnostava mahdollisuus on omalla mikro-ohjaimellaan toimiva etupaneeli, joka välittää toimintapyynnöt sovellukselle ja vastaanottaa siltä järjestelmän tilatiedot. Näin myös etupaneelin teknologiaa ja käyttöliittymää voitaisiin kehittää varsinaisesta laitealustasta riippumatta.

Näiden lisäksi yksi teknisesti kiinnostava kehityssuunta olisi digitaalisen audion vastaanoton, reitityksen ja lähetyksen toteuttaminen FPGA-pohjaisesti. Tämä mahdollistaisi nykyisin erillisellä audiovastaanotinpiirillä toteutettujen toimintojen suunnittelun itse ja vähentäisi riippuvuutta tiettyyn käyttötarkoitukseen valmistetuista erikoispiireistä. Vaikka tällainen ratkaisu ei välttämättä olisi komponenttikustannuksiltaan edullisempi, se tarjoaisi huomattavasti enemmän vapautta laitteiston jatkokehittämiseen sekä mahdollisuuden syventää omaa osaamistani digitaalisen audion ja FPGA-suunnittelun parissa.

Yksi järjestelmän käytettävyyttä edelleen parantava kehityssuunta olisi Bluetooth-kuulokelähdön integroiminen GEVOLiin. Kuulokkeiden yhdistyessä järjestelmä siirtyisi automaattisesti kuulokekuunteluun ja asettaisi monitorit valmiustilaan. Automaattinen äänilähteiden valinta toimisi edelleen normaalisti. Kun kuulokkeet sammutetaan, järjestelmä palaisi normaaliin toimintatilaansa ilman käyttäjän erillisiä toimenpiteitä. **Käyttäjän toiminta siis itsessään ilmaisee, mitä hän haluaa tehdä ja järjestelmän tehtävänä on huolehtia lopusta.**

GEVOLin kehitystyössä olen pyrkinyt pitämään tekniset ratkaisut niin yksinkertaisina kuin järjestelmän vaatimukset sallivat. Pitkäikäisyys syntyy osaltaan siitä, että järjestelmän toiminnan kannalta keskeiset päätökset eivät ole sidoksissa yksittäiseen fyysiseen näyttöön, käyttöliittymään, piirilevyyn tai laitealustaan. Jos jokin niistä vaihtuu, tarkoituksena ei ole aloittaa suunnittelua alusta.

Lopulta GEVOLin onnistumista mitataan kuitenkin sillä, miten se toimii jokapäiväisessä käytössä. Hyvin suunniteltu järjestelmä ei pakota käyttäjää ajattelemaan sen taustalla olevaa teknologiaa, vaan antaa hänen keskittyä siihen, mitä varten järjestelmä on rakennettu.

---

*Tämä kirjoitus perustuu omiin suunnittelukokemuksiini ja projektin tekniseen dokumentaatioon. Kirjoituksen luonnostelussa, editoinnissa ja englanninkielisen version kääntämisessä on hyödynnetty tekoälyä.*