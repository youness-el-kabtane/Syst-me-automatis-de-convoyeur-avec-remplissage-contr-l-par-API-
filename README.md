# Système automatisé de convoyeur avec remplissage contrôlé par API
---
## Abstract
- Ce projet consiste à réaliser un système automatisé basé sur un convoyeur avec un système de remplissage contrôlé par un API.
- Le moteur du convoyeur est commandé par deux relais en pont en H pour changer le sens de rotation.
- Le système utilise un bouton de marche, un bouton d’arrêt, un commutateur de sens et trois capteurs de position
- Une pompe assure le remplissage automatique lorsque l’objet atteint la position dédiée.
- Quatre voyants indiquent l’état du système : arrêt, fonctionnement de la pompe et les deux sens du moteur.

## Cahier des Charges
![Alt Text](https://github.com/youness-el-kabtane/Syst-me-automatis-de-convoyeur-avec-remplissage-contr-l-par-API-/blob/ecf393c4bb2b50b2dd989ef500713aa4652db7d4/image/Picture5.png)
**Le système doit répondre aux exigences suivantes**

- Assurer le transport automatique des objets à l’aide d’un convoyeur motorisé.
- Permettre le fonctionnement du convoyeur dans deux sens (avant et arrière).
- Commander le moteur à l’aide de deux relais.
- Intégrer un système de remplissage automatique par pompe.
- Activer la pompe uniquement lorsque l’objet est correctement positionné.
- Utiliser trois capteurs de position pour détecter et contrôler le déplacement des objets.
- Permettre la commande manuelle via :
 - Un bouton de marche
 - Un bouton d’arrêt
 - Un commutateur de sens
- Assurer le contrôle du système à l’aide d’un API.
- Indiquer l’état du système à travers quatre voyants lumineux :
 - L1 : arrêt du système
 - L2 : fonctionnement de la pompe
 - L3 : sens 1 du moteur
 - L4 : sens 2 du moteur
- Garantir un fonctionnement sûr et fiable du système.

## Schéma
![Alt Text](https://github.com/youness-el-kabtane/Syst-me-automatis-de-convoyeur-avec-remplissage-contr-l-par-API-/blob/ecf393c4bb2b50b2dd989ef500713aa4652db7d4/image/image2.png)

Le schéma représente un système automatisé de convoyeur avec remplissage,
commandé par un API de type Zelio Logic SR2 B201BD. Il est divisé en deux parties principales : la puissance et la commande.

## List de Matériel  
![Alt Text](https://github.com/youness-el-kabtane/Syst-me-automatis-de-convoyeur-avec-remplissage-contr-l-par-API-/blob/ecf393c4bb2b50b2dd989ef500713aa4652db7d4/image/image1.png)

## Programme d'Automate Zelio en FBD
![Alt Text](https://github.com/youness-el-kabtane/Syst-me-automatis-de-convoyeur-avec-remplissage-contr-l-par-API-/blob/ecf393c4bb2b50b2dd989ef500713aa4652db7d4/image/image4.png)

## Utilisation du convertisseur CP2102 pour la programmation du PLC Zelio
![Alt Text](https://github.com/youness-el-kabtane/Syst-me-automatis-de-convoyeur-avec-remplissage-contr-l-par-API-/blob/ecf393c4bb2b50b2dd989ef500713aa4652db7d4/image/image3.jpeg)

Dans notre projet, nous avons utilisé un module CP2102 pour connecter le PLC Zelio au PC. Ce module remplace le câble officiel, car il permet de convertir le signal USB en communication série (TTL), compatible avec le contrôleur.
Après installation du driver, le CP2102 est reconnu comme un port COM, ce qui facilite la programmation et le diagnostic avec le logiciel.
Cette solution est économique et simple à utiliser, mais elle ne possède pas l’isolation optique du câble officiel.
















