# Xvfb ja x11vnc systemd palveluiksi Ubuntu server 16.04 LTS käyttöjärjestelmällä. 
## Vaatimukset
Nämä ohjeet ovat Ubuntu server 16.04 LTS käyttöjärjestelmälle. Tarvitset ylläpitäjän oikeudet, sekä pääsyn komentoriville joko ssh:n läpi tai näytön ja näppäimistön avulla.

## Asennus

Päivitä järjestelmä suorittamalla komento:
```shell
sudo apt update && sudo apt upgrade
```

Asennetaan Xvfb ja x11vnc. Voit ohittaa tämän vaiheen, mikäli olet asentanut ne aikaisemmin.
```shell
sudo apt install xvfb x11vnc
```

Siirrytään kotihameistoon ja ladataan palvelukonfiguraatiotiedostot:
```shell
cd ~
wget https://raw.githubusercontent.com/OpaL2/Headless-tikuton-ktp/master/src/ubuntu_server_16_04_LTS/Xvfb.service
wget https://raw.githubusercontent.com/OpaL2/Headless-tikuton-ktp/master/src/ubuntu_server_16_04_LTS/x11vnc.service
```

Siirretään ladatut tiedostot systemd:n alle ja annetaan niille suoritusoikeudet:
```shell
cd ~
sudo mv Xvfb.service /lib/systemd/system/
sudo mv x11vnc.service /lib/systemd/system/
sudo chmod +x /lib/systemd/system/Xvfb.service
sudo chmod +x /lib/systemd/system/x11vnc.service
```

Linkitetään tiedostot systemd:n suoritushakemistoon:
```shell
cd /etc/systemd/system/
sudo ln -s /lib/systemd/system/Xvfb.service Xvfb.service
sudo ln -s /lib/systemd/system/x11vnc.service x11vnc.service
```

Lopuksi annetaan näille palveluille lupa käynnistyä uudelleenkäynnistyksen yhteydessä:
```shell
cd /etc/systemd/system/
sudo systemctl enable Xvfb.service
sudo systemctl enable x11vnc.service
```

Nyt voit uudelleenkäynnistää järjestelmän ajamalla komennon `sudo reboot`, jolloin Xvfb ja x11vnc käynnistyvät automaattisesti taustalla.

Mikäli olit konfiguroinut järjestelmän tämän wikin Ubuntu Server 16.04 LTS ohjeilla, poista kotihakemistosta startXVNCservice.sh skripti komennoilla:
```shell
cd ~
rm startXVNCservice.sh
```