# Pràctica DNS amb BIND9 a Ubuntu Server
 
## Bloc 1. Preparar Ubuntu Server
 
### 1.1 Assignar el nom i comprovar les interfícies
 
Assignem el nom `nsl` al servidor.
 
```bash
sudo hostnamectl set-hostname nsl
```
 
![](./img/1.png)
 
Editem `/etc/hosts` per afegir el nom complet `nsl.serveis22.test`.
 
```bash
sudo nano /etc/hosts
```
 
![](./img/2.png)
 
Comprovem el nom, el nom complet, les interfícies i la ruta per defecte.
 
```bash
hostname
hostname -f
ip -br address
ip route
```
 
![](./img/3.png)
 
### 1.2 Configurar una IP estàtica
 
Editem el fitxer Netplan per assignar la IP estàtica `192.168.2.22/24` a `enp0s3`.
 
```bash
sudo nano /etc/netplan/50-cloud-init.yaml
```
 
![](./img/4.png)
 
Validem i apliquem la configuració de xarxa.
 
```bash
sudo netplan generate
sudo netplan try
```
 
![](./img/5.png)
 
## Bloc 2. Instal·lar i protegir BIND9
 
### 2.1 Instal·lació
 
Actualitzem la llista de paquets.
 
```bash
sudo apt update
```
 
![](./img/6.png)
 
Actualitzem els paquets instal·lats.
 
```bash
sudo apt upgrade
```
 
![](./img/7.png)
 
Instal·lem BIND9 i les eines de diagnosi.
 
```bash
sudo apt install bind9 bind9-utils dnsutils
```
 
![](./img/8.png)
 
### 2.2 Limitar les consultes i establir el reenviador absolut
 
Configurem l'ACL, la recursió limitada a la xarxa local i el reenviador `8.8.8.8`.
 
```bash
sudo nano /etc/bind/named.conf.options
```
 
![](./img/9.png)
 
Comprovem la sintaxi, reiniciem BIND9 i verifiquem que està actiu.
 
```bash
sudo named-checkconf
sudo systemctl restart bind9
sudo systemctl status bind9
```
 
![](./img/10.png)
 
Consultem un domini extern al BIND local.
 
```bash
dig @127.0.0.1 google.com A
```
 
![](./img/11.png)
 
**CAPTURA 1 — Identitat, xarxa i reenviament absolut:** captures 3 i 11.
 
## Bloc 3. Crear les zones directa i inversa
 
### 3.1 Declarar les zones
 
Creem el directori dels fitxers de zona.
 
```bash
sudo mkdir -p /etc/bind/zones
```
 
![](./img/12.png)
 
Declarem la zona directa i la inversa com a primàries.
 
```bash
sudo nano /etc/bind/named.conf.local
```
 
![](./img/13.png)
 
### 3.2 Crear el fitxer de zona directa
 
Creem el fitxer de zona directa amb els registres SOA, NS, A i CNAME.
 
```bash
sudo nano /etc/bind/zones/db.serveis22.test
```
 
![](./img/14.png)
 
### 3.3 Crear el fitxer de zona inversa
 
Creem el fitxer de zona inversa amb els registres PTR.
 
```bash
sudo nano /etc/bind/zones/db.192.168.2
```
 
![](./img/15.png)
 
### 3.4 Validar i provar les zones
 
Comprovem la configuració general de BIND.
 
```bash
sudo named-checkconf
```
 
![](./img/16.png)
 
Validem el fitxer de la zona inversa.
 
```bash
sudo named-checkzone 2.168.192.in-addr.arpa /etc/bind/db.192.168.2
```
 
![](./img/17.png)
 
Comprovem que es carreguen les zones declarades.
 
```bash
sudo named-checkconf -z
```
 
![](./img/18.png)
 
Reiniciem BIND9 i revisem l'estat i els registres del servei.
 
```bash
sudo systemctl restart bind9
sudo systemctl status bind9
```
 
![](./img/19.png)
 
Consultem el registre A del servidor `nsl`.
 
```bash
dig @192.168.2.22 nsl.serveis22.test A
```
 
![](./img/20.png)
 
Consultem l'àlies `server`.
 
```bash
dig @192.168.2.22 server.serveis22.test A
```
 
![](./img/21.png)
 
Consultem el registre A de la passarel·la `gw`.
 
```bash
dig @192.168.2.22 gw.serveis22.test A
```
 
![](./img/22.png)
 
Consultem el registre A del `client`.
 
```bash
dig @192.168.2.22 client.serveis22.test A
```
 
![](./img/23.png)
 
Consulta inversa de la IP del servidor.
 
```bash
dig @192.168.2.22 -x 192.168.2.22
```
 
![](./img/24.png)
 
Consulta inversa de la IP del client.
 
```bash
dig @192.168.2.22 -x 192.168.2.226
```
 
![](./img/25.png)
 
Consultem el SOA de la zona pròpia sense recursió.
 
```bash
dig @192.168.2.22 serveis22.test SOA +norecurse
```
 
![](./img/26.png)
 
**CAPTURA 2 — Zones directa i inversa:** captures 14 a 26.
 
## Bloc 4. Configurar la zona secundària i les transferències
 
### 4.1 El teu servidor com a secundari de waytoit.test
 
Declarem la zona `waytoit.test` com a secundària, amb primari `192.168.2.254`.
 
```bash
sudo nano /etc/bind/named.conf.local
```
 
![](./img/27.png)
 
Validem la configuració i recarreguem BIND.
 
```bash
sudo named-checkconf -z && sudo rndc reload
```
 
![](./img/28.png)
 
Comprovem la ruta cap al servidor primari.
 
```bash
ip -4 route get 192.168.2.254
```
 
![](./img/29.png)
 
Consultem el SOA de `waytoit.test` sense recursió.
 
```bash
dig @192.168.2.22 waytoit.test SOA +norecurse
```
 
![](./img/30.png)
 
Repetim la consulta del SOA per TCP.
 
```bash
dig @192.168.2.22 waytoit.test SOA +norecurse +tcp
```
 
![](./img/31.png)

