# Conventions et bonnes pratiques pour le repository 

# Installation des services

* installation du apache : sudo apt install apache2
* installation du firewall : sudo ufw app list
* activation du profile apache, plus restrictif : sudo ufw allow ‘Apache’

# Configuration 
* fichier b2b.kevvan.ephec-ti.be : contient le virtual host pour le site b2b avec le chemin vers l'emplacement des fichiers de configuration du site web
* fichier intranet.kevvan.ephec-ti.be : contient le virtual host pour l'intranet ainsi que le chemin vers l'emplacement des fichiers de configuration du site web.
* fichier kevvan.ephec-ti.be :  contient le virtual host pour le site web principal ainsi que le chemin vers l'emplacement des fichiers de configuration du site web.


Dans le fichier DockerFile
<br>
<br>
On copie les différents fichiers de configuration dans les dossiers du service Apache
* COPY kevvan.ephec-ti.be.conf /etc/apache2/sites-available
* COPY intranet.kevvan.ephec-ti.be.conf /etc/apache2/sites-available
* COPY b2b.kevvan.ephec-ti.be.conf /etc/apache2/sites-available

On crée des liens symboliques entre les fichiers de configuration local et les fichiers de configuration du service

* RUN ln -s /etc/apache2/sites-available/kevvan.ephec-ti.be.conf /etc/apache2/sites-enabled
* RUN ln -s /etc/apache2/sites-available/intranet.kevvan.ephec-ti.be.conf /etc/apache2/sites-enabled
* RUN ln -s /etc/apache2/sites-available/b2b.kevvan.ephec-ti.be.conf /etc/apache2/sites-enabled

On crée les dossier qui contenir les fichiers relatifs aux différentes pages web
 * RUN mkdir /var/www/kevvan.ephec-ti.be
 * RUN mkdir /var/www/b2b.kevvan.ephec-ti.be
 * RUN mkdir /var/www/intranet.kevvan.ephec-ti.be

On copie nos fichiers pour les pages web dans le fichier www du service

* COPY kevvan.ephec-ti.be.html /var/www/kevvan.ephec-ti.be/index.html
* COPY b2b.kevvan.ephec-ti.be.html /var/www/b2b.kevvan.ephec-ti.be/index.html
* COPY intranet.kevvan.ephec-ti.be.html /var/www/intranet.kevvan.ephec-ti.be/index.html


## 

# Organisation du travail

Description du mode de fonctionnement 

## Bilan 1 au XX/XX 

Qu'est ce qui fonctionne dans notre méthode de travail?  Qu'est ce qui ne fonctionne pas?  Que modifie-t'on pour la suite

## Bilan 2 au XX/XX 

Qu'est ce qui fonctionne?  Qu'est ce qui ne fonctionne pas?  Les mesures prises la dernière fois sont-elles efficaces?  Que modifie-t'on pour la suite

Etc.  

