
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

## 25/08/2022

Le serveur voip est configuré et les utilisateurs ont été créer pour chaque département.
# Organisation du travail

Description du mode de fonctionnement 

Pour ce Service François s'est occupé de la configuration du serveur VOIP et de la rédaction de la configuration sur le wiki.
Kevin s'est lui occupé de la documentation et de la sécurité.

