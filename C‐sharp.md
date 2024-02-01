# C#
C# on C-kielten perheeseen kuuluva käännettävä ohjelmointikieli. Se on rakennettuu alunperin Microsoftin ekosysyteemiä ajatellen. Alkuperäisenä ajatuksena on ollu luoda perus C-kieltä joustavampi, mutta C++-kieltä yksinkertaisempi ohjelmointikieli kaupallishallinnollisten sovellusten rakantamiseen. Nykyisin kielellä voi tehdä myös pelejä. 

Kielellä voi luoda konsolisovelluksia (console application) ja graafisisen käyttöliittymän omaavia ohjelmia. Windows-ekosysteemissä käytetään kahta eri työvälinettä Windows Forms perinteisiin toimistosovelluksiin Windows-alustalle ja Windows Presentation Foundation (WPF).

C# on oliokieli (Object Oriented Programming, OOP) Siinä kaikki ohjelmointi tehdään luokkien (class) avulla. Ne ovat myöhemmin muodostettavien olioiden malleja. Olioilla on ominaisuuksia (property) ja metodeja (method). Esim. voimme määritellä luokan ihmiselle ja määritellä, että hänellä on ominaisuuksia, kuten:

* ikä
* pituus
* paino
* silmien väri
Terminologisesti luokassa ominaisuuksia kutsutaan kentiksi (field) ja vasta luokasta johdetussa (instantiated) oliossa niitä kutsutaan ominaisuuksiksi. Luokaan voidaan myös määritellä funktioita, joita olio-ohjelmoinnissa kutsutaan metodeiksi (method). Metodien avulla olio tekee jotain: suorittaa laskutoimituksen, tallentaa tietoja tiedostoon tms.

Kun luokkaan tai ylipäänsä C#-ohjelmaan määritellään ominaisuuksia ne ovat muuttujia (variable). Käännettävissä ohjelmointikielissä muuttujien tietotyyppi on määriteltävä (type definition) ennen kuin muuttujalle annetaan arvo. Useimmissa tulkkikielissä tyyppi määräytyy silloin, kun muuttujalle annetaan arvo (set value).

## Yksinkertaiset tietotyypit
|Englanti|Suomi|Käyttötarkoitus
|---|---|---|
|int |kokonaisluku 32 bittiä, mukana etumerkki|Numerot ilman desimaaliosaa, esim. 5,|
long | kokonaisluku 64 bittiä, mukana etumerkki | 894558945748762689234
char | kirjain | Yksittäinen merkki, esim. "k", huomaa kirjoitusasun lainausmerkit
string | merkkijono | Useammasta kirjaimesta koostuva teksti, esim. "Mika" voidaan myös käyttää puolilainausmerkkejä tarvittaessa, esim 'Mika "Kyylä" Vainio' suositeltavaa on kuitenkin käyttää täysiä lainausmerkkejä "Mika's favourite language is Python"
bool | totuusarvo | Boolen algebran totuusarvot true (tosi) ja false (epätosi)
decimal | desimaaliluku | suuri numeerinen tarkkuus max 29 numeroa
float | perustarkkuuden liukuluku | tarkkuus max 9 numeroa
double | kaksoistarkkuuden liukuluku | tarkkuus max 17 numeroa

> 💡 Kokonaislukuja on useita. Jos haluaa pelkästään positiivisia lukuja voi lisätä tietotyypin eteen u-kirjaimen (unsigned, etumerkitön). Tämän eteen voi vielä lisätä n-kirjaimen (native), jolloin saadaan käyttöjärjestelmän maksimi.

Täydellinen dokumentaatio löytyy: https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/value-types

## Rakenteelliset tietotyypit
Yksinkertaisia tietotyyppejä käytettäessä muuttujaan saattoi tallentaa yhden arvon kerrallaan. Usein kuitenkin haluttaisiin sijoittaa muuttujaan useampia arvoja. Tällöin puhutaan rakenteellisista tietotyypeistä (structured data type). Tärkein rakenteellinen tietotyyppi on olio. Niiden lisäksi **vektorit** (array) mahdollistavat useamman arvon tallentamisen samaan muuttujaan. Toisin kuin useimmissa tulkkia käyttävissä kielissä, vektorin kaikkien **alkioiden ** (element) on oltava samaa tietotyyppiä. C# on erittäin vahvasti oliokieli, jossa vektorit luodaan samalla new-komennolla kuin oliotkin.

