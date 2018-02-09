# Abitin tikuton koetilan palvelin

Tässä ohjeessa käydään yksityiskohtaisesti läpi tikuttoman koetilan palvelimen asentaminen graafisella käyttöliittymällä. Asennusohjeet pyrkivät noudattamaan [Digiabi-os](https://github.com/digabi/digabi-os/wiki/Tikuton-KTP-(Ubuntu)):n ja [YTL](https://www.ylioppilastutkinto.fi/images/sivuston_tiedostot/Ajankohtaista/ytl_palvelinohje_2018_fi.pdf):n ohjeistusta.

## Laitteisto

Tietokoneen tulisi noudattaa [YTL](https://www.ylioppilastutkinto.fi/images/sivuston_tiedostot/Ajankohtaista/ytl_palvelinohje_2018_fi.pdf):n ohjeistusta. Kuitenkin neliytiminen prosessori ja 16Gt:n keskusmuisti, sekä 1Gb kaistan omaava verkkokortti tarjoavat riittävää suorituskykyä jopa 250 kokelaan koeverkkoihin. SSD -massamuistien käyttäminen on erittäin suotavaa niiden nopeuden ja toimintavarmuuden takia.

## Käyttöjärjestelmä ja ohjelmistojen asennus

Käyttöjärjestelmäksi asennetaan [Ubuntu server 16.04 LTS](http://releases.ubuntu.com/16.04/ubuntu-16.04.3-server-amd64.img) ja asennuvaiheessa asennetaan seuraavat ohjelmistot:
* Standard system utilities

Luo asennusvaiheessa ylläpitokäyttäjä, esimerkiksi sysadmin, ja anna sille vahva salasana.

Ohjeita Ubuntu serverin asentamiseen saat [Ubuntun sivuilta](https://tutorials.ubuntu.com/tutorial/tutorial-install-ubuntu-server#0).

Käyttöjärjestelmän asennuksen jälkeen tietokone käynnistyy terminaalinäkymään. Serveriasennus ei sisällä graafista käyttöliittymää. Syötä asennusvaiheessa luomasi käyttäjätilin nimi, ja paina enteriä. Tämän jälkeen sinulta kysytään tilin salasanaa. Salasanan antamisen jälkeen paina taas enteriä. 

## Järjestelmän päivittäminen ja ohjelmien asentaminen

Ota ensimmäiseksi root -oikeudet järjestelmävalvojan käyttäjälle komennolla:
```shell
sudo su
```
Komento pyytää sinua syöttämään salansanan vahvistaakseen oikeuksien noston.
Ole varovainen, koska näillä oikeuksilla voit tuhota järjestelmäsi hyvin helposti.

Nyt päivitä järjestelmä seuraavalla komennolla:
```shell
apt update && apt upgrade -y
```
Tässä voi kestää hetki, joten odota rauhassa, että päivitykset saadaan asennettua.

Kun päivitykset on asentuneet, niin asennetaan ohjelmat seuraavalla komennolla:
```shell
apt install -y -no-install-recommends virtualbox-qt vagrant ubuntu-desktop terminator
```
Tämä komento asentaa Virtualbox virtualisointiympäristön, vagrant työkalut, sekä graafisen käyttöliittymän ja sille terminaalin. Asennuksessa kestää taas jonkin aikaa, joten odota hetki.

## Käyttäjän luominen

Kun ohjelmat on asennettu, luodaan käyttäjä koteilan palvelimen pyörittämistä varten. Tämä tapahtuu seuraavalla komennolla `adduser koe`, joka luo uuden käyttäjän nimeltä koe. Komento pyytää sinua luomaan käyttäjälle salasanan, sekä antamaan listan muita tietoja, jotka voi jättää tyhjiksi.

Lopuksi anna komento `reboot`, jolloin järjestelmä käynnistyy uudestaan ja avaa graafisen käyttöliittymän.

## Koetilan palvelimen asentaminen

Koneen käynnistyttyä uudestaan kirjaudu sisään koe -käyttäjällä graafisesta kirjautumisikkunasta, jonka jälkeen paina ctrl + alt + t, joka avaa uuden terminaali-ikkunan.

Virtuaalipalvelimen asennusvaatimukset ja muut hienosäädöt voidaan suorittaa ajamalla terminaali-ikkunassa seuraavat komennot:
```shell
mkdir ~/ktp ~/ktp-jako
cd ~/ktp
curl -Ol http://static.abitti.fi/usbimg/qa/vagrant/Vagrantfile
cd ..
ln -s ~/ktp-jako ~/Desktop/kokeet
touch ~/startKTP.sh
chmod 744 ~/startKTP.sh
ln -s ~/startKTP.sh ~/Desktop/kaynnista_palvelin
```
Tässä loimme tarvittavat kansiot, latasimme vagrantfilen, sekä loimme työpöydälle pikakuvakkeen kokeiden kansiota ja palvelimen käynnistyskriptiä varten. 

Muokataan käynnistysskriptiä startKTP.sh avaamalla se teksieditorissa komennolla `nano ~/startKTP.sh`.
Laitetaan tiedoston sisällöksi seuraavat rivit:
```shell
#!/bin/sh
cd ~/ktp
vagrant up
```
Painetaan Ctrl+x, jonka jälkeen y ja enter tallentaaksemme tiedoston.

Käynnistetään palvelin komennolla `~/startKTP.sh`, jolloin vagrant aloittaa virtuaalikoneen lataamisen ja käynnistämisen. Tässä vaiheessa vagrant kysyy verkkokorttia johon liitytään, mutta voit antaa minkä tahansa kortin. Kun koetilan palvelin on auennut ikkunaan, sammuta se.

## Käytön hienosäätöä

Jatketaan edelleen järjestelmän säätämistä. Edelleen koe käyttäjällä avaa asetusvalikko vasemmalta palkista (ratassymboli). Sieltä valikosta käyttäjät kytketään automaattinen kirjautuminen käyttäjälle koe päälle, sekä valikosta kirkkaus ja näytön lukitus kytketään automaattinen lukitus pois päältä.

Kytketään vielä työpöydällä oleva kuvake kaynnista_palvelin suorittamaan automaattisesti kaksoisklikkauksella skripti startKTP.sh. Tämä tapahtuu komennolla:
```shell
gsettings set org.gnome.nautilus.preferences executable-text-activation launch
```

## Verkon konfigurointi

Seuraavaksi siirrä koneen verkkokaapeli abitti verkkoon kiinni. Paina ctrl+alt+F1 siirtyäksesi terminaali-istuntoon ja kirjaudu sisään järjestelmävalvojana. Nosta itsellesi taas sudo oikeudet komennolla: `sudo su`.

Kopioi vanha konfiguraatiotiedosto talteen komennolla:
```shell
cp /etc/network/interfaces /etc/network/interfaces.backup
```
Suorita komento `ip addr show` selvittääksesi järjestelmän käytössä olevien verkkokorttien
nimet. Mikäli koneessasi on kaksi verkkokorttia kiinni, saat seuraavanlaisen tulosteen:
```
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    link/ether 90:1b:0e:5c:12:45 brd ff:ff:ff:ff:ff:ff
    inet6 fe80::921b:eff:fe5c:1245/64 scope link 
       valid_lft forever preferred_lft forever
3: eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    link/ether ac:29:3a:db:8b:c9 brd ff:ff:ff:ff:ff:ff
    inet 192.168.0.2/24 brd 192.168.0.255 scope global eth1
       valid_lft forever preferred_lft forever
    inet6 fe80::ae29:3aff:fedb:8bc9/64 scope link 
       valid_lft forever preferred_lft forever
```

Otetaan ylös korttien nimet ja verkot mihin ne ovat kiinnitetty, jolloin saadaan seuraava taulukko:
1. `lo` -- local loopback verkkokortti
2. `eth0` -- Ylimääräinen verkkokortti
3. `eth1` -- Abittiverkon verkkokortti

Seuraavaksi avaa verkkokonfiguraatiotiedosto komennolla:
```shell
nano /etc/network/interfaces
```

Aukeava tiedosto näyttää jotakuinkin seuraavalta:
```
# This file describes the network interfaces available on your system
# and how to activate them. For more information, see interfaces(5).

source /etc/network/interfaces.d/*

# The loopback network interface
auto lo
iface lo inet loopback

# The primary network interface
auto eth0
iface eth0 inet dhcp
```

Muokkaa verkkokonfiguraatiotiedosto vastaamaan seuraavia asetuksia:
```
# This file describes the network interfaces available on your system
# and how to activate them. For more information, see interfaces(5).

source /etc/network/interfaces.d/*

# The loopback network interface
auto lo
iface lo inet loopback

#Not used adapters disabled
iface eth0 inet manual

#Exam network interface, no ip address given
auto eth1
allow-hotplug eth1
iface eth1 inet manual
pre-up ifconfig $IFACE up
pre-down ifconfig $IFACE down
```

Muokkauksen jälkeen sulje tiedosto painamalla ctrl+x, tämän jälkeen y ja lopuksi Enter tallentaaksesi tiedoston.

## Käytön aloittaminen

Käynnistetään tietokone uudestaan komennolla `reboot`, jolloin järjestelmä käynnistyy graafiseen käyttöliittymään ja kirjautuu sisään käyttäjällä koe. Nyt palvelimen pitäisi käynnistyä omaan ikkunaan kaksoisklikkaamalla kaynnista_palvelin -pikakuvaketta. Kokeita saa siirrettyä laittamalla ne työpöydällä olevaan kokeet kansioon.

# Opettajaohje

## Koetilan palvelimen käynnistys
Käynnistä tietokone painamalla virtanäppäintä, jos se ei ole jo käynnissä.

Käynnistä palvelin kaksoisklikkaamalla `kaynnista_palvelin` -pikakuvaketta. Käynnistymiseen voi kulua jonkin aikaa, mutta koetilan palvelin aukeaa omaan ikkunaansa. 

## Kokeiden siirto tikulta tietokoneelle
Liitä koetiedoston sisältävä USB-muistitikku tietokoneeseen. Siirrä koetiedosto kansioon `kokeet`, joka löytyy sekä työpöydältä, että tiedostoselaimen sivupalkista.

## Koetehtävien siirto koetilan palvelimelle
Valitse palvelinikkuna ja klikkaa nappia: `tuo uudet koetehtävät`, ja valitse tuomasi koetiedosto. Syötä purkukoodit ja käynnistä koe normaalisti palvelinikkunasta.

## Vastauksien siirto koetilan palvelimelta tikulle
Kokeen jälkeen paina: `siirrä koesuoritukset USB-muistille` ja tallenna ne. Siirrä vastaustiedoston kansiosta `kokeet` omalle usb-muistitikullesi.

## Koetilan palvelimen sulkeminen
Palvelinikkuna suljetaan painamalla sammutuspainiketta palvelinikkunan sisältä.

## Tietokoneen sulkeminen
Tietokonetta ei tarvitse yleensä sammuttaa. Tarvittaessa pyydä järjestelmän ylläpitäjää sammuttamaan palvelin.