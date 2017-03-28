### Testitapaus ID  : TC3

  * Testitapauksen suunnittelija: Jusa Myrskog
  * Testitapauksen hyväksyjä: Jamppa
  * Luontipvm : 28.3.2017

### Testin kuvaus

Opinnäytetyön uploadaus JAMK-opinnäytetyösivulla.

### Testin tavoite

1. Varmistetaan, että opinnäytetyön uploadaaminen onnistuu.

### Linkit

  * Käyttötapaus: [Opinnäytetyön uploadaus](https://github.com/K9412/Ohjelmistosuunnittelu-ja-testaus/wiki/kayttotapaus2)

### Testiaskeleet (Test Steps)

esim 1: 

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Valitse opinnäytetyön palauttaminen |  |
| 2. Valitse opinnäytetyö kovalevyltä (Browse tai drag and drop tyyliin) |  |
| 3. Paina upload- painiketta | Opinnäytetyö tallennetaan ja ilmoitus saapuneesta työstä lähtee ohjaajille |

esim 2:

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Valitse opinnäytetyön palauttaminen |  |
| 2. Paina upload- painiketta | Virheilmoitus, koska ei ole valittu lähetettävää tiedostoa |
| 3. Valitse opinnäytetyö kovalevyltä (Browse tai drag and drop tyyliin) |  |
| 4. Uudelleenlähetys | Opinnäytetyö tallennetaan ja ilmoitus saapuneesta työstä lähtee ohjaajille |

### Testin lopputilanne (End-State)

Opinnäytetyö on tallennettu järjestelmään ja ilmoitus saapuneesta työstä on lähetetty työhön liitetyille ohjaajille.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS: Opinnäytetyö tallennettiin ja ilmoitus saapuneesta työstä meni perille.

FAIL: Opinnäytetyön tallennus epäonnistui.
FAIL: Ilmoitus saapuneesta työstä ei mennyt perille.