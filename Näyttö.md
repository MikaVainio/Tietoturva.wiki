# Osaaminen tutkinnon perusteissa
Tutkinnon perusteissa keskeinen ammattitaito rakentuu seuraavista osista (kiitettävä käytännön työskentely):
* asentaa itsenäisesti työasemaan virustorjunta- ja palomuuriohjelmiston sekä testaa niiden käytettävyyden
* skannaa itsenäisesti verkon palvelinten portit ja kirjaa poikkeamat
* eristää ja tutkii itsenäisesti verkkoliikenteestä paketteja
* hallinnoi itsenäisesti verkon käyttäjätilejä ja resursseja
* arvioi työasemien tietoturvapäivitystarpeet ja laati päivitysohjeet
* suojaa itsenäisesti langattoman verkon
* laatii tietojen varmistussuunnitelman

Tutkinnon perusteissa teoreettinen osaaminen koostuu seuraavista asioista (kiitettävä teorian hallinta)
* noudattaa työtehtävissään tietoturvaohjeita ja kouluttaa käyttäjiä
* noudattaa etätyön tietoturvaohjeita ja kouluttaa käyttäjiä
* tunnistaa erilaiset haittaohjelmat ja laatii ohjeita ongelmatilanteisiin
* valitsee itsenäisesti tarkoitukseen sopivan salaustekniikan
* laatii itsenäisesti henkilörekisterille rekisteriselosteen ohjeiden mukaisesti
* laatii itsenäisesti tietojärjestelmän riskianalyysin
* laatii itsenäisesti lähiverkon toipumissuunnitelman.

# Osaamisen osoittaminen
Osoitat osaamisesi tekemällä seuraavat tehtävät. Arvioinnissa itsenäisyys ja omatoimisuus ratkaisevat. Kysyä saa ja voit käyttää internetin tietolähteitä. Tiedon hakeminen ja asiantuntijoiden käyttäminen ovat osa ammattilaisen toimintaa, mutta perusasiat on hallittava ilman muiden apua.

## Tehtävä 1
Luo hakemistopalveluun uudet käyttäjät ja ryhmät, joiden tiedot löytyvät [Excel-taulukosta](https://github.com/MikaVainio/Tietoturva/blob/master/K%C3%A4ytt%C3%A4j%C3%A4t.xlsx) `Käyttäjät.xlsx`
Luo hakemisto `Tietokantaprojekti` AD-koneen levylle ja anna Tukipalvelut-ryhmän jäsenille luku-, kirjoitus- ja muokkausoikeudet (ei poisto-oikeutta). Dokumentoi tehdyt käyttäjätilit, ryhmät ja hakemisto-oikeudet.

## Tehtävä 2
Asenna OPNSense harjoitusverkkoon uusi `CentOS 8` - `NGINX` web-palvelin. Siitä tulee julkinen www-palvelin. Dokumentoi palvelimen asetukset ja laadi yleisohje CentOS 8 NGINX -palvelimen ylläpitäjälle siitä, miten hän suorittaa ohjelmistopäivitysten tarkistuksen ja asentamisen. Ohjeessa on oltava vähintään CentOS:n ja Open VM Tools -ohjelmien päivitysohjeet.
![Näytön verkkoympäristö](https://github.com/MikaVainio/Tietoturva/blob/master/Docs/Pics/nayttoverkko.png)

> ⚠️ Kaavion ulkoverkon (WAN) osoitteet ovat koulussa tehtyjen asetusten mukaisia (Opekoneessa). Koulun DNS-palvelimet ovat todellisuudessa eri verkkosegmentissä reitittimen takana, mutta ne on piirretty yksinkertaisuuden vuoksi suoraan luokan kytkimeen liitetyiksi. Kotiverkossa osoitteet ovat jokaisella erilaisia, ja todennäköisesti ne ovat tulleet operaattorin DHCP-palvelimelta.

## Tehtävä 3
Laadi suunnitelma ja ohje siitä, miten Windows-pohjainen SQL Server tietokanta varmistetaan. Käytössäsi on nauharobotti, joka käyttää n. 6 h täysvarmistuksen tekemiseen. Päivittäin uusia varmistettavia tietoja syntyy niin paljon, että muutosten inkrementaalivarmistukseen kuluu noin tunti.

## Tehtävä 4
Muokkaa `OPNSense`-palomuurin sääntöjä siten, että web-palvelimeen pääsee sekä sisäverkosta että internetistä. Dokumentoi tekemäsi sääntömuutokset.

## Tehtävä 5
Skannaa `DMZ`-verkon avoimet portit ja dokumentoi tulokset

## Tehtävä 6
Tee DNS-osoitetietue web-palvelimelle. Muodosta siihen yhteys `TurvaTA`-koneesta nimen perusteella ja kaappaa nimenselvitysliikenne `Wireshark`-ohjelmalla. Dokumentoi kaappaamasi paketit.

## Tehtävä 7
Toimita edellisissä tehtävissä laatimasi dokumentit salattuna opettajalle. Opettajan  [julkinen avain](https://github.com/MikaVainio/Tietoturva/blob/master/Julkinenavain.txt) on tallennettu Code-sivulle.

## Tehtävä 8
Kerro, miten olet suojannut oman langattoman verkkosi. Olisiko mahdollista parantaa sen suojausta edelleen (miten)?

## Tehtävä 9
Urheiluseuran pitäisi laatia julkinen henkilörekisteriseloste pelaajarekisteristä. Rekisteri sisältää nimi- ja yhteystiedot, sukupuolen ja erilaisia urheilusuorituksiin liittyviä tietoja, kuten ennätyksiä ja sijoituksia kisoissa. Hae rekisteriselosteen malli verkosta ja tee siitä urheiluseuralle rekisteriseloste.

## Tehtävä 10
Jos verkkomme olisi toteutettu virtualisoinnin sijaan fyysisillä laitteilla, mitkä riskit voisivat johtaa käytettävyyden menetykseen. Mainitse vähintään 10 riskiä ja arvioi, kuinka todennäköisiä ne olisivat aikaperspektiivillä 0 - 5 vuotta. Laadi taulukko vastauksista.

