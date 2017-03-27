# Oikean keskiarvon laskeminen

## Testitapaus ID : TC003

  * Testitapauksen suunnittelija: Sebastian

  * Testitapauksen hyväksyjä: Sebastian

Luontipvm : 24.03.2017

## Päivityshistoria

versio 0.1 - 16.3.2017 - Sebastian- testitapauksen luonti


## Testitapauksen kuvaus

Tarkoituksena on testata laskeeko arviointisivusto oikean keskiarvon työlle

## Lähde testille

Testi on suunniteltu seuraavan ominaisuuden ja sen vaatimuksen pohjalta:

[Keskiarvon laskeminen](Ominaisuuskuvaus3)

## Alkutilanne (Pre-state):

Sivusto pitää olla luotuna ennen testiä

## Testiaskeleet (Test Steps)

| Askel | Mitä tehdään | Odotettu tulos
|:-:|:-:|:-:|
|1.| Kirjaudutaan arvointisivulle | Kirjautuminen onnistuu
|2.| Käydään arviointi läpi | Kaikille kohdille saadan arvosana
|3.| Tallennetaan arvio | Työn arviointi on tallennettu
|4.| Tarkistettan annettu arvosana | Arvosana on oikein

## Huomioitava testin aikana

Kaikkien kohtien tulee olla valittu jotta arvosana voidaan laskea

## Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS: Arvosana on laskettu oikein

FAIL: Arvosana on laskettu väärin