
# Workflow de développement

Création du Dockerfile 
Mise à jour et installation des services
<br>
* RUN apt-get update && apt-get -y upgrade
* RUN apt-get install -y rsyslog
* RUN apt-get install -y postfix
* RUN apt-get install -y dovecot-imapd dovecot-pop3d

On copie les fichiers contenant les configuration pour Postfix vers le dossier correspondant
<br>
* COPY etc/postfix/main.cf /etc/postfix/main.cf
* COPY etc/postfix/master.cf /etc/postfix/master.cf


* On copie les fichiers contenant les configuration pour dovecot vers le dossier correspondant
<br>
* COPY etc/dovecot/conf.d/* /etc/dovecot/conf.d/
* COPY etc/dovecot/dovecot.conf /etc/dovecot/dovecot.conf

* On copie dans le dossier de configuration la liste des utilisateurs et on exécute celui ci
<br>
* COPY users /users
* RUN newusers /users
* RUN rm /users

* On copie dans le dossier de configuration le fichier host contenant les informations nécessaire au fonctionnement du serveur mail
<br>
* COPY etc/hosts /etc/hosts

* ouverture des ports d'écoute nécessaire au serveur mail
<br>
EXPOSE 456
SMTP:
<br>
EXPOSE 25
SMTP (STARTTLS for encryption):
<br>
EXPOSE 587
POP3:
<br>
EXPOSE 110
SSL-POP (encrypted):
<br>
EXPOSE 995
MAP:
<br>
IMAP (encrypted):
<br>
EXPOSE 993

# Etat d'avancement et de fonctionnement du prototype

* 22/08/2022
<br>
Service configuré 

# Organisation du travail

François s'est occupé de la mise en place du service et de la configuration, ainsi qu'a la redaction de cette page.



