#Loppuraportti

##Lopputulos ja asentaminen

Tein Windows-ohjelmoinnin harjoitustyöksi leivontareseptikirja oman harrastukseni tueksi. Reseptikirjan pääominaisuuksia on reseptien selaaminen, lisääminen, muokkaaminen ja poistaminen. Ohjelman asentaminen tapahtuu ClickOnce asennuspaketilla, joka löytyy täältä \\ghost.labranet.jamk.fi\temp\Install\H8404\Reseptikirja2. Asennuksessa ei tarvitse huomioida mitään ihmeellistä, kunhan vain painelaa OK ja antaa luvan aennukselle. Asennuspaketti kansiosta löytyy myös recipeXML.xml teidosto, jos haluaa ohjelmalle testidataa. Tämän tiedoston voi kopioida ja laittaa kansioon, johon reseptikirja-ohjelma on asennettu.

##Käyttöohjeet

![Paaikkuna](http://student.labranet.jamk.fi/~H8404/images/paaikkuna.png)

Reseptikirjan pääsivu näyttää tältä. Tällä sivulla näkyy kaikki tallennetut reseptit ja näistä resepteistä voi hakea tiettyä reseptiä HAE napin avulla. ComboBox:ista voi valita minkä kategorian reseptit näytetään. Reseptien suodatuksen jälkeen kaikki reseptit saa näkymään painamalla NÄYTÄ KAIKKI RESEPTIT nappia. Klikkaamalla reseptin nimeä ohjelma avaa sivun, missä näkyy reseptin tarkemmat tiedot.

![naytaikkuna](http://student.labranet.jamk.fi/~H8404/images/naytaikkuna.png)

Tällä sivulla näkyy reseptin lisäksi MUOKKAA ja POISTA napit, joiden avulla reseptiä voi muokata tai sen voi poistaa.

![lisaa](http://student.labranet.jamk.fi/~H8404/images/lisaaikkuna.png)
![lisaa2](http://student.labranet.jamk.fi/~H8404/images/lisaaikkuna2.png)

Reseptin lisääminen puolestaan näyttää tältä. Ainesosien ja reseptin vaiheiden lisääminen tapahtuu LISÄÄ painikeen avulla, joka lisää aineen/vaiheen listaan, mikä näkyy alapuolella. Koko resepti tallentuu vasta TALLENNA RESEPTI napin painalluksen jälkeen. Tällä samallasivulla tapahtuu myös reseptin muokkaaminen, jos painat MUOKKAA RESEPTIÄ nappia. 

##Jatkokehitys

Tulen lisämään ohjelmaan tulevaisuudessa valokuvaominaisuuden eli käyttäjä voi ladata omalta tietokoneelta kuvan, joka tallennetaan reseptin yhteyteen. Reseptikirjan lisää/muokkaa resepti ominaisuutta voisi myös vielä jatkokehittää paremmaksi.

##Toteutus ja oppiminen

Ohjelman toteuttaminen sujui varsin vaivattomasti, lukuun ottamatta muutamia ongelma kohtia. Ongelmia oli esimerkiksi reseptin ainesosien tallentamisessa, sekä tietyn reseptin etsimisessä. Työn toteutukseen kului aikaa yhteensä noin 30h. Tästä luvusta en kuitenkaan ole varma, sillä unohdin ottaa tunnit ylös.
Ohjelmaa tehdessä oppi hyvin XML-tiedoston kädittelyä C#:lla. Kokeilin ohjelmaa tehdessä muutamia erilaisia tapoja käsitellä XML-tiedostoa, kuten XmlDataProvider:ia, LINQ:ta ja XmlDocument luokkaan käyttöä. Ohjelma käyttääkin tällä hetkellä, sekä XmlDocument luokkaa kuin XDocument luokkaakin. Ohjelmassa olisi voinut harjoitella BL-luokan käyttöä, sillä tällä hetkellä toteutus on täysin code behindissa. XML-tiedostosta olisi voinut tehdä myös resepti luokan, jonka avulla xml tiedoston käsittely olisi hoidettu. Kaikenkaikkiaan olen ihan tyytyväinen työhön. Työ olisi voinnut kuitenkin sisältää enemmän toiminnallisuutta. Antaisin itselleni pisteitä 15/30.