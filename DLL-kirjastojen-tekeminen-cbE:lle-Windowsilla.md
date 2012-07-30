DLL-kirjastojen avulla pääset käsiksi lähes kaikkiin cbE:n sisäisiin rakenteisiin ja ominaisuuksiin muuttamatta cbE:n lähdekoodia, jolloin kirjastosi on helpommin levitettävissä ja yhdisteltävissä muiden kirjastojen kanssa.

Kirjasto koostuu kahdesta osasta: CB:llä koodatusta funktioiden määrittelyistä ja funktioille sisällön tuovasta DLL:stä. Funktioiden määrittely kertoo CB:n kääntäjälle funktioiden olemassaolosta ja montako parametriä funktiolla on sekä sisältää tunnistetiedot joiden avulla cbE tunnistaa funktion olevan pelkkä määrittely eikä tavallinen funktio. DLL:ssä cbE:lle annetaan osoittimet funktioon ja CB:n puoleista määrittelyä vastaavat tunnistetiedot.

## Tunnistus
cbE tunnistaa funktiot kahden muuttujan avulla. CB:n puoleisen funktion määrittelyn on sisällettävä kaksi kokonaislukumuuttujaan sijoitusta. Ensimmäinen kertoo ryhmän ja toinen kertoo funktion oman tunnuksen. Kahden tunnisteen tarkoituksena on estää päällekkäisyydet eri kirjastojen funktioiden kanssa. Ryhmät 0 - 999 on varattu cbE:hen sisällytettäville funktioille/kirjastoille. 

    Function testiFunktio(testiFunktio_parametri1, testiFunktio_parametri2 As String = "oletusarvo")
        testiFunktio_ryhmä = 3531
        testiFunktio_id = 1
    End Function

Yllä oleva funktio on esimerkki määrittelystä. Ensiksi sijoitetaan muuttujaan ryhmän numero ja sen jälkeen funktion numero. Parametrit esitetään tavalliseen tapaan ja oletusarvot myöskin. Funktiossa ei saa olla mitään muuta noiden kahden muuttujaan sijoituksen lisäksi. Muuttujat ja parametrit kannattaa nimetä siten että ei ole vaaraa, että joku nimeää tyypin tai globaalin muuttujan samoin. cbE käyttää omissa funktioissaan, parametreissään, vakioissaan ja muuttujien nimissään cbe-etuliitettä.

## DLL:n koodi
DLL:n on sisällettävä funktio `cbeInitializeLibrary()` joka on määritelty käyttäen määreitä `extern "C"` ja `__declspec(dllexport)`. Sitä kutsutaan kun DLL avataan funktiossa `cbeLoadLibrary()`. `cbeInitializeLibrary()`-funktiolle annetaan parametrina osoitin `CBEnchanted`-luokkaan ja sen oletetaan kutsuvan `CBEnchanted::dllInit()` funktiota joka tekee tiettyjä alustuksia (pitää huolen että tietyt staattiset muuttujat sisältävät oikean arvon). Sen kutsumisen jälkeen voit tehdä muut tarvittavat alustukset ja lisätä funktiosi `CustomFunctionHandler`iin. Osoittimen `CustomFunctionHandler`iin saa funktiolla `CBEnchanted::getCustomFunctionHandler()`. Lisätäksesi funktion sinun pitää tehdä `CustomFunction`. Sinun pitää asettaa sille oikea ryhmän tunnus, funktion tunnus sekä osoitin funktioon ja sitten antaa se `CustomFunctionHandler::addBody()` funktiolle.

Custom funktiot ovat muotoa

    void funktio(CBEnchanted *cb)

niin kuin `cbeInitializeLibrary`kin. Funktion täytyy itse ottaa parametrinsä pinosta ja asettaa palautusarvonsa pinoon. Tämä tapahtuu `CBEnchanted::pushValue()` ja `CBEnchanted::popValue()` funktioiden avulla. Parametrit otetaan pinosta käänteisessä järjestyksessä popValuen avulla eli viimeinen parametri otetaan pois ensimmäisenä. Funktioiden täytyy aina palauttaa jotain eli sinun täytyy aina tyrkätä pinoon yksi arvo vaikka sillä ei olisikaan mitään käyttöä.

## Parametrien poppaus ja Any-luokka
`popValue()` palauttaa `Any`-luokan jäsenen. `Any` luokka voi sisältää minkä tahansa CB:n tietotyypin (int, float, string, (tyyppiosoitin) ). cbE olettaa funktioiden huolehtivan itse, että parametrit muunnetaan sopivaan muotoon ja `Any` voi siis sisältää kokonaisluvun vaikka parametrin tyyppi olisikin merkkijono. Anyn sisältämän tiedon tyypin voi tarkistaa funktiolla `Any::type()`. Funktiot `Any::toInt()`, `Any::toString()`, `Any::toFloat()` jne. muuttavat `Any`n sisältämän tiedon oikeaan muotoon riippumatta `Any`n sisältämästä datasta. Merkkijonon muutos luvuiksi tapahtuu CB:n tyyliin virheilmoituksetta (palauttaa 0, mikäli muunnos ei onnistu). Voit käyttää `Any`n `getInt()`, `getFloat()` ja `getString()` funktioita datan hakemiseen mikäli tiedät datan tyypin (olet tarkistanut sen jo funktion `Any::type()` avulla).

