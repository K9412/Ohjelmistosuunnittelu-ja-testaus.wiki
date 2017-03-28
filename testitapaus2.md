### Testitapaus ID  : TC2

  * Testitapauksen suunnittelija: Jusa Myrskog
  * Testitapauksen hyväksyjä: Jamppa
  * Luontipvm : 28.3.2017

### Testin kuvaus

Viestin lähetys. JAMK-opinnäytetyösivulla voi lähettää viestejä. Opiskelijat voivat lähettää viestejä ohjaajille sekä koulutusvastaaville ja ohjaajat sekä koulutusvastaavat voivat lähettää viestejä opiskelijoille. 

### Testin tavoite

1. Varmistetaan, että viestien lähetys onnistuu.

### Linkit

  * Käyttötapaus: [Viestin lähetys](https://github.com/K9412/Ohjelmistosuunnittelu-ja-testaus/wiki/kayttotapaus4)
  * Ominaisuus: [Palautteet ohjaajilta](https://github.com/K9412/Ohjelmistosuunnittelu-ja-testaus/wiki/ominaisuus3)

### Testiaskeleet (Test Steps)

esim 1: 

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Täytä vastaanottajan tiedot (ASIO tunnus) |  |
| 2. Kirjoita viesti |  |
| 3. Paina viestin lähetys- painiketta | Viesti lähetetään ja se saapuu vastaanottajalle |

esim 2:

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Jätä vastaanottajan tiedot tyhjäksi |  |
| 2. Paina viestin lähetys- painiketta | Virheilmoitus, koska vaadittu kenttä on tyhjä |
| 3. Täytä tyhjäksi jäänyt kenttä |  |
| 4. Uudelleenlähetys | Viesti lähetetään ja se saapuu vastaanottajalle |

esim 3:

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Täytä vastaanottajan tiedot virheellisesti (esim. jotain muuta kuin ASIO tunnus) |  |
| 2. Paina viestin lähetys- painiketta | Virheilmoitus, koska vastaanottajaa ei löydy tietokannasta |
| 3. Korjaa vastaanottajan tiedot |  |
| 4. Uudelleenlähetys | Viesti lähetetään ja se saapuu vastaanottajalle |

### Testin lopputilanne (End-State)

Viesti on lähetetty halutulle henkilölle.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS: Viesti saapui vastaanottajalle.

FAIL: Viesti ei saapunut vastaanottajalle.