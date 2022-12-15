## Informations

### Vues

![image](https://user-images.githubusercontent.com/59840413/206533095-7673cb3d-afd6-487f-a20f-498c0c7a1883.png)

### Objectifs

Permettre aux utilisateurs (étudiants ou enseignants) de communiquer entre eux, de consulter l'historique des messages et d'ajouter ou de supprimer des contacts

### Questions au client

* Lors de l'arrivé sur la page, faut-il ouvrir la dernière discussion ou afficher une page vide ?
* Faut-il indiquer si un message à était lu ou non ?
* Peut-on supprimer des messages ?
* Peut-on signaler des messages ?
* Peut-on envoyer des fichiers joints (liens, images, etc...) ?
* De quel façon peut-on ajouter des nouveaux contacts (adresse électronique, identifiant, etc...) ?
* Ajout automatique des contacts ou attente d'approbation avant ?
* Faut-il conserver l'historique des conversation supprimé ?

### Composants à développer

* Header
* Sidebar
* Chat et composants pour les messages (bulles)
* Modale d'ajout de contact
* Bouton
* Carte utilisateur

## User stories

#### En tant qu'utilisateur, je veux voir la liste de mes contacts

> Étant sur la page de messagerie, alors tous mes contacts s'affichent en liste en haut juste en dessous du titre "Messages"

#### En tant qu'utilisateur, je veux ouvrir une conversation

> Étant sur la page de messagerie, quand je clique sur un des contact, alors la conversation s'ouvre avec l'historique des messages

#### En tant qu'utilisateur, je veux envoyer un message

> Étant dans une versation, quand je remplis le champs et que je clique sur le bouton d'envoi à droite de l'input, alors le message d'envoie et s'ajoute à l'historique des messages

#### En tant qu'utilisateur, je veux pouvoir ouvrir la modale d'ajout de contact

> Étant sur la page de messagerie, quand je clique sur le bouton "Nouveau contact" en haut à droite du titre "Messages" alors une modale s'ouvre

#### En tant qu'utilisateur, je veux pouvoir ajouter un nouveau contact

> Étant sur la modale d'ajout de contact, quand je remplis correctement les champs et que je clique sur le bouton "Envoyer l'invitation" alors ... [Définir le comportement avec le client]

#### En tant qu'utilisateur, je veux pouvoir supprimer un contact

> Étant sur la page de messagerie, quand je clique sur l'icône représentant une poubelle en rouge à droite du nom du contact et que je confirme alors la conversation disparait

***

#### En tant qu'utilisateur, je veux pouvoir acceder à toutes les pages de l'application

> Étant sur mon tableau de bord, je peux acceder à toutes les pages en cliquant sur les différents liens de navigations

#### En tant qu'utilisateur, je veux pouvoir me déconnecter

> Étant sur mon tableau de bord, je peux me déconnecter en cliquant sur le bouton "Se déconnecter" tout en bas de la Sidebar

#### En tant qu'utilisateur, je veux pouvoir accéder à mes paramètres

> Étant sur mon tableau de bord, je peux accéder à mes paramètres en cliquant les la roue crantée en haut à droite, juste à côté de ma photo de profil

## Diagramme cas d'usage

![image](https://user-images.githubusercontent.com/59840413/207986710-a10f93d7-6e9d-4f94-b68b-e6d14762a753.png)
