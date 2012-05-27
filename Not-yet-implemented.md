**This list is currently only in Finnish**

## Datalistat
- Read
- Restore

## Teksti ja tulostus
- LoadFont alleviivauksen kera

## Hiiri ja näppäimistö
- CloseInput
- Input
- GetKey
- GetMouse

## Järjestelmä ja sekalaiset
- SetWindow-komennosta huomioidaan vain ensimmäinen parametri.
- SaveProgram
- LoadProgram
- GotoSavedLocation
  - En oikein usko että näitä edellistä kolmea tullaan toteuttamaan pitkään pitkään aikaan.
- Encrypt
- Decrypt
- Crc32
  - Toimii väärin
- CallDLL
  - Tämä ei tule toimimaan samalla tavalla kuin CB:n vastaava koskaan. cbE:lle tulee olemaan erilainen tapa luoda DLL-tiedostoja.

## Äänet ja musiikki
Toimii, mutta buginen. Äänten striimaus saattaa kaataa ohjelmaa välillä.

## Videot
Mitään ei ole tehty :(

## Kuvat:
- ImagesCollide

## Grafiikka
- PickColor
- ScreenGamma
  - Parsitaan oikein, mutta ei käytetä.
- ScreenDepth()
- GFXModeExists()
- Color ja ClsColor eivät tue viimeisenä parametrina 32-bittistä kokonaislukua, joka määrittelee väriarvon.

## Objektit
- MirrorObject
- ObjectPickable pikselintarkasti
- PixelPick
- ObjectsOverlap pikselintarkasti

Lisäksi objektin piirrossa voi olla yhden pikselin heittoa johonkin suuntaan.

## Kamera
- CameraPick