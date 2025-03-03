# Sovelluksen rakenne

Sovellus on **Python 3.12**-versiolla kirjoitettu **PySide6**-sovellus. Sovellus on muutettu ajettavaksi tiedostoksi **PyIstaller**-ohjelmalla ja siitä on tehty **NSIS**-asennuspaketti. Sovelluksen lähdekoodi on tallennettu tähän repositorioon. Mukana on myös PyIstallerin ja NSIS:n konfiguraatiotiedostot. Lähdekoodi koostuu seuraavista tiedostoista ja hakemistoista:

| Tiedosto tai hakemisto | Käyttötarkoitus |
|---|---|
`user.py` | Varsinainen ohjelma
`user_ui.py` | Sovelluksen käyttöliittymä python-muodossa
`user.ui` | Sovelluksen käyttöliittymä Qt-Designer-muodossa
`userUiResources_rc.py` | Sovelluksen resurssit, kuten kuvakkeet, Python-muodossa
`userUiResources.qrc` | Sovelluksen resurssit, kuten kuvakkeet, QtDesigner-muodossa
`settings.json` | Tietokantayhteyden asetukset
`lendingModules`| Hakemistossa on sovelluksen käyttämät Python-moduulit
`uiPictures` | Käyttöliittymään liittyvät kuvatiedostot
`sounds` | Sovelluksen äänitiedostot

## Moduulit
Sovellusta varten on luotu moduulit, joita käytetään sekä asiakas- että hallintasovelluksessa. Moduulien nimet ja käyttötarkoitukset ilmenevät seuraavasta taulukosta:

| Moduulin nimi | Käyttötarkoitus |
|---|---|
`dbOperations.py` | Tietokantaoperaatiot: haku, lisäys, päivitys ja poisto
`cipher.py` | Tietokantayhteyden salasanan salaus ja purkaminen json-tiedostosta

