# Vaatimusmäärittely

## Johdatus

Tehtävänä on suunnitella JAMKin opinnäytetyön arviointiprosessin digitalisointia. Asiakas Karo Saharinen haluaa, että palvelu tekisi opinnäytetöiden arviointiprosessista helpompaa ja nopeampaa.

### Palvelukuvaus

Palvelu helpottaa opinnäytetyön palauttamista ja arviointia. Palvelu toteutetaan nettisivun muodossa. Nettisivulla on opinnäytetyön palauttamista ja arviointia helpottavia ominaisuuksia. Opiskelijan näkökulmasta kaikki opinnäytetyöhön liittyvä tehtäisiin kyseisellä sivulla. Opiskelija lähettää sivulla aihe-ehdotuksen, itse työn ja lopuksi vielä itsearvioinnin, kun työ on valmis. Työ pitää lähettää sivulle esi-arviointiin, ennenkuin se menee lopulliseen arviointiin. Esi-arviointia toistetaan niin kauan, kunnes ohjaajat ovat tulokseen tyytyväisiä.

### Vaatimusmäärittelytyön tilaaja

Narsu ja Paavo, Ohjelmistokehitys ja testaus kurssilla.

### Vaatimusmäärittelyn toimittaja

Jusa Myrskog, JAMK opiskelija.

## Asiakastarina


## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)
|Asiakasprofiili|
|:-: |
| [Helppo opiskelija](profiili1) |
| [Vaikea opiskelija](profiili2) |
| [Vertaisopiskelija](profiili3) |
| [Ohjaaja](profiili4) |
| [Työn tilaaja](profiili5) |

## Sidosryhmäkuva (Stakeholder map)

![](https://camo.githubusercontent.com/77ea6a5fc545eea9ce16997d9074be5748085f74/68747470733a2f2f692e696d6775722e636f6d2f52507067724c7a2e706e67)

## Asiakaspolku (Customer Journey)

![](http://i.imgur.com/BoS64Jk.png)

## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| GENREQ001 | Helppokäyttöisyys | Suunnittelu | UI-Suunnittelija | 
| GENREQ002 | Toimivuus | Suunnittelu | Koodari | 
| GENREQ003 | Kielet Englanti/Suomi/Ruotsi | Käännökset | Kääntäjä | 
| GENREQ004 | Tietoturvallisuus | Tietoturva | Tietoturva-vastaava | 
| GENREQ005 | Opinnäytetöiden käsittely | Tietokannat | Tietokanta-admin | 


## Yleiset käyttötapaukset (General Use Cases)

![](http://i.imgur.com/c8PCDXd.jpg)

|Use caset|
|:-: |
| [Aihe-ehdotuksen lähetys](kayttotapaus1) |
| [Opinnäytetyön uploadaus](kayttotapaus2) |
| [Opinnäytetyön arviointi](kayttotapaus3) |

## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

| Id | Vaatimuksen kuvaus | kategoria |
|:-:|:-:|:-:|
| REQ001 | Palvelun tulee toimia yleisimmillä web-selaimilla | Suunnittelu |
| REQ002 | Palvelun tulee voida vastaanottaa opinnäytetöitä | Suunnittelu |
| REQ003 | Palvelussa tulee voida lähettää opiskelijalle palautetta ja arvioita | Suunnittelu |
| REQ004 | Palvelun tulee voida vastaanottaa opinnäytetyön aihe-ehdotuksia | Suunnittelu |
| REQ005 | Palvelun tulee tunnistaa Optiman kirjautuminen | Suunnittelu |
| REQ006 | Palvelun tulee ilmoittaa ohjaajille saapuneista opinnäytetöistä | Suunnittelu |
| REQ007 | Palvelun tulee ilmoittaa koulutusvastaavalle saapuneista aihe-ehdotuksista | Suunnittelu |
| REQ008 | Palvelun tulee ilmoittaa opinnäytetyöhön liitetyille tahoille, kun heidän arvioita opinnäytetyöstä tarvitaan | Suunnittelu |

## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

### Suorituskyky? (Performance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Palvelun tulee pystyä käsittelemään ruuhkaa | Suorituskyky | Admin | 
| REQ002 | Palvelun tulee pystyä vastaanottamaan isoja (~50MB) tiedostoja | Suorituskyky | Tietokantamies | 

### Luotettavuus?

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Varmuuskopiointia tehtävä päivittäin | Luotettavuus | Tietokantamies | 

### Tietoturva?

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Optima-kirjautuminen tulee varmistaa | Tietoturva | Admin | 
| REQ002 | Salattu yhteys | Tietoturva | Admin |

### Käytettävyys

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Nopea sivujen latautuminen | Käytettävyys | Koodari | 

## Palvelu MockUp-prototyyppi

| Näkymä 
|:-:|
| [Etusivunäkymä](sivu1) |
| [Ensimmäinen aihe-ehdotus](sivu2) |
| [Aihe-ehdotuksen tekeminen](sivu3) |
| [Aihe-ehdotus hyväksytty](sivu4) |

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

# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 