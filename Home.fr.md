<!-- translated-from-sha: bfac47527170 -->
<!-- Cette page est une traduction française de Home.md. Si elle semble
     obsolète, comparez-la avec la page originale en anglais. -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Home) · [Deutsch](Home.de) · [Español](Home.es) · [Nederlands](Home.nl) · [简体中文](Home.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Gramps Connect

Gramps Connect est un frontend web plus rapide et collaboratif en temps
réel pour [Gramps](https://gramps-project.org/), le logiciel libre de
généalogie, construit sur le serveur
[gramps-web-api](https://github.com/gramps-project/gramps-web-api). Il
suit la même disposition et le même vocabulaire que Gramps lui-même,
reste rapide même sur de très grands arbres familiaux, et est conçu
pour que plusieurs personnes puissent travailler en même temps sur le
même arbre.

Il existe sous deux formes : une version autonome pour ordinateur que
l'on peut exécuter dès aujourd'hui sur sa propre machine
(**gramps-connect-desktop**), et un déploiement conteneurisé
multi-utilisateur pour héberger un arbre auquel toute une famille se
connecte et qu'elle partage. L'interface est identique dans les deux
cas : la seule différence est de savoir si quelqu'un d'autre se trouve
en même temps dans l'arbre.

![Une courte visite de Gramps Connect : de la page d'accueil à l'enregistrement d'une personne, son arbre familial et son diagramme en éventail, une carte des lieux de sa vie, puis la lecture de son histoire](images/home-tour.gif)

Ce wiki couvre ce que fait l'application, comment elle est construite,
et comment l'exécuter ou la développer.

## Utiliser l'application <a id="using-the-app"></a>

- **[Aperçu](Overview.fr)** : un tour rapide de ce que fait Gramps Connect,
  avec des liens vers les pages ci-dessous.
- **[Travailler ensemble](Working-Together.fr)** : changements en direct,
  historique des modifications, discussions, rapports et exports partagés.
- **[Recherche et filtres](Search-and-Filters.fr)** : trouver des
  enregistrements, chercher dans tout l'arbre et créer des filtres sans
  langage de requête.
- **[Diagrammes](Charts.fr)** : diagrammes d'ascendants, de descendants, en
  éventail et Générations, et leur export.
- **[Cartes](Maps.fr)** : évènements sur la carte, cartes historiques,
  surcouches et recherche de lieux sur Wikidata.
- **[Récits et photos](Stories-and-Photos.fr)** : récits de vie, blog
  familial, comparaison et étiquetage de photos.
- **[Administration et réglages](Administration-and-Settings.fr)** :   préférences de l'arbre pour les dates, noms, lieux et ID, clés d'API et
  menu Aide.
- **[Installation (gramps-connect-desktop)](Installing.fr)** : télécharger
  et exécuter la version autonome mono-utilisateur sous Windows, macOS
  ou Linux.
- **[Déploiement](Deploying.fr)** : exécuter la véritable version
  multi-utilisateur hébergée sur serveur, à partager en famille.
- **[Messagerie](Messaging.fr)** : Discussions : des fils avec un titre,
  optionnellement liés à n'importe quel nombre d'enregistrements, pour tout,
  d'un simple commentaire sur un enregistrement à un objectif de recherche
  complet rassemblant ses sources et citations.
- **[GOQL : le langage de requête de recherche](GOQL.fr)** : le mode
  optionnel et plus puissant (à une case à cocher près) pour le champ de
  recherche de chaque liste, pour filtrer l'arbre avec des jointures et
  des rétro-liens qu'une recherche en texte simple ne peut pas exprimer.
- **[Gramplets et le Gramplet Store](Gramplets.fr)** : de petits
  programmes Python modifiables qui s'exécutent dans le navigateur et
  étendent l'application.
- **[Modèle de données et édition](Data-Model-and-Editing.fr)** : les dix
  types d'enregistrements avec lesquels Gramps Connect travaille, et un état des
  lieux honnête de ce qui est entièrement modifiable aujourd'hui et de
  ce qui ne l'est pas encore.
- **[FAQ](FAQ.fr)** : questions courantes sur la version pour ordinateur,
  la sécurité des données, et sa comparaison avec Gramps sur ordinateur.

## Construire et contribuer <a id="building-and-contributing"></a>

- **[Architecture](Architecture.fr)** : comment le cache local et la
  synchronisation en direct fonctionnent réellement, et comment le
  dépôt est organisé.
- **[Sous le capot](Under-the-Hood.fr)** : des notes d'implémentation plus
  petites et des pièges, comme ce qui est stocké dans le navigateur et
  comment c'est délimité.
- **[Développement](Development.fr)** : mettre en place un environnement
  de développement, les tests, et les traductions.
- **[Écrire des Gramplets](Writing-Gramplets.fr)** : l'API des Gramplets et
  la publication dans le Gramplet Store.
- **[Feuille de route et limitations connues](Roadmap.fr)** : ce qui manque
  encore et ce sur quoi on travaille activement.

## Partie de la famille Gramps <a id="part-of-the-gramps-family"></a>

Gramps Connect lit et écrit les mêmes formats de fichiers que Gramps
Desktop et gramps-web (GEDCOM et Gramps XML), un arbre peut donc circuler
librement entre les trois.

![L'écosystème Gramps](images/gramps-repo-map.svg)
