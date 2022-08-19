#  Sécurisation

## Identification des risques

* Cache poisoning<br>
Le cache poisonning  permet à un hacker de rediriger les utilisateurs vers un faux site web ressemblant ou identique au site web réel. 
Ce risque peut causer le fait que l'utilisateur ne sera pas correctement redirigé vers le bon site, mais aussi du phishing (récupération de données personnelles)si l'utilisateur interagit avec ce site frauduleux.

* Spoofing<br>
Le spoofing correspond à un hacker se fasse passer pour le DNS en récupérant le numéro d'identification de la requête DNS en écoutant le réseau. En récupérant le numéro de la requête il envoie une réponse au client avant le DNS, le client utilise alors l'adresse ip du hacker.

* DDoS<br>
Déni de service en innondant le serveur de requête DNS rendant le serveur inaccessible par les vrais clients.

## Attaque par amplification DNS

Les attaques par amplification DNS renforcent les attaques de déni de service distribuées (DDoS).

Envoies de multiples requêtes au serveur entravant sa gestion des requêtes et donc le rendre incapable de fonctionner correctement. Ceci cause une surcharge et provoque des ralentissements au niveau de la victime.

Les attaques DDoS sont réalisés par l'intermédiaire de Botnet, c'est à dire des ordinateurs  qui sont infecté mais ne sont pas la cible de l'attaque, ils ont utilisé pour envoyer des requêtes vers d'autres systèmes et services.
En répondant, ces systèmes et services vont envoyer du trafic encore plus important vers la victime.
La victime sera alors plus gravement touchée. 

## Attaque DDoS

Une attaque DDoS est une attaque dans laquelle utilise un réseau d'ordinateurs infectés par un logiciel afin d'envoyer une grande quantité de trafic vers une cible. Cela cause donc une surcharge et des ralentissements au niveau de la victime.

#  Contre-mesures contrant les risques identifiés

## Contre-mesures globale

* Mettre à jour régulièrement Bind

## DNS Cache Poisoning et spoofing

* Mettre à jour régulièrement le service, dans notre cas Bind9
* La diminution des TTL
* Suppression régulière des caches DNS
* Configuration de DNSSEC

## Attaque par amplification DNS

* Configuration d'un firewall permettant de reconnaitre les attaques DDoS
* Héberger le service sur plusieurs serveurs et faire du node balancing de manière à ce que si un serveur est surchargé un autre prend le relai (redondance)

## Attaque DDoS

* Filtrage anti-DDoS
* DNSSEC

#  Choix des contre-mesures et justification.

## Sécurisation des VPS

* Fail2ban
* Authentification par clef ssh
* Mettre à jour régulièrement le contenu du VPS

## sécurisation BIND9

### Dans le fichier named.conf

* Empêcher le transfert de zone

`allow-transfer { none; };`

* Empêcher la récursion

`allow-recursion { none; };
 recursion no;`

## Configuration DNSSEC [5]

1. Création de 2 clés grâce à dnssec-keygen:
` dnssec-keygen -a RSASHA256 -b 2048 -f KSK mes-a1.ephec-ti.be`

On peut renommer les fichiers généré en : 
* mes-a1.ephec-ti.ksk.key
* mes-a1.ephec-ti.ksk.private

`dnssec-keygen -a RSASHA256 -b 1280 NOM_DE_DOMAINE`
On peut renommer les fichiers généré en : 
* NOM_DE_DOMAINE.zsk.key
* NOM_DE_DOMAINE.zsk.private

2. On active dnssec dans le fichier de configuration named.conf

`dnssec-enable yes;`

`dnssec-validation auto;`

3. on inclut les 2 fichiers .key qui ont été créé dans le fichier de zone mes-a1.ephec-ti.be

`$INCLUDE [nom de la clef ksk].key`
`$INCLUDE [nom de la clef zsk].key`

4. Signer la zone DNS

 `dnssec-signzone -o [nom de la zone] -N INCREMENT -t -k [clefksk] Nom_DE_DOMAINE.be [clefzsk]`

Cette commande va créer un fichier qui s'appellera "Nom_DE_DOMAINE.be.signed".

5. Ajouter le fichier signé dans la configuration de zone dans le fichier named.conf

file “NOM_DE_DOMAINE.signed”;

6. Test grâce à dns lookup tools avec l'option DNSKEY (https://mxtoolbox.com/SuperTool.aspx)

# Sources:

* https://blog.nameshield.com/fr/2017/09/06/3-attaques-dns-plus-communes-combattre/#:%7E:text=L’empoisonnement%20DNS%20survient%20lorsque,la%20machine%20de%20chaque%20utilisateur.

* https://www.informatique-mania.com/securite/les-principaux-types-dattaques-dns-et-comment-les-empecherslug/

* https://www.ionos.fr/digitalguide/serveur/securite/dns-spoofing/

* https://fr.acervolima.com/types-d-attaques-dns-et-tactiques-de-securite/

* https://www.afnic.fr/wp-media/uploads/2021/01/DNS-types-dattaques-et-techniques-de-se%CC%81curisation.pdf

* https://blog.apnic.net/2019/05/23/how-to-deploying-dnssec-with-bind-and-ubuntu-server/

* https://doc.ubuntu-fr.org/fail2ban

* https://www.tecmint.com/disable-or-enable-ssh-root-login-and-limit-ssh-access-in-linux/