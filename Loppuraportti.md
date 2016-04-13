#Loppuraportti

##Lopputulos ja asentaminen

Tein Windows-ohjelmoinnin harjoitustyöksi leivontareseptikirja oman harrastukseni tueksi. Reseptikirjan pääominaisuuksia on reseptien selaaminen, lisääminen, muokkaaminen ja poistaminen. Ohjelman asentaminen tapahtuu ClickOnce asennuspaketilla, joka löytyy täältä \\ghost.labranet.jamk.fi\temp\Install\H8404\Reseptikirja2. Asennuksessa ei tarvitse huomioida mitään ihmeellistä, kunhan vain painaa OK ja antaa luvan alennukselle. Asennuspaketti kansiosta löytyy myös recipeXML.xml tiedosto, jos haluaa ohjelmalle testidataa. Tämän tiedoston voi kopioida ja laittaa kansioon, johon reseptikirja-ohjelma on asennettu.

##Toteutetut ja toteuttamatta jääneet ominaisuudet

###Toteutetut ominaisuudet
* Reseptien selailu
* Reseptin katselu
* Reseptin lisääminen
* Reseptin muokkaaminen
* Reseptin poistaminen
* Reseptien hakeminen

###Toteuttamatta jääneet ominaisuudet
* Kuvien tallentaminen
* Kirjautuminen reseptejä lisättäeksi

###Alkuperäsestä suunnitelmasta poikkeavat ominaisuudet
* Kategoria haku

##Käyttöohjeet

![Paaikkuna](http://student.labranet.jamk.fi/~H8404/images/paaikkuna.png)

Reseptikirjan pääsivu näyttää tältä. Tällä sivulla näkyy kaikki tallennetut reseptit ja näistä resepteistä voi hakea tietyn reseptin HAE napin avulla. ComboBox:ista voi valita minkä kategorian reseptit näytetään. Reseptien suodatuksen jälkeen kaikki reseptit saa näkymään painamalla NÄYTÄ KAIKKI RESEPTIT nappia. Klikkaamalla reseptin nimeä ohjelma avaa sivun, missä näkyy reseptin tarkemmat tiedot.

![naytaikkuna](http://student.labranet.jamk.fi/~H8404/images/naytaikkuna.png)

Tällä sivulla näkyy reseptin lisäksi MUOKKAA ja POISTA napit, joiden avulla reseptiä voi muokata tai sen voi poistaa.

![lisaa](http://student.labranet.jamk.fi/~H8404/images/lisaaikkuna.png)
![lisaa2](http://student.labranet.jamk.fi/~H8404/images/lisaaikkuna2.png)

Reseptin lisääminen puolestaan näyttää tältä. Ainesosien ja reseptin vaiheiden lisääminen tapahtuu LISÄÄ painikeen avulla, joka lisää aineen/vaiheen listaan. Tämä lista näkyy alapuolella. Koko resepti tallentuu vasta TALLENNA RESEPTI napin painalluksen jälkeen. Tällä samalla sivulla tapahtuu myös reseptin muokkaaminen, jos painat MUOKKAA RESEPTIÄ nappia reseptin katselu sivulla.

##Jatkokehitys

Tulen lisäämään ohjelmaan tulevaisuudessa valokuvaominaisuuden eli käyttäjä voi ladata omalta tietokoneelta kuvan, joka tallennetaan reseptin yhteyteen. Reseptikirjan lisää/muokkaa ominaisuutta tulen myös vielä jatko kehittämään paremmaksi. Ohjelman kaikki huomatut bugit olen korjannut.

##Toteutus ja oppiminen

Ohjelman toteuttaminen sujui varsin vaivattomasti, lukuun ottamatta muutamia ongelma kohtia. Ongelmia oli esimerkiksi reseptin ainesosien tallentamisessa, sekä tietyn reseptin etsimisessä. Työn toteutukseen kului aikaa yhteensä noin 30h. Tästä luvusta en kuitenkaan ole varma, sillä unohdin ottaa tunnit ylös.
Ohjelmaa tehdessä oppi hyvin XML-tiedoston käsittelyä C#:lla. Kokeilin ohjelmaa tehdessä muutamia erilaisia tapoja käsitellä XML-tiedostoa, kuten XmlDataProvider:ia, LINQ:ta ja XmlDocument luokan käyttöä. Ohjelma käyttääkin tällä hetkellä, sekä XmlDocument luokkaa kuin XDocument luokkaakin. Ohjelmassa olisi voinut harjoitella BL-luokan käyttöä, sillä tällä hetkellä toteutus on täysin code behindissa. XML-tiedostosta olisi voinut tehdä myös resepti luokan, jonka avulla xml tiedoston käsittely olisi hoidettu. Kaiken kaikkiaan olen ihan tyytyväinen työhön. Työ olisi voinut kuitenkin sisältää enemmän toiminnollisuutta. Antaisin itselleni pisteitä 15/30.
