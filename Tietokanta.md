# Käsitemalli
Tietokannan käsitemalli (ER-kaavio) on seuraava:

![Autolainaussovelluksen käsitemalli](https://github.com/TiViOpetus/Autolainaus/blob/development/docs/pictures/AutolainausArchitect.png)

Tietokanta koostuu kahdesta pääkäsitteestä `lainaaja` ja `auto`. Välittävänä käsitteenä toimii `lainaus` joka yhdistää käsitteet toisiinsa 1-moneen-relaatiolla. Käsitemallia luetaan sanallisesti: "Yhdellä lainaajalla on monta lainausta ja autolla on monta lainausta" Lainaustapahtumassa `lainaus` voi olla kerrallaan vain yksi `lainaaja` ja yksi `auto`. Auto-tauluun on myöhemmin lisätty sarake `henkilomaara`, jonka tietotyyppi on `INT`.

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
Jos palautus ei onnistu edellä kuvatulla tavalla, voi käyttää alkuperäistä **SQL Power Architect**-skriptiä (https://github.com/TiViOpetus/Autolainaus/blob/dev-admin/SQL/createTables.sql) tietokannan taulujen ja laskurien (sekvenssien) luomiseen.

```sql
-- Luo autolainaustietokannan taulut ja laskurit

CREATE TABLE auto (
                rekisterinumero VARCHAR(7) NOT NULL,
                merkki VARCHAR(30) NOT NULL,
                malli VARCHAR(20) NOT NULL,
                vuosimalli CHAR(4) NOT NULL,
                henkilomaara INT,
                CONSTRAINT auto_pk PRIMARY KEY (rekisterinumero)
);
COMMENT ON TABLE auto IS 'Ajoneuvon perustiedot';


CREATE TABLE ryhma (
                ryhma VARCHAR(50) NOT NULL,
                vastuuhenkilo VARCHAR(50),
                CONSTRAINT ryhma_pk PRIMARY KEY (ryhma)
);
COMMENT ON TABLE ryhma IS 'Opiskelijan luokka';
COMMENT ON COLUMN ryhma.ryhma IS 'Ryhmän nimi, esim. auto22B tai henkilökunta';
COMMENT ON COLUMN ryhma.vastuuhenkilo IS 'Vastuuopettaja tai lähiesimies';


CREATE TABLE lainaaja (
                hetu CHAR(11) NOT NULL,
                sahkoposti VARCHAR(30),
                etunimi VARCHAR(50) NOT NULL,
                sukunimi VARCHAR(50) NOT NULL,
                ryhma VARCHAR(50) NOT NULL,
                ajokorttiluokka VARCHAR(6) NOT NULL,
                CONSTRAINT lainaaja_pk PRIMARY KEY (hetu)
);
COMMENT ON TABLE lainaaja IS 'Lainaajan (opiskelija tai ope) perustiedot';
COMMENT ON COLUMN lainaaja.hetu IS 'Kansallinen henkiltunnus';
COMMENT ON COLUMN lainaaja.sahkoposti IS 'Rasekon sähköpostiosoite';
COMMENT ON COLUMN lainaaja.ryhma IS 'Ryhmän nimi, esim. auto22B tai henkilökunta';
COMMENT ON COLUMN lainaaja.ajokorttiluokka IS 'Esim AB tai ABCE';


CREATE SEQUENCE lainaus_lainausnumero_seq;

CREATE TABLE lainaus (
                lainausnumero INTEGER NOT NULL DEFAULT nextval('lainaus_lainausnumero_seq'),
                hetu CHAR(11) NOT NULL,
                rekisterinumero VARCHAR(7) NOT NULL,
                lainausaika TIMESTAMP NOT NULL,
                palautus TIMESTAMP,
                CONSTRAINT lainaus_pk PRIMARY KEY (lainausnumero)
);
COMMENT ON TABLE lainaus IS 'Lainaustapahtuman tiedot';
COMMENT ON COLUMN lainaus.lainausnumero IS 'Lainaustapahtumalle automaattisesti annettava juokseva numero';
COMMENT ON COLUMN lainaus.hetu IS 'Kansallinen henkiltunnus';
COMMENT ON COLUMN lainaus.lainausaika IS 'Päivämäära ja kellonaika, kun auto on otettu lainaan';
COMMENT ON COLUMN lainaus.palautus IS 'Palautuksen päivä ja kellonaika';


ALTER SEQUENCE lainaus_lainausnumero_seq OWNED BY lainaus.lainausnumero;

ALTER TABLE lainaus ADD CONSTRAINT auto_lainaus_fk
FOREIGN KEY (rekisterinumero)
REFERENCES auto (rekisterinumero)
ON DELETE NO ACTION
ON UPDATE NO ACTION
NOT DEFERRABLE;

ALTER TABLE lainaaja ADD CONSTRAINT ryhma_lainaaja_fk
FOREIGN KEY (ryhma)
REFERENCES ryhma (ryhma)
ON DELETE NO ACTION
ON UPDATE NO ACTION
NOT DEFERRABLE;

ALTER TABLE lainaus ADD CONSTRAINT lainaaja_lainaus_fk
FOREIGN KEY (hetu)
REFERENCES lainaaja (hetu)
ON DELETE NO ACTION
ON UPDATE NO ACTION
NOT DEFERRABLE;

```
Testaamisessa tarvittavan datan voi lisätä seuraavalla skriptillä:

```sql
--Database example data

INSERT INTO public.ryhma (ryhma, vastuuhenkilo) VALUES ('Auto22', 'Sami Nikkilä');
INSERT INTO public.ryhma (ryhma, vastuuhenkilo) VALUES ('Autosähkö24', 'Marko Hahto');
INSERT INTO public.ryhma (ryhma, vastuuhenkilo) VALUES ('Auto23A', 'Harri Kauppi');

INSERT INTO public.auto (rekisterinumero, merkki, malli, vuosimalli, henkilomaara) VALUES ('XSE-778', 'Toyota', 'bz4x', '2024', 5);
INSERT INTO public.auto (rekisterinumero, merkki, malli, vuosimalli, henkilomaara) VALUES ('AM-15', 'Renault', 'Megane', '2022', 5);

INSERT INTO public.lainaaja (hetu, sahkoposti, etunimi, sukunimi, ryhma, ajokorttiluokka) VALUES ('130728-478N', '12345@edu.raseko.fi', 'Jakke', 'Jäynä', 'Auto22', 'AB');
INSERT INTO public.lainaaja (hetu, sahkoposti, etunimi, sukunimi, ryhma, ajokorttiluokka) VALUES ('160201A145X', '55577@edu.raseko.fi', 'Jonne', 'Janttari', 'Auto22', 'A2');
INSERT INTO public.lainaaja (hetu, sahkoposti, etunimi, sukunimi, ryhma, ajokorttiluokka) VALUES ('181203A543R', '65643@edu.raseko.fi', 'Tuittu', 'Kiukkunen', 'Autosähkö24', 'ABEC');
INSERT INTO public.lainaaja (hetu, sahkoposti, etunimi, sukunimi, ryhma, ajokorttiluokka) VALUES ('150498-169A', '32323@edu.raseko.fi', 'Herman', 'Hoikka', 'Auto22', 'ABD');
```
# Näkymät
Näkymät ovat tietokantaan pysyvästi tallennettuja kyselyitä. Ne näkyvät psycopg2-kirjastolle samalla tavalla kuin taulutkin. Niistä voidaan lukea tarvittavat tiedot käyttöliittymään. Niiden avulla ei voi kuitenkaan tehdä suoraan tallennuksia tietokantaan. Seuraavat kyselyt tuottavat tiedot ajossa ja vapaana olevista autoista:

```sql
-- Ajossa olevat autot: palautus-sarake on tyhjä
 SELECT rekisterinumero
   FROM lainaus
  WHERE palautus IS NULL
  ORDER BY rekisterinumero;
```
Edellisen kyselyn perusteella tehdään näkymä ajossa:

```sql
CREATE VIEW public.ajossa AS
 SELECT rekisterinumero
   FROM lainaus
  WHERE palautus IS NULL
  ORDER BY rekisterinumero;
```

```sql
-- Vapaana olevien autojen rekisterinumerot alikyselyllä selvitettynä
SELECT rekisterinumero FROM public.auto
	WHERE rekisterinumero NOT IN (
		SELECT rekisterinumero
			FROM public.ajossa
	)
	ORDER BY rekisterinumero ASC 
```
Tämä alikysely on taas tallennettu nimellä `public.vapaana`

Peruskäyttäjän käyttöliittymää varten tehtiin näkymä seuraavan kyselyn avulla:

```sql
SELECT ajossa.rekisterinumero, merkki, malli, henkilomaara
FROM public.ajossa, public.auto
WHERE ajossa.rekisterinumero = auto.rekisterinumero;
```
Edellisessä esimerkissä on käytetty perinteistä `WHERE`-ehtoa. Nykyaikaisempi tapa on käyttää ns. liitosehtoja (join):

```sql
-- Sisäliitos INNER JOIN liittää taulun ja näkymän toisiinsa oikealla talvalla
-- rekisterinumero-sarake löytyy molemmista, joten sen yhteydessä on näkymän nimi
-- merkki, malli ja henkilomaara on vain autotaulussa, jolloin taulun nimeä ei tarvita
SELECT ajossa.rekisterinumero, merkki, malli, henkilomaara
FROM public.ajossa INNER JOIN public.auto ON ajossa.rekisterinumero = auto.rekisterinumero; 

```
### Liitostyypit
Tauluja ja näkymiä voidaan liittää eri tavoin toisiinsa. Tietokantapalvelimesta riippuen käytettävissä on seuraavat liitokset:

* `INNER JOIN` ne rivit valitaan, joissa molempien taulujen vastinkentissä on sama arvo
* `LEFT OUTER JOIN` vasemmanpuoleisesta taulusta valitaan kaikki rivit ja oikenpuoleista vain ne rivit, joissa arvo on sama
* `RIGHT OUTER JOIN` oikeanpuoleisesta taulusta valitaan kaikki rivit ja vasemmanpuoleisesta vain ne rivit, joissa arvo on sama
* `FULL OUTER JOIN` molemmista tauluista valitaan kaikki rivit
* `NATURAL JOIN` yhdistää taulut kuten INNER JOIN, mutta sarakenimiä ei määritellä erikseen, ei suositeltava tapa, eikä tuettu kaikissa palvelimissa
* `CROSS JOIN` tulosjoukossa vasemman taulun rivimäärä x oikean taulun rivimäärä tuloksia -> puutaheinää

Seuraavassa esimerkissä on vasen ulkoliitos, jolla saadaan kaikki opiskelija ja heidän palauttamattomat lainauksensa:

```sql
SELECT etunimi, sukunimi, ryhma, rekisterinumero
	FROM public.lainaaja LEFT OUTER JOIN public.lainaus ON lainaaja.hetu = lainaus.hetu
	WHERE palautus IS NULL;
```
Tulosjoukko näyttää seuraavalta:

![image](https://github.com/user-attachments/assets/e4339524-70a0-46d0-a413-27598e2a0ee4)

## Joukko-oppi

Joukko-opilliset operaatiot **unioni (union), leikkaus (intersection) ja erotus (exception)** ovat käytettävissä suurimmassa osassa tietokantoja. Unionilla voi yhdistää kaksi tulosjoukkoa toisiinsa. Jos jokin alkio (tietue) esiintyy molemmissa, se tulee tulosjoukkoon vain kerran. Leikkauksessa taas nähdään, mitä yhteisiä alkoita (rivejä) kahdessa joukossa on. Erotuksessa ensimmäisestä joukosta poistetaan jälkimmäisen joukon alkiot.

```sql
-- Joukko-opillinen ratkaisu: kahden joukon erotus

-- Joukko 1 kaikkien autojen rekisterinumerot
SELECT rekisterinumero
	FROM public.auto

-- Erotus operaatio
EXCEPT

-- Joukko 2 ajossa olevien autojen rekisterinumerot
SELECT rekisterinumero
	FROM public.lainaus
	WHERE palautus IS NULL;
```
Edellisessä koodissa luodaan vapaina olevien rekisterinumeroiden joukko näkymää varten.