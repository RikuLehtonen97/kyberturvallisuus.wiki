# Tietoturva määritelmä
Tietoturvan klassiseen määritelmään kuuluu 3 osa-aluetta:
1. Luottamuksellisuus[confidentiality)
2. Eheys (Integrity)
3. Käytettävyys [Availability)

Nykyisin ajatellaan, että näiden lisäksi on huolehdittava myös 

4. Pääsynvalvonnasta (access control)
5. Kiistämättömyydestä [Nonrepudiation}

## Luottamuksellisuus
Tiedot ovat vain niihin oikeutettujen henkilöiden käytössä. -> käyttöoikeuksien hallinta

## Eheys
Tiedot ovat paikkaansa pitäviä ja liittyvät toisiinsa oikealla tavalla.

## Käytettävyys
Tiedot ovat tarvitsijan saatavilla järjellisessä ajassa. Tiedot eivät pääse häviämään tai yhteydet tietovarastoihin eivät katkea liian pitkäksi ajaksi.

## Pääsynvalvonta
Ulkopuoliset henkilöt eivät pääse luvatta käyttämään laitteistoja tai tietoverkkoja.

## Kiistämättömyys
Tiedetään kuka tietojärjestelmiä käyttää ja voidaan osoittaa kuka teki muutoksia tietoihin tai katseli niitä.
 ->lokijärjestelmät ja sähköinen tunnistus eli autentikaatio (authentication)

# Riskienhallinta
Tietoturvallisuyuden ylläpito on osa riskien hallintaa. Siihen kuuluu rieskien tunnistaminen (etsiminen), niiden vaikutsten arviointi [mitä vaikuttaa, jos vahinko tapahtuu) sekä miten risheihin reagoidaan

## Riskikartoitus
Mitä vahinkoja on tapahtunut ja mitä voisi tapahtua. -> realisoituneet riskit ja potentiaaliset riskit sekä tulevaisuus eli uhkakuvat.

## Vaikutusten arviointi
Mitä vahingon tapahtuminen aiheuttaa organisaatiolle. Luokitus apuna:

* Hyväksyttävä riski -> ei vaikutusta toimintaan
* Tavanomainen riski -> haittaa toimintaa, taloudellisia menetyksiä
* Sietämätön riski -> toiminta keskeytyy tai päättyy kokonaan, suuria taloudellisia menetyksiä, kenties konkurssi

Luokitus voi olla moniportainen. tai yksinkertaistettu, kuten edellä.

## Riskin realisoitumisen todennäköisyys
Miten usein riski todennäköseisesti realisoituu esim.

* Äärimmäsen harvoin -> 0 pistettä
* N. viiden vuoden sisällä -> 1 piste
* Vuoden-parin välein -> 2 pistettä
* Useammin -> 3 pistettä

![Riskienevaluointitaulukko](https://github.com/RikuLehtonen97/kyberturvallisuus/blob/main/docs/pics/Riskien%20evaluointi%20kaavio.png)

Organisaation ylin johto määrittelee hyväksyttävän riskin rajat eli kuinka yleinen tai vaikutuksiltaan suuri riski voidaan hyväksyä

## Riskeihin varautuminen

Riskeihin voi [ainakin ISO standardien mukaan] reagoida ainoastaan 3:lla tavalla

* Hyväksytään riski,otetaan tietoisesti riski, koska vahinko on vaaraton tai äärimmäisen harvinainen
* Pienennetään riski, tehdään varotoimenpiteitä, ettei vahinko sattuisi -> varaudutaan
* Siirretään riski jonkun muun kannettavaksi -> ulkoistaminen tai vastuuvakuutukset

# RASEKO:n tietojärjestelmät

Rasekolla on n. 400 yksittäistä työasemaa, joitakin omia palvelimia sekä pilveen sijoitettuja tietojärjestelmiä. RASEKO:n tietotekniset palvelut ylläpitävät kampusalueen verkkoja. Internet-yhteyksistä vastaa 3 vuoden välein kilpailutettava operaattori.

![Raseko tietojärjestelmät](https://github.com/RikuLehtonen97/kyberturvallisuus/blob/main/docs/pics/raseko%20tietoj%C3%A4rjestelm%C3%A4t.png)

## Riskikartoitus
Tehtävänäsi on lähteä ryhmäsi kanssa miettimään riskejä: 
* "Mikä tapahtuma voisi vaarantaa tietoturvallisuuden?"
* "Mihin tietoturvallisuuden osa-alueeseen se vaikuttaisi?"

Kartotuksen apuvälineenä käytetään miellekarttoja (mind map), jolloin tapahtumien [incidents) väliset yhteydet saadaan näkyviin.