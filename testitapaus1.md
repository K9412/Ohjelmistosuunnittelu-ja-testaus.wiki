### Testitapaus ID  : TC1

  * Testitapauksen suunnittelija: Jusa Myrskog
  * Testitapauksen hyväksyjä: Jamppa
  * Luontipvm : 28.3.2017

### Testin kuvaus

Aihe-ehdotuksen lähetys. Varmistetaan, että aihe-ehdotus menee perille vaadituilla vähimmäistiedoilla.

### Testin tavoite

1. Tarkistetaan, että aihe-ehdotukseen on täytetty minimivaatimukset (Opinnäytetyön aihe & opinnäytetyön tilaaja) ennenkuin se lähetetään koulutusvastaavalle.
2. Varmistetaan, että aihe-ehdotus saapuu koulutusvastaavalle.

### Linkit

  * Käyttötapaus: [UC Aihe-ehdotuksen lähetys](https://github.com/K9412/Ohjelmistosuunnittelu-ja-testaus/wiki/kayttotapaus1)
  * Ominaisuus: [Aihe-ehdotuksen lähetys](https://github.com/K9412/Ohjelmistosuunnittelu-ja-testaus/wiki/ominaisuus2)

### Testiaskeleet (Test Steps)

esim 1: 

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Täytä kaikki lomakkeen kentät |  |
| 2. Lähetä lomake | Järjestelmä vastaanottaa lomakkeen |
| 3. Järjestelmä lähettää lomakkeen KV:lle | KV vastaanottaa aihe-ehdotuksen |

esim 2:

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Jätä yksi vaadituista kentistä tyhjäksi |  |
| 2. Lähetä lomake | Virheilmoitus, koska vaadittu kenttä on tyhjä |
| 3. Täytä tyhjäksi jäänyt kenttä |  |
| 4. Uudelleenlähetys | Järjestelmä vastaanottaa lomakkeen |
| 5. Järjestelmä lähettää lomakkeen KV:lle | KV vastaanottaa aihe-ehdotuksen |

### Testin lopputilanne (End-State)

Aihe-ehdotus on onnistuneesti välitetty koulutusvastaavalle.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS: Aihe-ehdotus saapui KV:lle.

FAIL: Aihe-ehdotus ei saapunut KV:lle.