# Installation & Configuration

Création Dockerfile, contient les commandes pour installaion et configation du dns
<br>
Installation du service bind 9 et configuration
* RUN apt update && apt upgrade -y && apt install bind9 -y

Copie des fichiers de configuration locale vers les dossiers correspondant sur le vps
<br>
* COPY named.conf.options /etc/bind/
* COPY named.conf.default-zones /etc/bind/
* COPY named.conf.local /etc/bind/
* COPY named.conf /etc/bind/
* COPY db.local.kevin.ephec-ti.be /etc/bind/
* COPY db.kevin.ephec-ti.be /etc/bind/

Activation du port d'écoute 53
<br>
* EXPOSE 53

* named.conf.local
<br>
* named.conf.options
<br>
* named.conf.default-zones
<br>
* named.conf 
<br>
* db.local.kevin.ephec-ti.be
<br>
* db.kevin.ephec-ti.be


Voici les fonctionnalités qui fonctionnent : 

- Fonctionnalité 1
- Fonctionnalité 2
- ... 

Ne fonctionnent pas : 

- Fonctionnalité X : Accès refusés aux clients internes.  Message de log : <..... >.  Pistes suivies : <........ >
