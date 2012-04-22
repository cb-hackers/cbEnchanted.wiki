**This list is currently only in Finnish**

## Tyypit
- Insert
- 64-bittisenä ConvertToInteger
- 64-bittisenä ConvertToType

## Taulukot
- Redim
- ClearArray

## Datalistat
- Read
- Restore

## Matematiikka
Kaikki valmista! :)

## Merkkijonot (teksti)
Kaikki valmista! :)

## Teksti ja tulostus
- LoadFont
  - Lataa tällä hetkellä vain tiedoston nimen perusteella C:/Windows/Fonts/ tai /usr/share/fonts/ kansioista
- DeleteFont
- VerticalText
- Print
  - Tulostaa konsoliin. Ei luultavasti tulla toteuttamaan koskaan samalla tavalla kuin toimii CB:ssä.
- Write
  - Tulostaa konsoliin. Ei luultavasti tulla toteuttamaan koskaan samalla tavalla kuin toimii CB:ssä.

Lisäksi ääkköset ja muut erikoismerkit saattavat temppuilla.

## Tiedostot
Kaikki valmista! :)

## Muisti
- Kaikki valmista! :)

## Hiiri ja näppäimistö
- CloseInput
- WaitKey()
  - Palauttaa väärän näppäinkoodin tällä hetkellä.
- WaitMouse
- ShowMouse
- SAFEEXIT
  - ESC sammuttaa ohjelman aina DrawScreenissä. Jos ohjelmassa ei ole DrawScreeniä, ei ESC auta.
- Input
- GetKey
- GetMouse

## Järjestelmä ja sekalaiset
- MakeError
  - Toimii vain Windowsin puolella
- SaveProgram
- LoadProgram
- GotoSavedLocation
  - En oikein usko että näitä edellistä kolmea tullaan toteuttamaan pitkään pitkään aikaan.
- Encrypt
- Decrypt
- CallDLL
- Errors
- GetEXEName

## Äänet ja musiikki
Toimii, mutta buginen. Äänten striimaus saattaa kaataa ohjelmaa välillä.

## Videot
Mitään ei ole toteutettu.

## Kuvat:
- SaveImage
- DrawGhostImage
- DefaultMask
- RotateImage
- HotSpot
  - Komento parsitaan oikein, eli se ei kaada ohjelmaa, mutta se ei toimi.
- ImagesOverlap
- ImagesCollide

### Lisäksi on seuraavia ongelmia
- Kuvat saatetaan piirtää ehkä pikselin vääriin koordinaatteihin.
- Animoitujen kuvien maskaus ei toimi.
- Kuvat saatetaan leikata väärin, ainakin animoiduissa kuvissa on todettu tätä ongelmaa.

## Objektit
- MirrorObject
- ObjectLife
- ObjectPickable pikselintarkasti
- PixelPick
- ObjectsOverlap
- StopObject

Lisäksi objektin piirrossa voi olla yhden pikselin heittoa johonkin suuntaan.

## Kamera
- CameraFollow
- CameraPick

## Kartta
Kaikki valmista! :)

## Efektit
Kaikki valmista! :)