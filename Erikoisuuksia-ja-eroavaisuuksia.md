**Note:** Because cbEnchanted is currently only used with Finnish programmers, this page will be only in Finnish. Should you need to have this list in English, please contact me, VesQ. Contact information is found on my [GitHub account page](https://github.com/VesQ)

## cbEnchantedin erikoisuuksia, miten cbE eroaa wanhasta CB:stä
- Tuetut ääniformaatit / äänitiedostojen tiedostopäätteet ovat [Allegron manuaalin mukaan](http://liballeg.org/a5docs/5.0.6/acodec.html#al_init_acodec_addon) **.wav**, **.flac**, **.ogg**, **.it**, **.mod** ja **.xm**.
- Tuetut kuvien tiedostomuodot ovat (ainakin) **BMP**, **PCX**, **TGA**, **JPEG** ja **PNG**. [Lisätietoja Allegron manuaalista](http://liballeg.org/a5docs/5.0.6/image.html#al_init_image_addon).
- cbE käyttää UTF-8 merkistöä sisäisesti, joten ääkköset (ja mitkä tahansa merkit jotka eivät kuulu ASCII-arvoltaan välille 0-127) saattavat näin ollen toimia tiedostokomentojen kanssa vielä tällä hetkellä epäjohdonmukaisesti. Tekstin piirto pitäisi onnistua moitteettomasti, kunhan valitsemassasi fontissa on tuki kyseisille merkeille.
- ESC sulkee ohjelman SafeExitin ollessa päällä vain, kun päästään DrawScreen kutsuun. Muulloin ohjelman voi pakottaa sulkeutumaan painamalla konsoli-ikkunassa *Ctrl + C* näppäinyhdistelmää.
- PutPixel ja PutPixel2 toimivat tismalleen samalla tavalla. Jos puskuria ei ole lukittu, ovat nämä operaatiot *tuskallisen hitaita*.
- Print ja Write tulostavat konsoliin, eivät ohjelman ruudulle. Tämä on tarkoituksellista.
- Värit, jotka ylittävät raja-arvot 0...255 tai PutPixel/GetPixel käyttämät kokonaislukuarvot, eivät toimi samalla tavalla kuin CB:n värit toimivat.
- Objekteja ladattaessa pyöritysarvoparametria ei käytetä. Tämä johtuu siitä, että kuvat ladataan vain kerran ja nykyinen objektin kulma vain annetaan näytönohjaimelle piirrettäessä. Eli objekteja voi pyörittää mielivaltaisen tarkasti aina.
- Virheilmoitukset ovat tarkkoja ja antavat suurilta osin mahdollisuuden yrittää ohittaa virheen. Ei siis enää "Memory Access Violation" -virheitä, vaan tarkkoja kuvauksia siitä että mikä funktio kaatui ja miksi. Jos cbE:ssä ei ole vielä tehty johonkin ominaisuuteen virheentarkistusta, kaatunee ohjelma suorilta käsin ilman virheilmoitusta tai eteen saattaa myös tulla mystinen, (Windows-buildien tapauksessa) MSVC:n oma virheilmoitus. Debug-moodissa ajaminen voi kertoa tarkempaa tietoa.
  - Edelliseen liittyen: Taulukoiden ja kuvien yli- tai aliluku/-kirjoitus kaataa ohjelman hyvin herkästi, usein ilman virheilmoitusta. Ne ovat ensimmäisiä tarkastelun kohteita jos ohjelmasi kaatuu äkkinäisesti.
- SCREEN ei tuhoa ladattua mediaa.

## Tunnettuja bugeja ja tekemättömiä ominaisuuksia
Tekemättömät ominaisuukset on kasattu listaan tänne wikiin, ne löytyvät sivulta [Not yet implemented](https://github.com/VesQ/cbEnchanted/wiki/Not-yet-implemented).

Tunnetut bugit viimeisimmässä julkaisussa **(abc6d)** löytyvät [täältä GitHubista](https://github.com/VesQ/cbEnchanted/issues)
