# Käsitemalli
Tietokannan käsitemalli (ER-kaavio) on seuraava:

![Autolainaussovelluksen käsitemalli](https://github.com/TiViOpetus/Autolainaus/blob/development/docs/pictures/AutolainausArchitect.png)

Tietokanta koostuu kahdesta pääkäsitteestä `lainaaja` ja `auto`. Välittävänä käsitteenä toimii `lainaus` joka yhdistää käsitteet toisiinsa 1-moneen-relaatiolla. Käsitemallia luetaan sanallisesti: "Yhdellä lainaajalla on monta lainausta ja autolla on monta lainausta" Lainaustapahtumassa `lainaus` voi olla kerrallaan vain yksi `lainaaja` ja yksi `auto`.

# Tietokannan hallintajärjestelmä
Sovelluksen tietokannaksi on ennalta valittu **PostgreSQL**, joka on valmiiksi asennettuna työasemissa. Hallinta tapahtuu **PG-Admin**-ohjelman avulla. 

> :bulb: opekoneeseen on asennettu myös PostgreSQL versio 17. Se käyttää porttia `5433` ja salasana on se tuttu vakiosalasana

```
Installation Directory: C:\Program Files\PostgreSQL\17
Server Installation Directory: C:\Program Files\PostgreSQL\17
Data Directory: C:\Program Files\PostgreSQL\17\data
Database Port: 5433
Database Superuser: postgres
Operating System Account: NT AUTHORITY\NetworkService
Database Service: postgresql-x64-17
Command Line Tools Installation Directory: C:\Program Files\PostgreSQL\17
pgAdmin4 Installation Directory: C:\Program Files\PostgreSQL\17\pgAdmin 4
Stack Builder Installation Directory: C:\Program Files\PostgreSQL\17
Installation Log: C:\Users\MikaVainio\AppData\Local\Temp\install-postgresql.log
```

> :bulb: Jos SQL Power Architect -ohjelma hukkaa tietokanta-ajureita, poista `pl.ini`-tiedosto ja käynnistä ohjelma uudelleen. Tiedosto on käyttäjän profiilipolussa esim. `C:\Users\MikaVainio\pl.ini`. Polkumääritys löytyy ohjelman valikosta: `File - User Preferences - General`

# Tietokannan palautus
Tämänhetkisessä PGAdmin-sovelluksessa on virhe, jonka takia skriptiä, jolla tietokanta luodaan ei voi suorittaa. Myöskään tietokanan varmuuskopiota ei voi suoraan palauttaa. Tästä syytä tietokanta on luotava uudelleen graafisesta käyttöliittymästä käsin. Seuraavassa kuvassa on oikea asetukset:

![image](https://github.com/user-attachments/assets/0e088511-2e05-49e9-8f2b-1c5838f7cbbe)

Graafinen käyttöliittymä luo seuraavan skriptin tietokannan luomiseksi:
```sql
CREATE DATABASE autolainaus
    WITH
    OWNER = postgres
    TEMPLATE = template0
    ENCODING = 'WIN1252'
    LC_COLLATE = 'Finnish_Finland.1252'
    LC_CTYPE = 'Finnish_Finland.1252'
    LOCALE_PROVIDER = 'libc'
    CONNECTION LIMIT = -1
    IS_TEMPLATE = False;
```