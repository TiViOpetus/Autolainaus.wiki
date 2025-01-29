# Resurssitiedostot

Kuvat ja kuvakkeet kannattaa tallentaa erilliseen resurssitiedostoon, jolloin sovelluksen muuntaminen `exe`-tidostoksi **PyInstaller**-ohjelmalla yksinkertaistuu. QtDesigner sisältää **Resource Browser** -työkalun, jonka avulla resurssitiedosto luodaan:

![image](https://github.com/user-attachments/assets/a1c7ed21-2d49-4076-b322-709e15506683)

Esimerkissä on `user.py` ohjelmaan liittyvä kansio `uiPictures` ja siinä olevista kuvista luotu resurssitiedosto. Klikkaamalla kiintoavain-kuvaketta saadaan näkyviin työkalu, jolla resurssitiedostot luodaan:

![image](https://github.com/user-attachments/assets/ad521099-a75a-48a5-925e-9ab4fa1a7768)

Luodaan uusi resurssitiedosto (1), jonka jälkeen luodaan virtuaalinen alikansio eri tyyppisille resursseille (2). Tämän jälkeen lisätää varsinaiset kuvatiedostot (3).

Resurssitiedosto kannattaa sijoittaa projektin juurihakemistoon. Kuville voi määritellä oman kansion (`uiPictures`), jolloin juuren tiedostomäärä pysyy järkevänä. `Prefix / Path` on resurssitiedoston virtuaalinen kansio, joka mahdollistaa erilaisten resurssien ryhmittelyn. Kuvassa se on `pictures`. Työkalu luo juurihakemistoon tiedoston `userUIResources.qrc`. Käyttöliittymän kääntämisen jälkeen syntyy myös `userUiResources_rc.py`-tiedosto.

Tämän jälkeen resurssitiedostosta voi valita kuvia ja kuvakkeita käyttöliittymän elementeille:

![image](https://github.com/user-attachments/assets/9c1f456d-7469-44b3-924c-1b45c0570521)


