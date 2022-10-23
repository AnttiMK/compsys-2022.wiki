# Suunnitelman Esimerkki pohja: 


Muistetaan, että vielä tässä vaiheessa ei kirjoiteta kirjoita riviäkään koodia! Koodaus alkaa tämän suunnitteluvaiheen jälkeen..
Esimerkkitehtävä on seuraava: 
Tee kassakoneohjelma, jolla voi laskea ostosten kokonaishinnan, tulostaa takaisin annettavan rahan määrän ja tulostaa kassassa olevan rahan määrän. Lisäksi jokainen kassakirjaus tallennetaan kovalevylle, josta on saatava listaus halutulta päivältä.
Kun alamme suunnittelemaan ohjelmaa, meidän on ensin päätettävä, mitä ohjelmalla tehdään. Toisin sanoen kuinka ohjelma ilmentyy ihmiselle - ohjelman käyttäjälle. Tällä kertaa ohjelmamme on suoriuduttava seuraavista toiminnoista:

* Ohjelmassa on oltava jokin valintapaneeli, josta eri toimintoja voidaan suorittaa
* Ostostapahtuma rahanavihtoineen yms pitää pystyä suorittamaan
* Kassan saldo pitäisi saada näkyville tarvittaessa
* Historialistausta tapahtumista tarvitaan kirjanpitoa varten


Okei, nyt päästoon jo hyvään alkuun. Miettitään siis tarkemmin mistä osista ohjelma koostuu.
* Käyttöliittymä
* Ostostapahtuma
* Kassan saldon tulostus
* Historialistaus


Jatketaan prosessia menemällä alemmalle abstraktiotasolle eli tarkennetaan seuraavaksi mitä toimintoja yksittäiset osat sisältävät:
* Käyttöliittymä
   - Tulostetaan näytölle ohjelman käynnistyessä
   - Antaa käyttäjän valita toiminnon ja suorittaa sen

* Ostostapahtuma
   - Ottaa vastaan asiakkaan ostosten hintoja, kunnes kaikki on syötetty
   - Tulostaa ostosten kokonaissumman
   - Jää odottamaan asiakkaan antamaa rahasummaa
   - Tulostaa vaihtorahan määrän
   - Kassan saldon tulostus
   - Tulostaa kassassa olevan rahan määrän
   - Historialistaus
   - Kysyy päivän, jolta listaus halutaan
   - Tulostaa halutun päivän tapahtumat

Nyt suunnitelmastamme voidaan jo hahmottaa kuinka ohjelma toimii käyttäjän kannalta. Seuraavaksi meidän on tarkennettava suunnitelmaa lähemmäs ohjelmointimaailmaa.


Valitaan osa-alue kerrallaan ja tarkastelemme, mitä siinä tapahtuu taas alemmala abstraktiotasolla.

* Ostostapahtuma
   - Ottaa vastaan asiakkaan ostosten hintoja, kunnes kaikki on syötetty
   - Tulosta monitorille: "Syötä hinta:"
   - Odota kunnes hinta syötetään
   - Laske hinta yhteensä
   - Tulosta kokonaishinta kun hintojen syöttäminen loppuu

Tässä vaiheessa huomaamme, että meidän pitää toistaa samaa toimintoa, kunnes kaikki hinnat on syötetty. Täydennetäänpä hieman suunnitelmaa:

* Ostostapahtuma
   * Suorita, kunnes viimeinen hinta on syötetty
        - Tulosta näytölle "Syötä hinta:"
        - Odota kunnes hinta syötetään
        - Laske hinta yhteensä
   * Tulosta: "Yhteensä: "
   * Tulosta: "Annettu raha:"
        - Odota kunnes raha syötetään
        - Laske takaisin annettava raha
        - Tulosta "Takaisin:"
    * Palaa käyttöliittymään


Vaikka suunnitelmamme onkin tarkentunut, voidaan siihen lisätä vielä detaljeja:


* Ostostapahtuma
    * Kunnes viimeinen hinta on syötetty
         - Tulosta monitorille: "Syötä hinta:"
         - Odota kunnes hinta syötetään
         - Tallenna hinta
         - Selvitä päivämäärä
         - Avaa tiedosto ppkkvv.txt
         - Tulosta hinta tiedoston loppuun
         - Sulje tiedosto
         - Lisää hinta muuttujaan yhteensä
     * Tulosta: "Yhteensä: "
     * Tulosta: "Annettu raha:"
         - Odota kunnes raha syötetään
         - Laske takaisin annettava raha
         - Tulosta "Takaisin:"
     * Palaa käyttöliittymään

Tarkentamista voidaan jatkaa kunnes saadaan aikaiseksi niin tarkka suunnitelma, että siinä on jo omin sanoin kerrottuna algoritmi osa-alueen toteuttamiseksi pseudo-koodilla!

Kun koko ohjelma on näin abstraktiona kasassa, iso osa ohjelmistoprojektia on jo valmiina ja voidaan lähteä toteuttamaan ohjelmaa valitulla ohjelmointikielellä.

![jtkj-course_project_example_plan](https://user-images.githubusercontent.com/73113013/197399247-7743b502-e04a-4347-93aa-3c11e8baa5e1.png)
