---
title: "La Téléphonie sur IP ou ToIP"
description: "Les notions de base de la téléphonie sur IP."
show_toc: true
---

## Introduction

La ToIP (pour _Telephony Over IP_ ou téléphonie sur IP) est une technologie qui gère une infrastructure réseau permettant le transport de communications téléphoniques sur des réseaux IP. Cette technologie est de plus en plus utilisée en entreprise, car elle permet de réduire les coûts de communication tout en offrant de nouvelles fonctionnalités.

Les avantages de la ToIP sont nombreux : coûts réduits, meilleure qualité de communication, gestion centralisée des communications, fonctionnalités avancées (messagerie vocale, conférence téléphonique, etc.). L'utilisation se fait sur des appareils fixes ou mobiles, filaires ou non.

Dans cette ressource, tu vas découvrir les fondamentaux de cette technologie, comment elle fonctionne, ses avantages et comment elle est utilisée en entreprise.

![](images/toip-illustration.png)

## 🤓 Objectifs

- ✅ Découvrir les fondamentaux de la ToIP et son fonctionnement
- ✅ Connaître les différents éléments matériels qui entrent en jeu
- ✅ Comprendre l'infrastructure ToIP

---

## Une histoire de central téléphonique

En France, la téléphonie classique, dite **RTC** (pour **Réseau Téléphonique Commuté**) s'est développée durant le 20ème siècle, et a commencé à se démocratiser dans les années 80.  
Pour pouvoir relier les appelants et les appelés, il faut un **central téléphonique**. Jusqu'en 1975, c'étaient les **demoiselles du téléphone** qui se chargeaient de cela. Elles faisaient transiter manuellement les communications d'une place à une autre.

![](images/demoiselles-du-telephone.jpg)

