# Lokalisaation vaihtaminen

## Testitapaus ID : TC001

  * Testitapauksen suunnittelija: Sebastian

  * Testitapauksen hyväksyjä: Sebastian

Luontipvm : 23.03.2017

## Päivityshistoria

versio 0.1 - 16.3.2017 - Sebastian- testitapauksen luonti


## Testitapauksen kuvaus

Vaihtuuko arviointisivuston kieli onnistuneesti, kun lokalisaatiota muutetaan.

## Lähde testille

Testi on suunniteltu seuraavan ominaisuuden ja sen vaatimuksen pohjalta:

[Lokalisaatio](Ominaisuuskuvaus2)

Vaatimus NREQ002 - Kielivaihtoehtoina suomi, englanti, ruotsi


## Alkutilanne (Pre-state):

Sivustosta pitää olla myös englannin- sekä ruotsinkieliset versiot.

## Testiaskeleet (Test Steps)

| Askel | Mitä tehdään | Odotettu tulos
|:-:|:-:|:-:|
| 1. | Kirjaudutaan arviointisivustolle | Kirjaudutaan sivustolle
| 2. | Vaihdetaan kieliasetusta: SWE | Sivuston kaikki materiaali on nyt ruotsiksi
| 3. | Vaihdetaan kieliasetusta: ENG | Sivuston kaikki materiaali on nyt englanniksi
| 4. | Vaihdetaan kieliasetusta: FIN |Sivuston kaikki materiaali on nyt suomeksi

## Huomioitava testin aikana

Skandinaavisen merkistön tulee toimia oikein selaimesta/koneesta/käyttöjärjestelmästä riippumatta.
Testin lopputilanne (End-State)

Kieli muuttuu valinnan mukaan.

## Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS: Kaikki materiaali ja tekstit ovat halutulla kielellä.
FAIL: Osa materiaalista tai teksteistä on eri kielellä.