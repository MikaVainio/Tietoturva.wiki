# Suunnitelma 1. testiverkosta
Palomuuria ja konfiguraatioita testataan verkossa, joka on kuvattu alla:
![Verkonreunapalomuurin verkot](https://github.com/MikaVainio/Tietoturva/blob/master/Docs/Pics/Verkonreunapalomuuri.png)

## Palomuurin verkkoliitynnät
![Verkkokortit ja IP-osoiteet](https://github.com/MikaVainio/Tietoturva/blob/master/Docs/Pics/Verkonreunapalomuuri-PalomuuriNIC.png)

## CentOS-palomuurin asetukset
Käyttöjärjestelmä CentOS 8.1
Luodut tunnukset:
| Tunnus | Salasana |
|---|---|
root | Q2werty
mikav | Q2werty

### Palomuurin graafinen käyttöliittymä
Koneeseen asennettiin firewall-config GUI komennolla `yum install firewall-config`

### Määritellyt säännöt
```
public
  target: default
  icmp-block-inversion: no
  interfaces: 
  sources: 
  services: cockpit dhcpv6-client ssh
  ports: 
  protocols: 
  masquerade: no
  forward-ports: 
  source-ports: 
  icmp-blocks: 
  rich rules: 
	rule family="ipv4" source address="192.168.0.0/16" drop
	rule family="ipv4" source address="172.16.0.0/12" drop
	rule family="ipv4" source address="10.0.0.0/8" drop
```
`rich rules`-säännössä kielletään `public`-verkosta liikenne intranet-osoitteista. Lisäksi olisi hyvä kietää liikenne muistakin erikoiskäyttöön varatuista IP-osoitteista eli ns. [bogon](https://ipinfo.io/bogon)-verkoista.

### Reitityksen toteutus
Reititys totetutetaan luomalla sallivat säännöt verkkokorttien välille. Esim. reititys sisäverkosta DMZ-verkkoon  määritellään seuraavasti:

```
firewall-cmd --permanent --direct --add-rule ipv4 filter FORWARD 0 -i ens37 -o ens38 -j ACCEPT
```
# Suunnitelma 2. testiverkosta
Toisena testiverkkonan on OPNSense-palomuurin avulla luotu sisä- ulko- ja DMZ-verkosta koostuva kokonaisuus. Harjoitusverkko voidaan toteuttaa myös omaan kotiverkkoon joko virtualisoituna tai asentamalla vanhaan tietokoneeseen kolme verkkokorttia. 
## OPNsense-palomuuri
OPNsense on FreeBSD-käyttöjärjestelmän päälle rakennettu palomuuri. Se voidaan asentaa useammalle laitealustalle tai käyttää sitä pilvipalveluiden suojaamiseen. Ratkaisu toimii myös virtualisoituna. 

OPNsense-palomuurin verkkoasetukset ilmenevät seuraavasta kaaviosta. Kaaviossa käytetyt IP-osoitteet toimivat koulun ympäristössä. Kotona sillatun verkkokortin ja siihen liittyvän verkon IP-osoitteet on muutettava vastaamaan todellisen verkon määrityksiä. Koulun verkossa opettajan verkon osoitteet ovat osoitesarjaa `10.58.0.0/16` ja oppiskelijakoneiden osoitesarjaan `10.68.0.0/16` kuuluvia.

![Palomuurin verkkoliitynnät ja verkot](https://github.com/MikaVainio/Tietoturva/blob/master/Docs/Pics/OPNsenseVerkot.png)

Kuvassa Intranet-verkon työasemalla on vielä kiinteä IP-osoite. DHCP-palvelimen käyttöönoton jälkeen koneen asetuksissa otettiin käyttöön automaattiset IP-asetukset.