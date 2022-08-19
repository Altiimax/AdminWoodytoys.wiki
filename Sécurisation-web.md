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
<br>Mise en place des certificats ssl pour nos sites web grâce à Certbot. Certbot fourni gratuitement des certificat ssl générer automatiquement depuis une API.
<br>**Injection SQL**
<br> Pour se protéger des injections sql, nous avons mis en place deux types d'utilisateurs avec des droits différent. L'utilisteur superAdmin à le droit en écriture et lecture et modification de la base de données et le l'utilisateur simple qui n'a que le droit de lire et ecrire dans les tables existantes.

* Identification des risques résiduels (non-couverts par des contre-mesures)


# Contre-mesures mises en place

Liste des contre-mesures réellement mises en place sur les VPS et leur configuration (Fail2Ban, Firewall etc.) + état des lieux de leur fonctionnement.  


***
* 
Liens 
https://www.oracle.com/fr/security/injection-sql-attaque.html