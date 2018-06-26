## Introduction

Ce wiki a principalement pour but de me servir de base de connaissance autour des Xamarin.UITest et de AppCenter.
Je regrouperai ici toutes les ressources, découvertes et réflexions nécessaires à une bonne utilisation de ces deux outils.

Je distinguerai 3 cas d'utilisations : 

1. Utilisation de Xamarin.UITest en local avec un projet Xamarin.Forms
2. Intégration d'un projet Xamarin.Forms (build, statistiques, reporting...) dans AppCenter
3. Envoi de tests Xamarin.UITest dans AppCenter

## Projet de Test

J'utiliserai le projet [Xamarin.Forms AppCenterTestApp que vous trouvez ici-même sur ce dépôt GitHub](https://github.com/SylvainMoingeon/AppCenterTestApp).

## Description du projet de Test

Celui-ci est volontairement minimaliste car destiné avant tout à me familiariser avec UITest et AppCenter. Je m'assure donc d'avoir un projet aussi simple et aussi propre que possible pour ne pas perdre de temps sur d'autres préoccupations que UITest et AppCenter.

### OS Supportés

La solution contient deux projets : Android et iOS.

Cependant, je ne suis pas équipé pour générer l'application iOS et n'ai pas de compte développeur Apple, le code source ne sert donc qu'à être envoyé sur AppCenter pour y être compilé (et ça fonctionne !).

### L'application

C'est amené à évoluer mais actuellement, l'application contient deux pages : 

#### MainPage

La fenêtre principale contient un champs de texte et un bouton "Plus" qui incrémente la valeur du champs de texte à chaque tap.

[[images/MainPage.png]]


**Règle métier :** on ne peut pas incrémenter une valeur égale ou supérieure à 10. Dans ce cas, le bouton "Plus" est désactivé.

[[images/MainPagePlusButtonDisabled.png]]

C'est ultra simple, mais invite déjà à une panoplie complète de tests !

#### SecondPage

Le bouton **Page suivante** de la page principale navigue vers la seconde page, pour l'instant vide.

[[images/SecondPage.png]]

C'est tout pour l'instant, mais il y déjà suffisamment pour bien tester UITest et AppCenter et découvrir leurs éventuelles limites !