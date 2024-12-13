# Tietokannan suojaaminen pahantahtoisilta käyttäjiltä
Erityisesti selaimella ilman käyttäjän luotettavaa tunnistamimista toimivat sovellukset ovat alttiita erilaisille hyökkäyksille. Yksi yleisimmistä hyökkäyksistä on **SQL-injektio**. Siinä hyökkääjä syöttää käyttöliittymään arvon, joka sisältää SQL-koodia. Jos sovellus on rakennettu huonosti ja sovelluksen käyttöoikeuksia ei ole rajoitettu, seuraukset voivat olla tuhoisia.

Sovelluskehittäjän ajatus SQL-lauseesta ja käyttöliittymästä, jolla lisätään rivi asiakas-tauluun:


![image](https://github.com/user-attachments/assets/02876560-6c6c-42f6-ba38-911ee09ae28d)

```sql
INSERT INTO asiakas (nimi, ika) VALUES ('Jonne Janttari', 17)
```
Pahantahtoinen käyttäjä hyödyntää SQL-injektiota syöttämällä datan lisäksi myös SQL-koodia:

![image](https://github.com/user-attachments/assets/c7e5175d-2938-4c1d-9a28-350add871d53)

```sql
-- Tallennetaan asiakkaan tiedot asiakas-tauluun
INSERT INTO asiakas (nimi, ika) VALUES ('Jonne Janttari', 17); DELETE FROM asiakas --)
```
Koodikatkelmassa hakkeri on syöttänyt käyttöliittymän lineEdit-elementiin tiedon, mutta sen lisäksi myös muita merkkejä. Luvun `17` perään on syötetty ylimääräinen `)` Se päättää alkuperäisen lauseen. `;`:n jälkeen on kirjoitettu toinen komento, jolla taulun tiedot pyyhitään. Jotta alkuperäisen koodin päättävä sulje ei aiheuttaisi virheilmoitusta haittakoodin perään on lisätty kommentin tunniste `--`