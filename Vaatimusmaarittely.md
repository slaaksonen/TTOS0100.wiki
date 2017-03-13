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
| [Arviointisivusto](Ominaisuuskuvaus1) | Korkea | |
| [Ominaisuus 2](Ominaisuuskuvaus1) | Korkea | |
| [Ominaisuus 3](Ominaisuuskuvaus1) | Korkea | |


### Dokumentit, standardit ja lähteet

*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 


