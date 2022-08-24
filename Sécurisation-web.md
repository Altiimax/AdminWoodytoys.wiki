# Analyse de sécurité

*  Identification des risques
* Attaque DDOS<br>
Envoies de multiples requêtes aux serveur entravant sa gestion des requêtes reçues et le rendant incapable de fonctionner correctement.
* Vol d'information (Man in the Middle)<br>
Interception des données transitant sur le réseau lors d'une communication de A vers B.
*  Injection SQL<br>
Injecter dans une requête SQL un morceau non prévu par le système, souvent via l'envoi d'un formulaire permettant de modifier le contenu de la base de données ou de récupérer des données.

## Contre mesures

* Contre-mesures contrant les risques identifiés
<br> **DDoS**
<br> installation d'une couverture anti-DDos
<br> Mise en place d'un pare-feu 
<br> **Man in the middle**
<br> Sécurisation du traffic en hashant ou cryptant les données de manière asymétrique.
<br> **Injection SQL**
<br> Utiliser des procédures stockées à la place du SQL dynamique afin d’éviter l’injection SQL
<br>  Utiliser des comptes utilisateurs SQL à accès limité autant que possible
<br> Utiliser des requêtes SQL paramétrées : des requêtes à trous sont envoyées au serveur SQL qui les complétera à l’aide des paramètres qui lui sont envoyés.


* Choix des contre-mesures et justification. 
<br> **Https**
<br>Mise en place des certificats ssl pour nos sites web grâce à Certbot. Certbot fourni gratuitement des certificat ssl générer automatiquement depuis une API. LA conneion HHTPS permet de protéger le trafic entre le client et le serveur en évitent l'usurpation d'identité et ainsi le vol de données.
<br>**Injection SQL**
<br> Pour se protéger des injections sql, nous avons mis en place deux types d'utilisateurs avec des droits différent. L'utilisteur superAdmin à le droit en écriture et lecture et modification de la base de données et le l'utilisateur simple qui n'a que le droit de lire et ecrire dans les tables existantes.

* Identification des risques résiduels (non-couverts par des contre-mesures)

# Contre-mesures mises en place

Installation certbot pour apache pour la création de certificats ssl. Les packages étant déjà présent sur linux cela permet de faciliter la mise en place du service par une simple installation : 
- sudo apt install python3-certbot-apache
Ensuite on s'assure du bon fionctionnement de Certbot pour les serveurs apache
- sudo certbot --apache --agree-tos --preferred-challenges http -d kevvan.ephec-ti.be 


***

## Sources 
 * https://www.ovhcloud.com/fr/security/anti-ddos/ddos-definition/#:~:text=Une%20attaque%20par%20d%C3%A9ni%20de,la%20concurrence%20ou%20le%20profit.
 * https://www.oracle.com/fr/security/injection-sql-attaque.html
 * https://www.silicon.fr/avec-certbot-leff-veut-chiffrer-le-web-147466.html#:~:text=Certbot%20est%20un%20outil%20automatique,EFF%20(Electronic%20Frontier%20Foundation).
 * https://www.oracle.com/fr/cloud/ddos-attaque-deni-distribue/
 * https://www.digitaweb.com/blog/avantages-https-site-web#:~:text=Il%20assure%20%C3%A0%20la%20fois,'auteur%20de%20l'%C3%A9change.