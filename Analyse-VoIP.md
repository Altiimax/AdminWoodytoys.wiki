# Besoins techniques 
L'entreprise doit pouvoir être joignable en VoIP depuis l'extérieur et être redirigé vers le secrétariat. 
En interne l'entreprise doit également avoir un service VoIP comprenant, un poste pour les ouvrier dans l'atelier et le hangar service interne uniquement. Le secrétariat dispose d'un softphone pour contacter aussi bien en interne qu'externe. 
<br>Les comptables ont tout les deux un poste avec le même numéro, ils peuvent joindre n'importe qui en interne sauf le directeur. Les commerciaux doivent pouvoir joindre tout le monde sauf le directeur et pouvoir téléphoner depuis leur smartphone en déplacement. 
<br>La Direction qui doit pouvoir joindre tout le monde ainsi que l'extérieur, il ne peut pas être joignable directement sans passer par le secrétariat.
Une boîte vocale doit être mise à disposition des employés.

# Identification et comparaison des solutions possibles
* A. Asterisk spécialement pour système Unix, permet la messagerie vocale, files d'attentes, la redirection des appels, mise en place de musique d'attente. Permet de faire des conférence si on y ajoute des modules supplémentaire. 
* B. Elastix nombreuse fonctionnalité disponible, basé sur le logiciel Asterisk, propose une solution globale dont une distribution Debian.

# Comparatif 
| Solution |Prix par an  	|OS|  Protocol|   Chiffrement| Documentation|
|---   |---	|---	|---	|---	|---|
| Asterisk |   Gratuit |   	Linux|  SIP, H.323, IAX, MGCP, XMPP, google talk	|   TLS, SRTP	| Nombreuses documentation|
|Elastix |  Essai Gratuit Puis Payant |   	Linux|   Sip, IAX, H.323, XMPP	|   TLS, SRTP| Faible documentation |


# Choix et justification d'une solution

Notre choix c'est porté sur  Asterisk pour diverses raisons:
* fiabilité et robustesse 
* Il dispose d'une messagerie vocale et de la redirection d'appels.
* Documentation disponible
* Gratuité
* Logiciel le plus utilisé pour la VoIP

## Plan d'adressage
| Département| Numéro| 
|---|---| 
|Boîte vocale|10|
|Direction|105|
|Secretriat|100|
|Atelier|200|
|Service comptable|300|
|Bureau comptable 1|301|
|Bureau comptable 2|302|
|Service commercial|400|
|Smartphone du commercial|401|
|Hangar|500|

# Element de configuration

- [] Installer et configurer le service VoIP
- [] faire une table d'adressage
- [] Passer un appel en interne
- [] Mettre en place la redirection
- [] Bloquer l'appel vers certains numéro
- [] Emettre et recevoir des appels de l'extérieur

Sources:

* https://www.asterisk.org/
* https://wikimemoires.net/2011/03/etude-comparative-des-plateformes-voip-et-asterisk/ 
* https://fr.wikipedia.org/wiki/Asterisk_(logiciel)
* https://en.wikipedia.org/wiki/Elastix