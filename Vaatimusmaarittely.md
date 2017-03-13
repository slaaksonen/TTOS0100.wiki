# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](Vaatimusmaarittely#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](Vaatimusmaarittely#sidosryhm%C3%A4t-stakeholders-ja-profiilikuvaukset-profile-descriptions)
* [Sidosryhmäkuva](Vaatimusmaarittely#sidosryhm%C3%A4kuva-stakeholder-map)
* [Asiakaspolku]()
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus

Kyseessä on Jyväskylän ammattikorkeakoululle tehtävän opinnäytetyön arviomistyökalun vaatimusmäärittely. Vaatimusmäärittelyn on tarkoitus tuoda esille eri sidosryhmät sekä käyttäjäprofiilit. Näiden lisäksi määrittelyssä käydään läpi myös kaksi käyttötapausta.

Määrittelystä käy ilmi myös vaaditut ominaisuudet joita tuotteen tulisi pystyä toteuttamaan.

### Palvelukuvaus

Tarkoitus on suunnitella Jyväskylän ammattikorkeakoululle opinnäytetyön arviointia varten sovellus, joka mahdollistaa jokaiselle koulutusyksikölle yhteisen sovelluksen. 

Sovelluksen tulisi mahdollistaa seuraavia asioita:

- Kirjata opinnäytetyöhön osallistujat
- Toimittaa opiskelijalle kommentit joita arvioijat antaa
- Pyytää vastaavia ihmisiä arvioimaan työn ja laskea niille painotetun keskiarvon

Sovellukseen on hyvä rakentaa jokin kirjautumismenetelmä mahdollisien väärinkäytösten vuoksi.

### Vaatimusmäärittelytyön tilaaja

Karo Saharinen

### Vaatimusmäärittelyn toimittaja

Minä (Sebastian Laaksonen)

## Asiakastarina

Linkki ensimmäiseen asiakastarinaan

[Asiakastarina - Opinnäytetyön teko](Asiakastarina1)

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

Asiakas:

[Karo Saharinen](Profiili1)


Opinnäytetyön tekijä:

[Matti Opiskelija](Profiili2)

Vertaisarviointi:


[Matti Meikäläinen](Profiili3)

Ohjaajat:


[Mikko Opettaja](Profiili4)

[Janne Meikäläinen](Profiili5)


Työnantaja:

[Jaska Työnantaja](Profiili6)


## Sidosryhmäkuva (Stakeholder map)


![](https://i.imgur.com/zfoZ7Yh.png)

## Asiakaspolku (Customer Journey)


![](https://i.imgur.com/ez72vLv.png)


## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| GENREQ001 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ002 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ003 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ004 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ005 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 


## Yleiset käyttötapaukset (General Use Cases)

![](http://i.imgur.com/ex2xaIA.png)

[Opinnäytetyön luominen](Usecase1)

[Opinnäytetyön itsearviointi](Usecase2)

## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)



| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ001 | Opiskelijanumerolla haku |
| REQ002 | Kun tietoja lisätään näytölle kuittaus |
| REQ003 | Kuin tietoja muokataan näytölle kuittaus |
| REQ004 | Kirjautuminen JAMK:n tunnuksilla |
| REQ005 | Arvioinnista lähetetään kuittaus arvioijan sähköpostiin |
| REQ006 | Tietojen lisäämisen jälkeen arviointisivu luodaan |
| REQ007 | Jos salasana kirjoitetaan monta kertaa väärin niin ylläpidolle sähköposti |
| REQ008 | Salasana 10 kertaa väärin, pakotetaan salasanan vaihto |
| REQ009 | JAMK:n ulkopuolisilla tunnuksilla kirjautuminen ei mahdollista |
| REQ010 | Kommenttien lisäämisestä lähtee opiskelijalle sähköposti | 


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| NREQ001 | Yleisten selaimien yhteensopivuus |
| NREQ002 | Kielivaihtoehdot suomi, ruotsi ja englanti |
| NREQ003 | Yhtäaikaisia käyttäjiä n. 100 kerrallaan |
| NREQ004 | Mahdolliset ylläpitotyöt eivät saa katkaista arviointia |
| NREQ005 | Mahdollisuus käyttää tabletilla ja matkapuhelimella |

### Suorituskyky? (Performance)


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 

### Luotettavuus?

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 


### Tietoturva?


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 

### Käytettävyys

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 


## Palvelu MockUp-prototyyppi

[![](http://i.imgur.com/vTHVNd9.png)](https://ninjamock.com/s/NR89H)


## Tärkeimmät tunnistetut ominaisuudet (Features)


| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |



## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve

### Dokumentit, standardit ja lähteet

*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 