![1](https://github.com/HasanbasriUysal/CsharpHarjoitukset/assets/122529625/f911cb1e-5511-4a6c-ad1e-c242781a8609)

Edellisessä esimerkissä käytettiin kahta yksiulotteista vektoria. Vektorissa voi olla useampia ulottuvuuksia. 2-ulotteinen (2 dimensional, 2D) vektori muodostaa **taulukon.** 
 Seuraavassa esimerkissä on esimerkki kahden rivin (row) ja kolmen sarakkeen (column) taulukosta (table).

![2](https://github.com/HasanbasriUysal/CsharpHarjoitukset/assets/122529625/1e75594b-cc19-42b7-a1c8-3aee266fa845)

Huomaa, että vektorien indeksit alkavat aina 0:sta. Ensimmäinen rivi on siis rivi 0.

Kääntäjästä johtuen vektoreiden koko määritellään etukäteen, jotta tiedetään kuinka paljon muistia vektoria varten pitää varata. Joskus halutaan käyttää muissa kielissä suosittuja **listoja ** (list). Listat vaativat lisäkirjaston lataamisen ohjelman alkuun: using System.Collections.Generic;. Tämä kirjasto tulee yleensä sovelluksen runkoon automaattisesti Visual Studiota käytettäessä. Kirjasto mahdollistaa yleisempien rakenteellisten tietotyyppien muodostamisen.

Listaa käytettäessä voi määritellä listan jäsenten määrän tai antaa sen määräytyä tarpeen mukaan. Jos jäsenten määrän asettaa alun perin liian pieneksi, kääntäjä osaa kuitenkin kasvattaa listan kokoa automaattisesti. Listaan voidaan lisätä ja siitä poistaa jäseniä List-luokan metodien avulla:
![3](https://github.com/HasanbasriUysal/CsharpHarjoitukset/assets/122529625/3cd1b3a2-0a4a-4048-b082-706d6707432d)

Toinen merkittävä perinteinen tietorakenne (data structure) on **pino ** (stack). Sen ideana on se, että viimeksi pinoon lisätty arvo saadaan sieltä ensimmäisenä ulos. Tämä on ns. LIFO-rakenne (Last In, First Out). Seuraavassa esimerkissä rakennetaan pino:

![4](https://github.com/HasanbasriUysal/CsharpHarjoitukset/assets/122529625/cb0184a0-527d-465d-974a-706d7533a35b)

Silloin, kun halutaan säilyttää alkuperäinen järjestys, käytetään **jonoa ** (queue), joka puolestaan on FIFO-rakenne (First In, First Out).

![5](https://github.com/HasanbasriUysal/CsharpHarjoitukset/assets/122529625/30c8a950-f8ed-47ea-a578-9c7302852fd8)

**Avain-arvo-parit** (key-value pair) eli **sanakirjat ** (dictionary) ovat tärkeä osa sovelluskehitystä. Seuraavassa esimerkissä on sanakirja, joka yhdistää kokonaisluvun sitä vastaavaan arvioon mielipiteestä:

![6](https://github.com/HasanbasriUysal/CsharpHarjoitukset/assets/122529625/d97e728c-52db-4057-b254-b35addfa6837)

**Hajautustaulu ** (Hashtable) on toinen ratkaisu sanakirjojen rakentamiseen. Lisäksi käytettävänämme on muitakin rakenteellisia tietotyyppejä, joihin tutustumme tarkemmin myöhemmässä vaiheessa kurssia.

## Luokka

Luokat ovat myös rakenteellisia tietotyyppejä, mutta käsittelemme ne erikseen, koska koko ohjelmointiajattelu C#-ympäristössä perustuu luokkiin ja niiden perusteella luotuihin olioihin. Luokkiin liittyviä metodeja käsitellään erillisellä Wiki-sivulla. Tässä yhteydessä tutustutaan kuitenkin uusien olioiden luonnissa tarvittavaan **olionmuodostimeen ** (constructor), joka on osittain jo tullut esille aiemmissa esimerkeissä.

## Muuttujat

Ohjelmistossa olioiden ominaisuudet ja joissain tilanteissa myös muita tietoja tallennetaan muuttujiin. Yksinkertaisemmissa tulkkeihin perustuvissa ohjelmointikielissä muuttuja luodaan **sijoituslauseessa ** määrittelemällä muuttujan nimi ja antamalla sille arvo. Esimerkiksi **Python** -kielessä muuttuja voitaisiin luoda seuraavasti: _sukunimi = "Keckelberg"_. Muuttujan tietotyyppi määrittyy sille annettavan arvon perusteella. Sitä ei erikseen määritellä ja arvo on pakollinen. Kääntäjää käyttävissä kielissä muuttujan tietotyyppi on erikseen määriteltävä, eikä muuttujalle välttämättä heti anneta arvoa. C#-kielessä muuttuja voidaan ensin **esitellä ** (declare variable) ja antaa sille arvo (assign value) vasta myöhemmin.

![7](https://github.com/HasanbasriUysal/CsharpHarjoitukset/assets/122529625/102f0480-2c41-4c63-a9d1-216d41fdab00)

## Näkyvyys
Muuttujaa voidaan käyttää sen **näkyvyysalueella ** (scope). Näkyvyyttä säädellään pääasiassa ohjelman lohkorakenteen perusteella (variable scope) sekä erilaisten saantimääreiden (access modifier) avulla. Lisäksi käytettävissä ovat nimiavaruudet (name space) joiden avulla muuttujia voidaan suojata tahattomalta ylikirjoittamiselta. Seuraavissa esimerkissä on tärkeimmät lohkomääritykset ja saantimääreet.
