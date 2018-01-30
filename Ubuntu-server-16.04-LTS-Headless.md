# Abitin tikuton koetilan palvelin

Tässä ohjeessa käydään läpi tikuttoman koetilan palvelimen asentaminen etäkäytettävään palvelimeen, jossa ei ole kiinni näyttöä tai näppäimistöä. Etähallinta toteutetaan ssh:n ja VNC:n avulla.

Ohjeet vaativat jossain määrin tietoteknistä osaamista ja verkkoteknologian ymmärrystä.

## Laitteisto

PC kone 2:lla verkkokortilla. Näyttö ja näppäimistö tarvitaan asennusvaiheessa. Koneen muut spesifikaatiot riippuvat YTL:n ohjeista, mutta yleensä quad core -prosessori ja 16 Gt keskusmuistia riittää hyvin.

## Käyttöjärjestelmän ja ohjelmistojen asennus

Käyttöjärjestelmäksi asennetaan [Ubuntu server 16.04 LTS](http://releases.ubuntu.com/16.04/ubuntu-16.04.3-server-amd64.img) ja asennuvaiheessa asennetaan seuraavat ohjelmistot:
* Standard system utilities
* OpenSSH
* Samba file server

Ohjeita Ubuntu serverin asentamiseen saat [Ubuntun sivuilta](https://tutorials.ubuntu.com/tutorial/tutorial-install-ubuntu-server#0).

Käyttöjärjestelmän asennuksen jälkeen tietokone käynnistyy terminaalinäkymään. Serveriasennus ei sisällä graafista käyttöliittymää. Syötä asennusvaiheessa luomasi käyttäjätilin nimi, ja paina enteriä. Tämän jälkeen sinulta kysytään tilin salasanaa. Salasanan antamisen jälkeen paina taas enteriä. 

Asennuksen jälkeen päivitetään järjestelmä suorittamalla seuraava komento:
```shell
sudo apt update && sudo apt upgrade
```
Järjestelmä pyytää sinulta salasanaasi koska `sudo` avainsana suorittaa päivityskomennot root -käyttäjänä, eli järjestelmän pääkäyttäjänä. Lisäksi sinua pyydetään hyväksymään päivitykset. Hyväksymispyynnön kohdalla anna järjestelmälle syöte `y` ja paina enteriä.

Kun järjestelmä on päivittänyt asennetaan `apt` -työkalulla tarvittava ohjelmistot:
```shell
sudo apt install vagrant virtualbox-qt xvfb x11vnc
```

Käyttöjärjestelmä pyytää sinua taas hyväksymään asennukset.

## Verkon konfigurointi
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
2. `eth0` -- Etäkäyttöverkon verkkokortti
3. `eth1` -- Abittiverkon verkkokortti

Seuraavaksi avaa verkkokonfiguraatiotiedosto komennolla:
```shell
sudo nano /etc/network/interfaces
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

# Control network interface
auto eth0
iface eth0 inet static
address <palvelimen hallintaverkon ip osoite>
netmask <hallintaverkon aliverkon peite>
broadcast <hallintaverkon yleislähetysosoite>
gateway <hallintaverkon reitittimen ip osoite>

up ip route add default via <hallintaverkon reitittimen ip osoite>
down ip route del default via <hallintaverkon reitittimen ip osoite>

#Exam network interface, no ip address given
auto eth1
allow-hotplug eth1
iface eth1 inet manual
pre-up ifconfig $IFACE up
pre-down ifconfig $IFACE down
```

Muokkauksen jälkeen sulje tiedosto painamalla ctrl+x ja tämän jälkeen y tallentaaksesi tiedoston.

Lisätään vielä nimipalvelinasetukset koetilan palvelimelle. Nämä joudutaan laittamaan käsin, koska määrittelimme koneelle kiinteän ip osoitteen etäkäyttöä varten. Mikäli näitä ei määrittele, järjestelmä ei pysty selvittämään url:n takana olevaa palvelinta.

 Avaa asetustiedosto komennolla:
```shell
sudo nano /etc/resolvconf/reslov.conf.d/base
```
Tämä avaa tyhjän tiedoston. Lisätään tiedostoon rivit:
```
nameserver 8.8.8.8
nameserver 8.8.4.4
```

Taas sulje ja tallenna tiedosto painamalla ctrl+x ja y.

Nyt käynnistä järjestelmä uudestaan komennolla:
```shell
sudo reboot
```

Mikäli verkko on oikein kofiguroitu, ja asensit ssh:n käyttöjärjestelmän yhteydessä voit ottaa etähyteyden ssh:n avulla käyttäen koepalvelimen hallintaverkon ip-osoitetta.

Mac ja Linux -koneilta ssh yhteyden saa antamalla terminaaliin (MacOS:ssä nimellä Pääte, löytyy apuohjelmien alta) komennon:
```
ssh <käyttäjätunnus>@<palvelimen ip osoite>
```

Windows -järjestelmän kanssa tarvitaan erillinen ssh -työkalu yhteyden muodostamiseksi. Esimerkiksi [Putty](http://www.putty.org/), johon löytyy käyttöohjeita [täältä](https://www.ssh.com/ssh/putty/windows/).

## SSH -yhteysasetusten konfigurointi
Avaa ssh:n konfiguraatiotiedosto komennolla `sudo nano /etc/ssh/sshd_config`

Etsi ja muokkaa tai tarvittaessa lisää seuraavat rivit konfiguraatiotiedostoon. Mikäli rivi alkaa # -merkillä, se tulkitaan kommentiksi. Tarvittaessa voit poistaa # -merkin rivin alusta.
```
ListenAddress <palvelimen hallintaverkon ip osoite>

PermitRootLogin no
```
Tässä asetettiin ssh -palvelu kuuntelemaan vain hallintaverkkoa ja kiellettiin sisäänkirjautuminen ssh:n yli root -käyttäjänä.

Saattaaksemme muutokset voimaan käynnistetään ssh -palvelu uudestaan komennolla:
```
sudo service sshd restart
```
## Palomuurin konfigurointi ufw:n avulla
Rakennetaan palomuuri palvelimelle ajamalla seuraavat komennot:
```
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow in on eth0 to any app OpenSSH
sudo ufw allow in on eth0 to any app Samba
```
Tässä kiellettiin oletuksena sisääntuleva liikenne, sekä salliittiin ulosmenevä liikenne. Lisäksi sallittiin sisäänpäin ssh ja samba palvelut hallintaverkon adapterilla. Palomuurissa ei tarvitse erikseen sallia koeverkon adapterille mitään portteja, koska paketit ohjataan suoraan virtuaalikoneelle, joka pyörittää koetilan palvelinta. 

Laitetaan palomuuri päälle komennolla:
```
sudo ufw enable
```

Tällä hetkellä yhteys samba ja ssh palveluihin sallitaan kaikista yhteysosoitteista. Tarvittaessa voidaan tehdä tietenkin myös rajoittavampi palomuuri vaihtamalla OpenSSH:n ja Samba:n sallivista komennoista parametri `any` johonkin sopivaan ip-osoitteeseen tai lohkoon.


## Tikuttoman KTP:n asennus

Asennetaan tikuton ktp ja käynnistysskripti ajamalla seuraavat komennot:
```shell
mkdir ~/ktp ~/ktp-jako && cd ~/ktp
wget http://static.abitti.fi/usbimg/qa/vagrant/Vagrantfile
cd ~
wget https://raw.githubusercontent.com/OpaL2/Headless-tikuton-ktp/master/src/ubuntu_server_16_04_LTS/startKTP.sh
chmod +x ~/startKTP.sh
```

## VNC -etäkäyttöyhteyden rakentaminen
Konfiguroidaan VNC -etäkäyttöyhteys käynnistymään automaattisesti järjestelmän käynnistyksen yhteydessä.

Siirrytään kotihakemistoon ja ladataan palvelukonfiguraatiotiedostot:
```shell
cd ~
wget https://raw.githubusercontent.com/OpaL2/Headless-tikuton-ktp/master/src/ubuntu_server_16_04_LTS/Xvfb.service
wget https://raw.githubusercontent.com/OpaL2/Headless-tikuton-ktp/master/src/ubuntu_server_16_04_LTS/x11vnc.service
```

Siirretään ladatut tiedostot systemd:n alle ja annetaan niille suoritusoikeudet:
```shell
sudo mv Xvfb.service /etc/systemd/system/
sudo mv x11vnc.service /etc/systemd/system/
sudo chmod +x /etc/systemd/system/Xvfb.service
sudo chmod +x /etc/systemd/system/x11vnc.service
```

Lopuksi annetaan näille palveluille lupa käynnistyä uudelleenkäynnistyksen yhteydessä:
```shell
sudo systemctl enable Xvfb.service
sudo systemctl enable x11vnc.service
```

Käynnistä VNC -palvelu ajamalla komennot:
```
sudo service Xvfb start
sudo service x11vnc start
```

Nyt etäkoneelta tunneloi ssh:n avulla tunneloi palvelinkoneen portti 5900 etähallintakoneen porttiin 5900. Linux ja Mac -koneilla tämä voidaan suorittaa ajamalla etähallintakoneella komentorivikomento:
```
ssh -L 5900:localhost:5900 <käyttäjänimi>@<palvelimen ip osoite>
```
Windows -tietokoneissa tutustu [Puttyn ohjeisiin](https://www.ssh.com/ssh/putty/windows/#sec-Tunneling-options).

Nyt voit avata etähallintakoneella VNC -yhteyden osoitteeseen localhost, jolloin saat yhteyden palvelimen VNC -ohjelmistoon. Huomioi, että ssh yhteys, joka teki porttitunneloinnin tulee pitää auki koko VNC session ajan.

VNC ohjelmistoja ovat esimerkiksi RealVNC, joka on saatavilla kaikille yleisille koneille.

Mikäli kaikki on mennyt oikein tulisi VNC -ohjelmiston avata musta ruutu etäyhteyden merkiksi. VNC -ohjelmisto antaa todennäköisesti varoituksen, että yhteys on salaamaton. Varoituksen voi jäättää huomioimatta, koska ssh yhteys salaa VNC:n yli tapahtuvan liikenteen.

Tällä konfiguroinnilla VNC -palvelin käynnistyy automaattisesti uudelleenkäynnistyksen yhteydessä.

## Tikuttoman KTP:n käyttö

Kun VNC -palvelu on päällä palvelimella (etähallintakoneen ei tarvitse muodostaa VNC yhteyttä vielä tässä vaiheessa), suorita palvelimen käynnistysskripti komennolla:
```shell
~/startKTP.sh
```

Palvelin käynnistää itsensä VNC:n läpi saatavalle ruudulle. Ensimmäisellä käynnistyskerralla käynnistyminen vie aikaa n. 20 min, koska palvelin lataa itsensä verkon kautta, mutta seuraavilla kerroilla tämä tapahtuu huomattavasti nopeammin. Käynnistyksen yhteydessä kysytään verkkokorttia, josta valitaan koeverkkoon yhdistetty kortti. Kortti on käynnistetty automaattisesti tietokoneen käynnistymisen yhteydessä, joten siitä ei tarvitse erikseen huolehtia.

## KTP:n koe- ja vastauskansion jakaminen samba -tiedostojakopalvelimen avulla

Tikuton KTP käyttää asennusvaiheessa luotua ktp-jako -kansiota muistitikun tilalla. Etäkäyttöä varten jaetaan tämä kansio samba tiedostonjakopalvelun avulla, joka asennettiin asennuksen yhteydessä. Samba -tiedostonjakopalvelu näkyy kaikilla samassa verkossa olevilla koneilla verkkolevynä.

Aloitetaan avaamalla samban konfiguraatiotiedosto komennolla:
```shell
sudo nano /etc/samba/smb.conf
```

Mikäli samba on asennettuna tämä avaa pitkän konfiguraatiotiedoston. Ensimmäisenä muokataan tiedostosta osiota Networking, johon tehdään seuraavat muutokset:
```
intefaces = 127.0.0.0/8 eth0

bind interfaces only = yes
```

Näiden rivien muokkaamisen jälkeen lisää tiedoston loppuun seraavat rivit:
```
[Abitti_KTP]
path = /home/<käyttäjänimi>/ktp-jako
valid users = <käyttäjänimi>
read only = no
```

Nyt sulje ja tallenna muokattu tiedosto.

Asetustiedoston muokkaamisen lisäksi tulee käyttäjästä tehdä erikseen samba -käyttäjä. Tämä tapahtuu komennolla:
```
smbpasswd -a <käyttäjänimi>
```

Lopuksi käynnistetään samba -tiedostojakopalvelu uudestaan komennolla:
```shell
sudo service smbd restart
```

Nyt etähallintakoneen pitäisi nähdä palvelinkoneen jaettu kansio, joka taas näkyy koetilan palvelimen muistitikkuna usb1.
