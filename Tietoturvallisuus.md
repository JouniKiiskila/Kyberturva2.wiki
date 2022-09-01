# Tietoturvan määritelmä
Tietoturvan klassiseen määritelmään kuuluu 3 osa-aluetta:
1. Luottamuksellisuus (Confidentality) 
2. Eheys (Integrity)
3. Käytettävyys (Availibility)

Nykyisin ajatellaan, että näiden lisäksi on huolehdittava myös

4. Pääsynvalvonnasta (Access control)
5. Kiistämättömyydestä (Nonrepudiation) 
 
## Luottamuksellisuus (Confidentality)
Tiedot ovat vain niihin oikeutettujen henkilöiden käytössä. -> käyttöoikeuksien hallinta

## Eheys (Integrity)
Tiedot ovat paikkaansa pitäviä ja liittyvät toisiinsa oikealla tavalla.

## Käytettävyys (Availibility)
Tiedot ovat tarvitsijan saatavilla järjellisessä ajassa. Tiedot eivät pääse häviämään tai yhteydet tietovarastoihin eivät katkea liian pitkäksi ajaksi.

## Pääsynvalvonta (Access control)
Ulkopuoliset henkilöt eivät pääse luvatta käyttämään laitteistoja tai tietoverkkoja

## Kiistämättömyys (Nonrepudiation)
Tiedetään kuka tietojärjestelmiä käyttää ja voidaan osoittaa kuka teki muutoksia tietoihin tai katseli niitä. -> lokijärjestelmät ja sähkönen tunnstus el autentkaato (authentcaton).

# Riskien hallinta
Tietoturvallisuuden ylläpito on osa riskenhallntaa. Siihen kuuluu riskien tunnistaminen (etsiminen, assesment), niiden vaikutusten arviointi (mitä vaikuttaa, jos vahinko tapahtuu, evaluation) sekä miten riskeihin reagoidaan. (counter measures).

## Riskikartoitus
Mitä vahinkoja on tapahtunut ja mitä voisi tapahtua. -> realisoituneet riskit ja potentiaaliset riskit sekä tulevaisuus  eli uhkakuvat

## Vaikutusten arviointi
Mitä vahingon tapahtuminen aiheuttaa organisaatiolle. Luokitus apuna:

* Hyväksyttävä riski -> ei vaikutusta toimintaan
* Tavanomainen riski -> haittaa toimintaa, taloudellisia menetyksiä
* Sietämätön riski -> toiminta keskeytyy tai päättyy kokonaan, suuria taloudellisia menetyksiä, kenties konkurssi

Luokitus voi olla moniportainen tai yksinkertaistettu, kuten edellä.

## Riskin realisoitumisen todennäköisyys
Miten usein riski todennäköisesti realisoituu esim.

* Äärimmäisen harvoin 1 pistettä
* Noin viiden vuoden sisällä 2 pistettä
* Vuoden-parin välein 3 pistettä
* Useammin 4 pistettä
 
![Riskienevaluointitaulukko](https://user-images.githubusercontent.com/77729162/187872590-cec1359a-1aa7-4d79-9b15-93efc1182d21.png)

Organisaation ylin johto määrittelee hyväksyttävän riskin rajat eli kuinka yleinen tai vaikutuksiltaan suur riski voidaan hyväksyä.

## Riskehin varautuminen

Riskeihin voi (ainakin ISO standardien mukaan) reagoida ainoastaan 3:lla tavalla.

* Hyväksytään riski, otetaan tietosesti riski, koska vahinko on vaaraton tai äärimmäisen harvinainen.
* **Pienennetään riskiä**, tehdään varatomenptetä, ette vahinkoa sattuisi -> varaudutaan
* Siirretään riski jonkun muun kannettavaksi -> ulkoistaminen tai vastuuvakuutukset

# RASEKO:n tietojärjestelmät

Rasekolla on n. 400 yksittäistä työasemaa, joitakin omia palvelimia sekä pilveen sijoitettuja tietojärjestelmiä. RASEKO:n tietotekniset palvelut ylläpitävät kampusalueen verkkoja. Internet-yhteyksistä vastaa 3 vuoden välein kilpailutettava operaattori.

![Rasekon Tietojärjestelmät](https://user-images.githubusercontent.com/77729162/187894843-ba2d0783-002d-4445-a4f9-f6c9efaeebbd.png)

## Riskikartoitus
Tehtävänäsi on lähteä ryhmäsi kanssa miettimään riskejä: 
* "Mikä tapahtuma voisi vaarantaa tietoturvallisuuden?"
* "Mihin tietoturvallisuuden osa-alueeseen tai -alueisiin se vaikuttaisi?"

Kartoituksen apuvälineenä käytetään miellekarttoja (mind map), jolloin tapahtumien (incident) väliset yhteydet saadaan näkyviin.
