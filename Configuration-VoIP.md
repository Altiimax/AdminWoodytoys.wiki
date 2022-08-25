
# Workflow de développement
On crée un dossier etc qui contiendra les fichiers pour paramétriser le serveur Asterisk VoIP

* extensions.conf : Contient la configuration pour les différents départements, les numéros pris en compte pour chacun et la priorité.
* sip.conf : Contient la configuration générale du serveur, son ip, port d'écoute.
* users.conf : Pemet de créer des utilisateurs et leurs donner les accès désiré.
voicemail.conf : Fichier de configuration requis pour l'ajout d'un système de messagerie.

Création du fichier Docker contenant la commandea pour installer Asterisk
* RUN apt-get install -y asterisk

On ouvre les différents ports:
* EXPOSE 5060/udp
* EXPOSE 16384/udp
* EXPOSE 16385/udp
* EXPOSE 16386/udp
* EXPOSE 16387/udp
* EXPOSE 16388/udp
* EXPOSE 16389/udp
* EXPOSE 16390/udp
* EXPOSE 16391/udp
* EXPOSE 16392/udp
* EXPOSE 16393/udp
* EXPOSE 16394/udp

On copie le contenu du dossier etc vers l'emplacement d'Asterisk
* COPY etc/*.conf /etc/asterisk/

# Etat d'avancement et de fonctionnement du prototype

## Service 1 : 

Configuré et testé, documentation encore à faire

## Service 2 : 

Configuré, mais bug en cours de résolution : Les utilisateurs internes ne peuvent pas utiliser le service.  

## Service 3 : 

En cours de configuration

Etc. 

# Organisation du travail

Description du mode de fonctionnement 

## Bilan 1 au XX/XX 

Qu'est ce qui fonctionne dans notre méthode de travail?  Qu'est ce qui ne fonctionne pas?  Que modifie-t'on pour la suite

## Bilan 2 au XX/XX 

Qu'est ce qui fonctionne?  Qu'est ce qui ne fonctionne pas?  Les mesures prises la dernière fois sont-elles efficaces?  Que modifie-t'on pour la suite

Etc.  

