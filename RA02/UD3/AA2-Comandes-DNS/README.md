# AA2-Comandes-DNS

# Pràctica de consultes DNS i mDNS



## 1. Consulta la IP de la pàgina www.xtec.cat. Comprova que la resposta és no-autoritativa.

**Explicació:**  
La petició torna l'adreça IP 83.247.151.214. El missatge Non-authoritative answer vol dir que la dada no s'ha obtingut directament del servidor DNS autoritatiu del domini, sinó de la memòria cau o del servidor DNS al qual s'ha fet la consulta.

![](./img/1.png)

**Comanda:**
```bash
nslookup www.xtec.cat
```

## 2. Fes una consulta usant el servidor de Google 8.8.8.8 per conèixer el NS (servidor de noms) del domini upf.edu.

**Explicació:**  
Es fa servir el servidor DNS obert de Google (8.8.8.8) per demanar els registres NS corresponents al domini upf.edu. El resultat llista els servidors de noms ns1.upf.edu, ns6.upf.edu, ns3.upf.edu i ns2.upf.edu. Es tracta d'una resposta no autoritativa ja que s'ha obtingut a través de Google DNS en lloc d'interrogar directament un servidor autoritatiu de la UPF.

![](./img/2.png)


**Comanda:**
```bash
nslookup -type=NS upf.edu 8.8.8.8
```

## 3. Fes la consulta usant un dels servidors de noms de upf.edu de la pàgina www.upf.edu. Comprova com ara la resposta sí és autoritativa.

**Explicació:**  
La petició es dirigeix directament cap al servidor ns1.upf.edu, vist en el pas previ. El resultat indica que www.upf.edu apunta mitjançant un registre CNAME a www.upf.edu.cdn.cloudflare.net, tot i que el servidor contesta amb REFUSED en mirar de resoldre'l. Així doncs, la captura no acredita una resposta autoritativa vàlida, sinó que reflecteix que el servidor ha denegat la sol·licitud.

![](./img/3.png)

**Comanda:**
```bash
nslookup www.upf.edu ns1.upf.edu
```

## 4. Consulta els dominis de correu de upf.edu.

**Explicació:**  
La petició sol·licita els registres MX associats al domini upf.edu. Aquesta informació determina quins servidors gestionen l'entrada del correu electrònic d'aquest domini. A la imatge es veuen diferents servidors de Google —entre els quals ALT4.ASPMX.L.GOOGLE.COM i ASPMX.L.GOOGLE.COM— juntament amb els seus valors de prioritat.

![](./img/4.png)

**Comanda:**
```bash
nslookup -type=MX upf.edu
```

## 5. Comprova que usant el servidor de noms de la UPF no pots fer una consulta del domini escolapia.cat.

**Explicació:**  
La petició es tramet al servidor DNS ns1.upf.edu amb l'objectiu d'obtenir dades sobre el domini escolapia.cat. La sortida retorna REFUSED, cosa que significa que el servidor denega la sol·licitud i no resol el domini. Aquest comportament s'ajusta al que s'espera en aquest punt.

![](./img/5.png)

**Comanda:**
```bash
nslookup escolapia.cat ns1.upf.edu
```

## 6. Mostra el registre SOA del domini escolapia.cat.

**Explicació:**  
La petició exhibeix el registre SOA corresponent al domini escolapia.cat. A la imatge s'aprecia que el servidor primari és dns1.nominalia.com i que el contacte del responsable figura com a root.dns1.nominalia.com. A més, s'hi detallen el número de sèrie de la zona juntament amb els paràmetres de refresc, reintent, caducitat i TTL mínim.

![](./img/6.png)

**Comanda:**
```bash
nslookup -type=SOA escolapia.cat 8.8.8.8
```

## 7. Fes una consulta mDNS entre dues màquines virtuals.


**Explicació:**
Des de l'equip ServerAitor s'envia un ping cap al nom local smx-laptop02.local. Aquest nom es tradueix a la IP 192.168.56.106 i arriben respostes correctament, la qual cosa confirma que la resolució mDNS entre ambdues màquines virtuals està operativa.

![](./img/7.png)

**Comanda de prova:**
```bash
ping smx-laptop02.local
```