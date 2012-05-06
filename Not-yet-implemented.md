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
Nyt kun ääkköset pelaavat, merkkijonofunktiot eivät toimi välttämättä oikein. Alla olevassa listassa on funktiot, jotka eivät toimi ASCII-arvon ollessa yli 127:
- Left
- Right
- Mid
- Replace
- InStr
- Upper
- Lower
- Trim
- LSet
- RSet
- Asc
- Len
- Flip
- StrInsert
- StrRemove
- StrMove
- CountWords (toimii luultavasti, mutta varmuudella ei voi sanoa. ASCII > 127 erottimena ei toimi)
- GetWord (toimii luultavasti, mutta varmuudella ei voi sanoa. ASCII > 127 erottimena ei toimi)

## Teksti ja tulostus
- LoadFont
  - Alleviivausta ei vielä ole tuettu
- VerticalText

## Tiedostot
Kaikki valmista! :)

## Muisti
Kaikki valmista! :)

## Hiiri ja näppäimistö
- CloseInput
- ShowMouse
- Input
- GetKey
- GetMouse

## Järjestelmä ja sekalaiset
- SaveProgram
- LoadProgram
- GotoSavedLocation
  - En oikein usko että näitä edellistä kolmea tullaan toteuttamaan pitkään pitkään aikaan.
- Encrypt
- Decrypt
- CallDLL

## Äänet ja musiikki
Toimii, mutta buginen. Äänten striimaus saattaa kaataa ohjelmaa välillä.

## Videot
Mitään ei ole toteutettu.

## Kuvat:
- SaveImage
- DrawGhostImage
- DefaultMask
- RotateImage
- ImagesOverlap
- ImagesCollide

### Lisäksi on seuraavia ongelmia
- Kuvat saatetaan piirtää ehkä pikselin vääriin koordinaatteihin.
- Animoitujen kuvien maskaus ei toimi.
- Kuvat saatetaan leikata väärin, ainakin animoiduissa kuvissa on todettu tätä ongelmaa.

## Grafiikka
- SCREEN ja cbSizable ei toimi
- PickColor
- ScreenGamma
  * Parsitaan oikein, mutta ei käytetä.
- Smooth2D
- ScreenShot
- ScreenDepth()
- GFXModeExists()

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