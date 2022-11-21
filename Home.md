# Documentation de Learn@Home

> Pour ce projet 10 de la formation OpenClassrooms "Développeur d'application - JavaScript React", je dois me mettre dans la peau du chef de projet et définir les besoins d'une application

Learn@Home est une association qui met en relation des enfants en difficulté scolaire et des bénévoles, en ligne.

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
  * [Accueil](https://github.com/alexperronnet/openclassrooms-p10-learn-at-home/wiki/Page-accueil)
  * [Connection](https://github.com/alexperronnet/openclassrooms-p10-learn-at-home/wiki/Page-connection)
  * [Création de compte](https://github.com/alexperronnet/openclassrooms-p10-learn-at-home/wiki/Page-cr%C3%A9ation-de-compte)
  * [Récupération de mot de passe](https://github.com/alexperronnet/openclassrooms-p10-learn-at-home/wiki/Page-r%C3%A9cup%C3%A9tation-de-mot-de-passe)
  * [Dashboard](https://github.com/alexperronnet/openclassrooms-p10-learn-at-home/wiki/Page-dashboard)
  * [Paramètres](https://github.com/alexperronnet/openclassrooms-p10-learn-at-home/wiki/Page-param%C3%A8tres)
  * [Taches](https://github.com/alexperronnet/openclassrooms-p10-learn-at-home/wiki/Page-t%C3%A2ches)
  * [Événements](https://github.com/alexperronnet/openclassrooms-p10-learn-at-home/wiki/Page-%C3%A9v%C3%A9nements)
  * [Messagerie](https://github.com/alexperronnet/openclassrooms-p10-learn-at-home/wiki/Page-messagerie)
  * [Politique de confidentialité](https://github.com/alexperronnet/openclassrooms-p10-learn-at-home/wiki/Page-politique-de-confidentialit%C3%A9)
  * [Conditions d'utilisation](https://github.com/alexperronnet/openclassrooms-p10-learn-at-home/wiki/Page-condition-d'utilisation)
  * [Erreur 404](https://github.com/alexperronnet/openclassrooms-p10-learn-at-home/wiki/Page-erreur-404)
  * [Erreur 500](https://github.com/alexperronnet/openclassrooms-p10-learn-at-home/wiki/Page-erreur-500)

### Liens utiles

* [Répertoire GitHub](https://github.com/alexperronnet/openclassrooms-p10-learn-at-home)
* [Télécharger la maquette Figma](NEEDFIX)
* [Kanban du projet](NEEDFIX)

## Organisation du projet

![image](https://user-images.githubusercontent.com/59840413/202966722-946f45c4-5077-49d3-af85-2e925a0d6bc0.png)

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