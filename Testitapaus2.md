# Eri selainten yhteensopivuus

## Testitapaus ID : TC002

  * Testitapauksen suunnittelija: Sebastian

  * Testitapauksen hyväksyjä: Sebastian

Luontipvm : 23.03.2017

## Päivityshistoria

versio 0.1 - 27.3.2017 - Sebastian- testitapauksen luonti


## Testitapauksen kuvaus

Tarkoituksena on testata eri selaimien yhteensopivuus raportointisovelluksen kanssa

Yleisiä selaimia on:

* Internet Explorer
* Opera
* Chrome
* Firefox
* Safari

## Lähde testille

Testi on suunniteltu seuraavan ominaisuuden ja sen vaatimuksen pohjalta:

[Arviointisivusto](Ominaisuuskuvaus1)

Vaatimus NREQ001	Yleisten selaimien yhteensopivuus


## Alkutilanne (Pre-state):

Sivuston tulee olla valmiina ja sen toiminnallisuus tulee olla testattu

## Testiaskeleet (Test Steps)

| Askel | Mitä tehdään | Odotettu tulos
|:-:|:-:|:-:|
|1.| Siirrytään halutulla selaimella sivustolle |Sivusto toimii
|2.| Kirjaudutaan sivulle | Kirjautuminen onnistuu
|3.| Ulkonäön toimivuuden testaus | Ulkonäkö on halutun näköinen
|4.| Sivuston skaalattavuus | Skaalaus toimii
|5.| Kirjaudutaan ulos | Kirjautuminen onnistuu

## Huomioitava testin aikana

Testi on mahdollista suorittaa kaikilla selaimilla ja myös selaimien mobiisisivustojen tulee toimia

## Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS: Kaikkien selaimien toiminta on samanlaista

FAIL: Sivusto ei toimi kaikilla samanlailla