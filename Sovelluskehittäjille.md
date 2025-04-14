# Sovelluksen rakenne

Sovellus on **Pyhton 3.12** -versiolla kirjoitettu **PySide6**-sovellus. Se on muutettu ajettavaksi tiedostoksi **PyInstaller**-ohjelmalla ja siitä on tehty **NSIS**-asennuspaketti. Sovelluksen lähdekoodi on tallennettu tähän repositoriioon. Mukana ovat myös PyInstallerin ja NSIS:n konfiguraatiotiedostot. Lähdekoodi koostuu seuraavista tiedostoista ja hakemistoista:

| Tiedosto tai hakemisto | Käyttötarkoitus |
|---|---|
`user.py` | Varsinainen ohjelma
`user_ui.py` | Sovelluksen käyttöliittymä python-muodossa
`user.ui` | Sovelluksen käyttöliittymä QtDesigner-muodossa
`userUiRecources_rc.py` | Sovelluksen resurssit, kuten kuvakkeet, Python-muodossa
`userUiResources.qrc` | Sovelluksen resurssit, kuten kuvakkeet, QtDesigner-muodossa
`currentCar.png` | Tiedosto, johon tallennetaan lainattaessa tietokannasta haettu auton kuva
`settings.json` | Tietokantayhteyden asetukset
`lendingModules` | Hakemistossa on sovelluksen käyttämät Python-moduulit
`uiPictures` | Käyttöliittymään liittyvät kuvatiedostot
`sounds` | Sovelluksen äänitiedostot

## Moduulit
Sovellusta varten on luotu moduulit, joita käytetään sekä asiakas- että hallintasovelluksessa. Moduulien nimet ja käyttötarkoitukset ilmenevät seuraavasta taulukosta:

| Moduulin nimi | Käyttötarkoitus |
|---|---|
`dbOperations.py` | Tietokantaoperaatiot: haku, lisäys, päivitys ja poisto
`cipher.py` | Tietokantayhteyden salasanan salaus ja purkaminen
`sound.py`| Sovelluksen äänipalautteen tuottamiseen tarvittavat metodit

## Tarvittavat kirjastot
Sovellus käyttää PySide6:n kirjastoja käyttöliittymän tuottamiseen. Tietokantaoperaatioissa käytetään Psycopg2-kirjastoa ja salauksessa cryptography-kirjastoa. Tarkemmat tiedot ilmenevät `requirements.txt` tiedostosta.

## Toimenpiteet repositorion kloonaamisen jälkeen
Kun repositorio on kloonattu tai siitä on luotu fork, tehdään ohjelmointiympäristön vaatimat asetukset. Sovellus on kirjoitettu `Python 3.12.3`-versiolla. Sitä varten luodaan virtuaaliympäristö komennolla `python -m venv venv`. Jos koneessa on asennettuna oikea python versio, riittää, että virtuaaliympäristö aktivoidaan komennolla `./Activate.ps1` hakemistosssa `venv\scipts`. Jos koneessa on useampia Python-versioita virtuaaliympäristö luodaan komennolla `py -3.12 -m venv venv`. Virtuaali ympäristön aktivoinnin jälkeen on syytä varmistaa tilariviltä, että Visual Studio Code on ottanut tämän tulkin käyttöön. Jos aktivointi ei onnistu puuttuvien oikeuksien takia, suorita pääkäyttäjänä **Powershell**-komento `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned`, joka mahdollistaa paikallisesti tallennettujen PowerShell-skriptien suorittamisen. 

Kun virtuaaliympäristö on luotu ja otettu käyttöönn, asennetaan tarvittavat kirjastot komennolla `pip install -r requirements.txt`. Sovelluksen toiminta testataan suorittamalla `user.py`.

# Sovelluksen muuntaminen ajettavaksi tiedostoksi
Sovellus muunnetaan ajettavaan muotoon **PyInstaller**-ohjelmalla. Ohjeet tehtävän suorittamiseen löytyvät hallintaohjelman repositoriosta (https://github.com/TiViOpetus/Autolainaus_hallinta/wiki/Sovelluskehitt%C3%A4jille#sovelluksen-muuttaminen-ajettavaksi-tiedostoksi).

# Asennusohjelman rakentaminen
Sovelluksen asentaminen tapahtuu **NSIS**-ohjelman avulla. Repostioriossa on `template.nsi`-skripti, joka sisältää tarvittavat tiedot varsinaisen asennukskriptin rakentamiseen. Varsinainen asennusskripti on `user.nsi`. Asiakasohjelman repositoriossa (https://github.com/TiViOpetus/Autolainaus_Asiakas) on vastaavat asennusskriptit.

Asennusskripti käännetään asennusohjelmaksi joko NSIS-ohjelmassa valitsemalla **Compile NSI scripts**. Sovellukselle voi myös tehdä yksinkertaisen asennuspaketin kopioimalla repositoroion `dist\administrative`-hakemiston sisällön ja tekemällä siitä **zip**-pakatun tiedoston ja käyttämällä NSIS-ohjelman tominitoa `Installer based on .ZIP file`.

Asennusskriptiin lisätään funktio, joka mahdollistaa ohjelman suorittamisen asennuksen päätyttyä. Ohjelma antaa koneen kaikille käyttäjille oikeuden päivittää `currentCar.png`-tiedostoa. Oikeus tarvitaan, mikäli sovellus asennetaan suojatuun hakemistoon, kuten `programfiles`.

# Asiakkaan erityistoivomukset
Asiakas halusi painikkeiden ympärille viivan. Sitä ei voi suoraan määritellä Qt Designer-ohjelman asetuksista, vaan se on käsin lisättävä `Style Sheet`-määritykseen. Jos painikkeelle halutaan esim. valkoinen reunaviiva, se määritellään seuraavasti: `border: 5px solid rgb(255, 255 , 255);`. Valmis `border-color` määritys ei muuta reunan väriä.
