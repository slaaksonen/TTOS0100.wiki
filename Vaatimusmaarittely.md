# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](Vaatimusmaarittely#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](Vaatimusmaarittely#sidosryhm%C3%A4t-stakeholders-ja-profiilikuvaukset-profile-descriptions)
* [Sidosryhmäkuva](Vaatimusmaarittely#sidosryhm%C3%A4kuva-stakeholder-map)
* [Asiakaspolku](Vaatimusmaarittely#asiakaspolku-customer-journey)
* [Yleinen käyttötapaus](Vaatimusmaarittely#yleiset-k%C3%A4ytt%C3%B6tapaukset-general-use-cases)
* [Touchpoint](Vaatimusmaarittely#Touchpoint)
* [Yleiset toiminnalliset vaatimukset](Vaatimusmaarittely#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset-functional-requirements)
* [Yleiset ei-toiminnalliset vaatimukset](Vaatimusmaarittely#palveluun-liittyv%C3%A4t-ei-toiminnalliset-vaatimukset-non-functional-requirements)
* [Palvelu MockUp](Vaatimusmaarittely#palvelu-mockup-prototyyppi)
* [Tärkeimmät ominaisuudet](Vaatimusmaarittely#t%C3%A4rkeimm%C3%A4t-tunnistetut-ominaisuudet-features)
* [Testaus ja laadunvarmistus](Vaatimusmaarittely#testitapaukset)
* [Lähteet](Vaatimusmaarittely#dokumentit-standardit-ja-l%C3%A4hteet)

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



## Yleiset käyttötapaukset (General Use Cases)

![](http://i.imgur.com/ex2xaIA.png)

[Opinnäytetyön luominen](Usecase1)

[Opinnäytetyön itsearviointi](Usecase2)

## Touchpoint

![](http://i.imgur.com/xcrorrn.png)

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

### Suorituskykyvaatimukset (Performance Requirements)


| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| PE001 | Tietojen haku 5s kuluessa kun niitä haetaan opiskelijanumerolla [(käyttötapaus1)](Usecase1) | 
| PE002 | Arviointisivuston luominen kestää alle 5 sekuntia |



### Tietoturvavaatimukset (Data Security Requirements)


| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| DS001 | Vain työhön kuuluvat voivat nähdä työn |
| DS002 | Salattu yhteys |
| DS003 | Käyttäjän uloskirjaaminen jos mitään ei ole tehty 20 minuuttiin [(käyttötapaus2)](Usecase2)



## Palvelu MockUp-prototyyppi

[![](http://i.imgur.com/vTHVNd9.png)](https://ninjamock.com/s/NR89H)


## Tärkeimmät tunnistetut ominaisuudet (Features)


| Ominaisuus | Prioriteetti |
| :-: | :-: |
| [Arviointisivusto](Ominaisuuskuvaus1) | Korkea |
| [Kielen valinta](Ominaisuuskuvaus2) | Matala |
| [Keskiarvon laskeminen](Ominaisuuskuvaus3) | Korkea |

### Testitapaukset

| Testi| Testin lähde| Kuka vastaa |
| :-: | :-: | :-: |
| [Kielen vaihtaminen](Testitapaus1) | [Arviointisivusto](Ominaisuuskuvaus 1)| |
| [Eri selainten yhteensopivuus](Testitapaus2) | [Arviointisivstuo](Ominaisuuskuvaus 1)| |
| [Oikean keskiarvon laskeminen](Testitapaus3) | [Keskiarvon laskeminen](Ominaisuuskuvaus 3)| |
| [Sisäänkirjautuminen](Testitapaus4) | [Arviointisivusto](Ominaisuuskuvaus 1| |
| [Kirjautuminen ulos](Testitapaus5) | [Arviointisivusto](Ominaisuuskuvaus 1| |



### Dokumentit, standardit ja lähteet

*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely


