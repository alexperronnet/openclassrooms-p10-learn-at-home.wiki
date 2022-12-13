## Informations

### Vues

![image](https://user-images.githubusercontent.com/59840413/206543463-d6175215-3d98-444f-aac2-aaef4d87b651.png)

### Objectifs

Permettre aux utilisateurs d'avoir accès à l'ensemble de leurs tâches. Permettre aux enseignants de créer de nouvelles tâches pour leurs étudiants.

### Questions au client

* Quels informations contiennent les tâches ?
* Est-il possible de modifier une tâche après sa création ?
* Quel est le comportement si la deadline d'une tâche est dépassé ?

### Composant à développer

* Header
* Sidebar
* Carte pour les tâches
* Bouton
* Modale
* Éléments de formulaire (input, radio, checkbox, button)

## User stories

#### En tant qu'utilisateur, je veux lire toutes tâches

> Étant sur la pages des tâches, alors toutes mes tâches s'affichents de la plus urgente à la moins urgente (deadline la plus proche) avec leur description et leur deadline

#### En tant qu'utilisateur, je veux ouvrir le formulaire de création de tâche

> Étant sur la pages des tâches, quand je clique sur le bouton "Créer une nouvelle tâche", alors une modale s'ouvre avec le formulaire de création de tâche

#### En tant qu'utilisateur, je veux créer une tâche pour moi

> Étant sur modale de création de tâche, quand je remplis tous les champs correctement et que je clique sur le bouton "Créer la tâche", alors la modale se ferme et la nouvelle tâche apparait sur la page des tâches

#### En tant qu'enseignant, je veux créer une tâche pour des étudiants

> Étant sur modale de création de tâche, quand je remplis tous les champs correctement, que j'informe l'identifiant du ou des étudiant(s) et que je clique sur le bouton "Créer la tâche", alors la modale se ferme et la nouvelle tâche apparait sur la page des tâches du ou des étudiant(s)

#### En tant qu'utilisateur, je veux supprimer une tâche 

> Étant sur la pages des tâches, quand je clique sur l'icône correspondant à une poubelle rouge en haut à droite de la carte et que je confirme, alors la tâche est supprimé

***

#### En tant qu'utilisateur, je veux pouvoir acceder à toutes les pages de l'application

> Étant sur mon tableau de bord, je peux acceder à toutes les pages en cliquant sur les différents liens de navigations

#### En tant qu'utilisateur, je veux pouvoir me déconnecter

> Étant sur mon tableau de bord, je peux me déconnecter en cliquant sur le bouton "Se déconnecter" tout en bas de la Sidebar

#### En tant qu'utilisateur, je veux pouvoir accéder à mes paramètres

> Étant sur mon tableau de bord, je peux accéder à mes paramètres en cliquant les la roue crantée en haut à droite, juste à côté de ma photo de profil

## Diagramme cas d'usage

![image](https://user-images.githubusercontent.com/59840413/207416182-0cd65ec9-cf25-4662-bafa-45ed17f55d37.png)