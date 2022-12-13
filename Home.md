# Documentation de Learn@Home

> Pour ce projet 10 de la formation OpenClassrooms "Développeur d'application - JavaScript React", je dois me mettre dans la peau du chef de projet et définir les besoins d'une application

Learn@Home est une association qui met en relation des enfants en difficulté scolaire et des enseignants bénévoles.

À partir des besoins du clients définis lors d'une première réunion, j'ai créé une [Documentation GitHub](https://github.com/alexperronnet/openclassrooms-p10-learn-at-home/wiki) contenant pour chaque page de l'application :

* L'objectif de la page
* Les questions que je dois préciser avec le client si besoin
* Les composants essentiels qui doivent être développés
* Les user stories
* Un diagramme de cas d'usages (Réalisés avec [Excalidraw](https://excalidraw.com/))

### Vue d'ensemble

* [Documentation](https://github.com/alexperronnet/openclassrooms-p10-learn-at-home/wiki) :
  * [Organisation du projet](#organisation-du-projet)
  * [Stack technique](#stack-technique)
* [Design system](https://github.com/alexperronnet/openclassrooms-p10-learn-at-home/wiki/Design-System)
* [Composants](https://github.com/alexperronnet/openclassrooms-p10-learn-at-home/wiki/Composants)
* Pages de l'application :
  * [Connection](https://github.com/alexperronnet/openclassrooms-p10-learn-at-home/wiki/Page-connection)
  * [Création de compte](https://github.com/alexperronnet/openclassrooms-p10-learn-at-home/wiki/Page-cr%C3%A9ation-de-compte)
  * [Récupération de mot de passe](https://github.com/alexperronnet/openclassrooms-p10-learn-at-home/wiki/Page-r%C3%A9cup%C3%A9tation-de-mot-de-passe)
  * [Changement de mot de passe](https://github.com/alexperronnet/openclassrooms-p10-learn-at-home/wiki/Page-changement-de-mot-de-passe)
  * [Paramètres](https://github.com/alexperronnet/openclassrooms-p10-learn-at-home/wiki/Page-param%C3%A8tres)
  * [Tableau de bord](https://github.com/alexperronnet/openclassrooms-p10-learn-at-home/wiki/Page-dashboard)
  * [Taches](https://github.com/alexperronnet/openclassrooms-p10-learn-at-home/wiki/Page-t%C3%A2ches)
  * [Événements](https://github.com/alexperronnet/openclassrooms-p10-learn-at-home/wiki/Page-%C3%A9v%C3%A9nements)
  * [Messagerie](https://github.com/alexperronnet/openclassrooms-p10-learn-at-home/wiki/Page-messagerie)

### Liens utiles

* [Répertoire GitHub](https://github.com/alexperronnet/openclassrooms-p10-learn-at-home)
* [Voir la maquette Figma](https://www.figma.com/file/tXtRNrYypetIgy2uFL2Pxp/learn%40home?node-id=1%3A8&t=VHXG3GFoNwhRP5Xb-1) ou [télécharger la maquette Figma](https://github.com/alexperronnet/openclassrooms-p10-learn-at-home/raw/main/design/learn%40home.fig) si live non disponible
* [Kanban du projet](https://github.com/users/alexperronnet/projects/4)

## Organisation du projet

![image](https://user-images.githubusercontent.com/59840413/207418573-50d8737d-20f7-4deb-a893-ac68bde408ee.png)

Les utilisateur non enregistrés n'ont pas accès à l'application au delà de la page de connexion et d'inscription.

## Stack technique

Une dicussion doit avoir lieu avec le client pour connaitre son budget et ses exigences en matière de fiabilité / maintenabilité afin de mieux orienter la stack technique. Néanmoins, voici une première proposition que je pourrais recommander pour ce type de projet.

### Front End

Uen application avec [React JS](https://reactjs.org/) offre plusieurs avantages :

* Technologie moderne
* Possibilité de setup le projet rapidement avec [ViteJS](https://vitejs.dev/)
* Switch vers une version mobile facilement avec [React Native](https://reactnative.dev/)
* Recrutement facile

Je recommanderais l'utilisation de **TypeScript** pour un code plus fiable et maintenable.

Pour le **styles** j'opterais pour l'utilisation de **CSS-IN-JS** avec [Emotion](https://emotion.sh/docs/introduction) ou [Styled Components](https://styled-components.com/), mais l'utilisation du **CSS** peut aussi être une bonne option, j'opterais alors pour [tailwindCSS](https://tailwindcss.com/) qui pourrait permettre de créé facilement un design system original.