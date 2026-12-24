# Ton coach, par OSSAUM

Un tableau de bord sportif en français qui vit dans ton compte Claude : verdict du jour, programme, carnet de muscu, bilan de l'année. Course, trail, vélo, natation, muscu.

## Ce qu'il te faut

- Un abonnement Claude payant, Pro ou plus. La version gratuite ne garde pas tes notes et ne s'actualise pas toute seule. Claude Code n'est pas nécessaire.
- Une source pour tes séances, au choix :
  - COROS : séances, sommeil et récupération.
  - Strava, avec l'abonnement Strava : séances, sans sommeil.
  - Suunto, en test : séances, sommeil et récupération.
  - Garmin, en test : il faut un ordinateur.
  - Rien du tout : tu notes tes séances à la main, ou tu importes un fichier (archive Strava même gratuite, export Garmin, GPX, TCX).

## L'installer

Ouvre la démo, touche « Avoir le mien », copie le prompt et colle-le dans Claude.

## La garder à jour

Avec COROS ou Strava, touche « Synchroniser » sur l'accueil : la page lit tes séances et tes nuits elle-même, en lecture seule. Claude te demande ton accord la première fois. Ensuite, elle le fait aussi à l'ouverture s'il manque ta nuit ou ta journée. Ta nuit n'arrive qu'une fois la montre synchronisée avec son application.

## Ce que contient ce dépôt

- `page/` : la page web, avec une athlète fictive
- `verifier.js` : contrôle le fichier de données avant la création de la page

Aucune donnée personnelle ici. Tes séances et tes nuits restent dans ton compte Claude, sur ta page privée. Ne la partage pas.

Cet outil aide à décider, il ne remplace pas un avis médical. Il n'est lié ni à Anthropic, ni à COROS, Strava, Suunto ou Garmin.

© OSSAUM, ossaum.fr