## ISString - implisiittisesti jaetut merkkijonot
cbE käyttää merkkijonojen tallennukseen `ISString` luokkaa. Se käyttää implicit-shared tekniikkaa kopioinnin vähentämiseen. Luokka itsessään ei sisällä mitään funktioita merkkijonon käsittelyyn vaan se toimii lähinnä tiedon tallennuspaikkana. Yleensä merkkijono muutettaan tyyppiin `std::string` ennen sen käsittelyä ja takaisin `ISString`-luokan instanssiksi, kun se sijoitetaan takaisin pinoon. `ISString` sisältää kuitenkin tarvittavat operaattorit merkkijonojen yhdistämiseen ja vertailuun. Suurempi-kuin- ja pienempi-kuin -operaattorit vertailevat merkkijonoja aakkosjärjestyksellä samaan tapaan kuin CB. `ISString` palauttaa kopion sisältämästään merkkijonosta `std::string`-muodossa funktiolla `getStdString()` tai sitten vakioviittauksen siihen `getRef()` funktiolla. Merkkijonon saa myös UTF-8 enkoodattuna `getUtf8Encoded()` funktiolla (saatat tarvita sitä esimerkiksi Allegron merkkijonon piirtofunktioihin). Referenssien taataan olevan valideja niin kauan kuin `ISString` on olemassa.

## Esimerkki DLL:stä:

    void testFunction(CBEnchanted *cb) {
        ISString secondParameter = cb->popValue().toString(); //Haetaan pinosta parametrit
        int32_t firstParameter = cb->popValue().toInt();
        
        printf(secondParameter.getRef().c_str()); //Tulostattaan komentoriville toinen parametri
        cb->pushValue(firstParameter + 10); //Lisätään ensimmäiseen parametriin 10 ja palautettaan se.
    }

    //Funktio jota cbE kutsuu kun se lataa dll:n.
    extern "C" __declspec(dllexport) void cbeInitializeLibrary(CBEnchanted *cb) {
        cb->dllInit(); //Alustettaan cbE
        CustomFunctionHandler *cfh = cb->getCustomFunctionHandler(); //Haetaan osoitin CustomFunctionHandleriin

        CustomFunction func; //Oma custom funktio
        func.setGroupId(3531); //Ryhmän tunnus
        func.setFuncId(1); //Funktion tunnus
        func.setFuncPtr(&testFunction); //Funktion osoitin
        cfh->addBody(func); //Lisätään funktio CustomFunctionHandleriin
    }

cbE kutsuu joko funktiossa `cbeLoadLibrary()` tai CB-funktiossa `cbeLinkCustomFunction()` funktiota `CustomFunctionHandler::link()` joka yhdistää määrittelyt ja rungot keskenään.


## Kääntäminen
DLL on käännettävä samalla VC:n runtimen versiolla kuin cbE:kin ja on käytettävä runtimen dynaamisesti linkittyvää versiota. Dynaamisen runtimen saa valittua /MD tai debugissa /MDd kääntäjäparametrillä. Tällä hetkellä julkaistu cbE on käännetty VC++2010:lla. Linkkausta varten DLL:llä tarvitsee cbE:n käännöksen kirjastoksi sekä Allegron että Boostin kirjastot (Boostista riittää pelkän headerit). [Allegron valmiiksi käännetyt binäärit on ladattavissa täältä](http://www.allegro.cc/files/). Boostin voi ladata [täältä](http://www.boostpro.com/download/). Koska käytetään DLL C-runtimea niin Allegron kirjastoista on käytettävä "md"-versioita. Tee ympäristömuuttujat ALLEGRO_LIB, ALLEGRO_INCLUDE ja BOOST_INCLUDE. Aseta ALLEGRO_LIB muuttujan arvoksi polku allegron purkukansion lib-kansioon missä on tarvittavat .lib tiedostot ja ALLEGRO_INCLUDEn pitäisi osoittaa "include" kansioon. BOOST_INCLUDEn pitäisi osoittaa kansioon mihin olet asentanut boostin (siellä on kansio boost missä headerit ovat). Tämän jälkeen sinun pitäisi pystyä kääntämään QtCreatorin tai pelkän qmaken avulla cbE. Jos haluat kääntää cbE kirjastoksi DLL:ää varten sinun pitää antaa QMakelle parametrinä "CBE_CONFIG=staticlib" (lainausmerkkeineen). Kääntäessäsi DLL:ääsi sinun täytyy määritellä esikääntäjän muuttuja ALLEGRO_NO_MAGIC_MAIN, muuten saat linkkeri virheitä koskien "_main":a.

Esimerkki DLL-kirjastosta projektitiedostoineen löytyy cbE:n repositorystä tests/cbeDLLTest kansiosta. Siihen liittyvä CB:n lähdekoodi löytyy tiedostosta tests/customfunctiodll.cb.

## Virheiden etsintä
Virheilmoitukset kuten assertion internalStack.empty(), Unsupported operation/cast ja ohjelman edetessä tuleva suuri määrä "INFO: Stack resized" ilmoituksia johtuvat usein CB:n headereiden ja custom funktioiden välisistä eroista. Headeriin on lisätty parametrejä joita ei oteta pinosta pois funktiossa tai funktion lopussa ei tyrkätä pinoon palautusarvoa tai se tyrkätään useaan kertaan.

## Muuta
Valitukset ja kysymykset koskien tätä ohjetta (joka on hieman vielä keskeneräinen) voi esittää cbE:n IRC-kanavalla **#cbe**.