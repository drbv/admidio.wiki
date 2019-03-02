Ziel ist die installation einer lokalen Entwicklngsumgebung.

# Ubuntu 18.04

## Software installieren

Zuerste werden die notwendingen Pakte installiert:
* MySQL
* Apache
* PHP 7

```
sudo apt-get -y install mysql-server mysql-client apache2 php7.2 libapache2-mod-php7.2 php7.2-xml php7.2-mysql
sudo phpenmod mysqli
sudo service apache2 restart
```

## Datenbank konfigurieren

Als nächstes sichern wir unsere MySQL-Datenbank ab und erstellen ein Passwort. Dazu gibt es bereits ein fertiges Script:

```
sudo mysql_secure_installation
```

Antworte bei alles Fragen mit Ja und vergebe ein vernünftiges Passwort, welches du dir merkst.

Als nächstes installiern wir die admidio resourcen vom GitHub Repository im Verzeichnis `/var/www/html`:

## Quellcode auschecken

```
chown dein_benutzername:dein_benutzername /var/www/html
cd /var/www/html
sudo rm index.html
git clone ...
```

## Admidio Konfigurieren
Admidio-Konfiguration anpassen:
```
cp config_example.php config.php
cp adm_program/system/drbv_database_example.php adm_program/system/drbv_database.php
```

```
sudo su
cat <(echo "SET FOREIGN_KEY_CHECKS=0;") * | mysql -u root
```