**Le central téléphonique** : une définition plus étoffée.  
[https://www.central-telephonique-guide.be/quest-ce-quun-central-telephonique/](https://www.central-telephonique-guide.be/quest-ce-quun-central-telephonique/)  
**Le réseau RTC** : la page Wikipédia sur le RTC.  
[https://fr.wikipedia.org/wiki/R%C3%A9seau_t%C3%A9l%C3%A9phonique_commut%C3%A9](https://fr.wikipedia.org/wiki/R%C3%A9seau_t%C3%A9l%C3%A9phonique_commut%C3%A9)
{:.alert-info}

À partir de 1975, les premiers **commutateurs automatiques** ou **autocom**, également appelés **PABX** (pour _Private Automatic Branch EXchange_) sont apparus. Ces appareils jouent le rôle de central téléphonique.

![](images/pabx.jpg)

Au début des années 90, la technologie **RNIS** (pour Réseau numérique à intégration de services) a commencé à être commercialisée. Cette technologie permet de numériser le signal analogique de la voix dans les transmissions téléphoniques.  
Le RNIS s'utilise sur des PABX.

**Le RNIS** : la page Wikipédia dédiée.  
[https://fr.wikipedia.org/wiki/R%C3%A9seau_num%C3%A9rique_%C3%A0_int%C3%A9gration_de_services](https://fr.wikipedia.org/wiki/R%C3%A9seau_num%C3%A9rique_%C3%A0_int%C3%A9gration_de_services)
{:.alert-info}

Presque en même temps, un nouveau type d'autocom, l'**IPBX** (_Internet Protocol Private Branch Exchange_) est apparu. Cet appareil permet d'utiliser des réseaux informatiques sur protocole IP pour faire transiter les communications téléphoniques. Les téléphones deviennent des **terminaux IP**, c'est-à-dire des appareils qui, connectés sur un réseau IP, peuvent servir de téléphone.

**PABX et IPBX** : la page Wikipédia sur l'autocommutateur téléphonique privé.  
[https://fr.wikipedia.org/wiki/Autocommutateur_t%C3%A9l%C3%A9phonique_priv%C3%A9](https://fr.wikipedia.org/wiki/Autocommutateur_t%C3%A9l%C3%A9phonique_priv%C3%A9)
{:.alert-info}

## Le matériel spécifique pour la VoIP

L'ensemble des matériels compatibles seront connectés à un réseau IP, donc pour le matériel filaire, le câblage se fera uniquement avec des câbles RJ45.  
On trouvera d'abord les **terminaux IP**, qui sont les appareils utilisés par les utilisateurs :

* Les téléphones IP fixes ou de type desk
* Les smartphones VoIP
* Les ordinateurs
* ...

La VoIP a amené le concept de **softphone** : un logiciel qui permet à un utilisateur de passer et de recevoir des appels téléphoniques à partir de son ordinateur, de sa tablette ou de son smartphone en utilisant une connexion Internet.  
Sans être un matériel au sens propre, les softphones doivent être pris en compte dans l'infrastructure ToIP.

> Il est possible de relier des téléphones non-IP à un réseau IP avec des **adaptateurs ATA**

On trouvera également les autocommutateurs PABX et IPBX.  
Enfin, les passerelles VoIP, qui jouent le rôle de pont entre réseaux IP et non-IP.

## Différence entre la VoIP et la ToIP

Souvent on emploie ces 2 termes en pensant que c'est la même chose.

### La VoIP

C'est la technologie utilisée, ce qui permet de pouvoir passer des appels vocaux par internet.  
Les signaux audio analogiques sont convertis en paquets de données numériques. Cette conversion se fait à l'aide de **codec** (pour **Cod**eur/**Déc**odeur).  
Ces paquets IP sont ensuite transmis sur Internet.  
Plusieurs protocoles réseaux sont implémentés.  
Ainsi on peut dire que **VoIP = technologie utilisée (protocoles)**.

**Les codecs** : la page Wikipédia sur la définition d'un codec.  
[https://fr.wikipedia.org/wiki/Codec](https://fr.wikipedia.org/wiki/Codec)
{:.alert-info}

### La ToIP

C'est une infrastructure réseau qui va s'appuyer sur la VoIP pour gérer la téléphonie d'entreprise, ainsi que les services associés sur un réseau IP.  
On va utiliser les technologies de la VoIP pour pouvoir sortir du réseau interne d'entreprise les appels téléphoniques.  
Donc, **ToIP = une infrastructure**.

## Les protocoles

De nombreux protocoles sont utilisés pour la mise en place de la VoIP ou de la ToIP.  
En voici quelques-uns :

* Le **SIP** (_Session Initiation Protocol_) est un protocole de signalisation basé sur l'IP.  
  Il est utilisé pour établir, modifier et terminer des sessions de communication en temps réel telles que les appels vocaux et vidéo, les conférences, les messageries instantanées, etc.  
  Il gère les sessions de communication entre les différentes parties impliquées.  
  Dans son fonctionnement, il utilise des requêtes et des réponses pour établir et terminer des sessions de communication.  
  Il fonctionne avec d'autres protocoles, comme le **SDP** (_Session Description Protocol_) qui est un autre protocole de signalisation, et qui décrit les caractéristiques d'une session en cours.

* Le **RTP** (_Real-time Transport Protocol_) est un protocole de transport.  
  Il est utilisé pour transmettre des données audio et vidéo en temps réel sur des réseaux IP. Il fonctionne avec le protocole **SIP**.  
  RTP utilise le protocole **UDP** (_User Datagram Protocol_) pour envoyer des paquets de données audio et vidéo entre les différents appareils participant à la session de communication. Dans le message RTP on trouve le temps d'échantillonnage, le numéro de séquence et la synchronisation des médias pour permettre une reconstruction précise du flux de données audio ou vidéo à l'arrivée.

![](images/protocoles-sip-rtp.png)

## Et l'infrastructure réseau dans tout ça ?

Sur le schéma généraliste ci-dessous, on peut voir les différents éléments de l'infrastructure ToIP :

* Les terminaux IP représentés par le téléphone et l'ordinateur
* L'autocommutateur, représenté par l'**IP PBX**
* La passerelle VoIP
* Le réseau téléphonique RTC, représenté par le nuage **PSTN** (_Public Switched Telephone Network_)

![](images/infrastructure-toip.png)

La vidéo ci-dessous va t'expliquer en 2 min comment une infrastructure de téléphonie analogique évolue en voix sur IP.

[Voir la vidéo YouTube](https://www.youtube.com/watch?v=KEjep3e6d1U)

## Les évolutions

Le **Trunk SIP** remplace progressivement le RNIS et la technologie **Centrex** (central téléphonique dans le cloud) se développe.

Une petite vidéo pour comprendre rapidement ce qu'est le trunk SIP :

[Voir la vidéo YouTube](https://www.youtube.com/watch?v=DX3xzoTnXm8)

De même, voici une vidéo pour comprendre ce qu'est le centrex en moins de 3 min :

[Voir la vidéo YouTube](https://www.youtube.com/watch?v=FfQHs4A6ruY)
