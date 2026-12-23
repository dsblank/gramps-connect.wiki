<!-- translated-from-sha: 00b3c5b1aa9b -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Working-Together) · [Deutsch](Working-Together.de) · [Español](Working-Together.es) · [Nederlands](Working-Together.nl) · [简体中文](Working-Together.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Travailler ensemble

Gramps Connect est conçu pour que plusieurs personnes travaillent sur le
même arbre en même temps. L'essentiel de cette page concerne une instance
partagée et hébergée (voir [Déploiement](Deploying.fr)), sur laquelle toute une
famille se connecte à un même arbre. L'historique des modifications et les
résultats partagés sont aussi utiles dans la version autonome.

## Voir les changements des autres <a id="seeing-each-others-changes"></a>

### Les changements apparaissent en direct <a id="changes-appear-as-they-happen"></a>

Quand quelqu'un d'autre corrige une date ou ajoute une personne, votre
écran se met à jour tout seul. Pas besoin de recharger, et aucun risque de
travailler sur une copie de l'arbre déjà périmée. Voir
[Architecture](Architecture.fr#live-sync) pour le fonctionnement interne.

### Qui travaille en ce moment <a id="whos-working-right-now"></a>

Toute personne ayant modifié quelque chose ces dernières minutes apparaît
sous forme d'avatar à côté du menu utilisateur, pour que vous voyiez qui
d'autre travaille activement dans l'arbre.

![Quelqu'un d'autre ajoute une étiquette à George VI pendant que vous le consultez : l'étiquette apparaît sur votre écran sans recharger, et son avatar apparaît à côté du menu utilisateur](images/working-together.gif)

## Revenir en arrière : l'historique des modifications <a id="looking-back-edit-history"></a>

Chaque enregistrement a un bouton Historique. Ouvrez-le pour voir le
journal des modifications de cet enregistrement (qui, quand,
ajouté/modifié/supprimé), du plus récent au plus ancien. Cliquez sur une
entrée pour voir une comparaison avant/après champ par champ.

Les changements en direct vous montrent les modifications au moment où
elles se produisent ; l'Historique vous permet de revenir en arrière plus
tard. Voir
[Modèle de données et édition](Data-Model-and-Editing.fr#viewing-edit-history)
pour en savoir plus.

## Discussions et messages <a id="discussions-and-messages"></a>

Discutez d'un enregistrement précis en un clic, et continuez à échanger
dans une fenêtre flottante pendant que vous naviguez. Elle ne remplace
jamais la page sur laquelle vous étiez.

Vous pouvez aussi ouvrir la vue Discussions et lancer une discussion de
zéro, en y liant les individus, sources, citations et dépôts dont dépend
une question de recherche. Une discussion peut devenir un vrai point de
rassemblement pour une piste de recherche, pas seulement un fil de
commentaires.

Les messages privés fonctionnent de la même façon, simplement sans lien
avec quoi que ce soit. Voir [Messagerie](Messaging.fr) pour les détails.

## Rapports et exports partagés <a id="shared-reports-and-exports"></a>

Quand quelqu'un génère un rapport ou exporte l'arbre, le fichier terminé
apparaît là où tout le monde peut le trouver et le télécharger, pas
seulement dans l'enregistrement de cette personne.

### Télécharger un fichier <a id="downloading-a-file"></a>

Un clic sur Télécharger est confirmé par une notification dans
l'application dès que l'enregistrement est confié au navigateur ou au
système. C'est utile sur ordinateur, où la boîte de dialogue native
d'enregistrement qui s'ouvre passe facilement inaperçue.

### Garder le fichier dans l'arbre <a id="keeping-the-file-in-the-tree"></a>

Après un téléchargement, Gramps Connect demande s'il faut garder le
fichier généré comme objet média dans l'arbre (**Enregistrer**, en vert)
ou non (**Ne pas enregistrer**, simple). Enregistrer, ou simplement fermer
la boîte de dialogue, est le choix sûr par défaut. Dans tous les cas, le
fichier se régénère en un instant, le choix n'a donc pas grande
importance.

### Supprimer plus tard un élément de Sortie <a id="deleting-an-output-item-later"></a>

Tout élément de Sortie peut être supprimé à tout moment avec le bouton **Supprimer** en haut de son panneau, le même que dans toutes les autres vues. Il demande d'abord une confirmation, et la note d'un export sur ce qui a été laissé de côté (voir ci-dessous) disparaît avec lui. Comme pour Ne pas enregistrer, c'est irréversible, mais le fichier peut toujours être généré à nouveau depuis l'arbre.

### Afficher au lieu de télécharger <a id="viewing-instead-of-downloading"></a>

La plupart des fichiers générés, comme tout autre objet média, peuvent
s'afficher dans le navigateur avec un bouton Afficher. Voir
[Modèle de données et édition](Data-Model-and-Editing.fr#whats-partially-editable-by-type)
pour les formats concernés.

### Les invités et les membres reçoivent le fichier directement <a id="guests-and-members-get-the-file-directly"></a>

Enregistrer un fichier terminé dans l'arbre revient à ajouter un
enregistrement, ce que les invités et les membres ne peuvent pas faire.
Quand l'un d'eux lance un rapport ou un export, le fichier va directement
dans ses téléchargements, et la boîte de dialogue le dit avant de
commencer. Le rapport d'un invité laisse de côté les enregistrements
privés, comme le fait le serveur pour quiconque ne peut pas les voir.

Comme un fichier enregistré, le téléchargement survit au passage à une
autre page ou à la fermeture de l'onglet. Si l'onglet se ferme avant que
le fichier soit prêt, il se télécharge la prochaine fois que cette personne
ouvre Gramps Connect, dans la journée.

### Exports qui ont dû laisser quelque chose de côté <a id="exports-that-had-to-leave-something-out"></a>

Certains exports ne peuvent pas contenir tout ce que contient l'arbre. L'export GEDCOM 7, par exemple, signale les données pour lesquelles GEDCOM 7 n'a pas de place. Dans ce cas, un avis jaune « Export prêt » l'indique, et la liste complète est jointe au fichier exporté sous forme de note, pour que quiconque l'ouvre dans la vue Sortie voie ce qui manque. Choisir Ne pas enregistrer, ou supprimer l'élément plus tard, retire cette note avec le fichier. Cela nécessite gramps-web-api v3.23.0 ou ultérieur. Pour un fichier qui va directement dans les téléchargements de quelqu'un (voir ci-dessus), c'est l'avis qui liste ce qui a été laissé de côté.

### Exporter une partie de l'arbre <a id="exporting-part-of-the-tree"></a>

**Arbres familiaux → Exporter…** exporte tout le monde dans l'arbre, sauf si vous choisissez autre chose sous **Individus** :

- **Descendants** : un individu et tous ceux qui descendent de lui.
- **Descendants et leurs conjoints** : la même chose, plus les conjoints de chaque descendant.
- **Ascendants** : un individu et tous ses ascendants.
- **Individus ayant un ascendant commun** : tous ceux qui sont apparentés à un individu par un ascendant commun.

Chaque choix part d'un individu, affiché sous **À partir de**, et l'inclut. C'est au départ votre individu par défaut ; **Changer…** permet d'en choisir un autre. Ce sont les mêmes choix que ceux de l'export de Gramps sur ordinateur pour l'individu actif.

Choisir l'un d'eux active aussi **Exclure les enregistrements vers lesquels rien ne pointe** sous **Options**, pour que le fichier contienne les individus choisis avec leurs familles, et seulement les évènements, lieux, sources, notes et médias auxquels ils sont liés. Sans cela, tous ceux de l'arbre seraient quand même exportés. Désactivez-le sous Options si vous les voulez tous.

## Savoir où vous êtes <a id="knowing-where-you-are"></a>

### Les liens faits pour Gramps Web <a id="links-made-for-gramps-web"></a>

Les liens écrits pour Gramps Web, comme `https://your-site/media/O0123` ou `/person/I0044`, fonctionnent aussi ici. Gramps Connect ouvre l'enregistrement qui porte cet ID Gramps, après connexion si nécessaire. Cela vaut pour les liens que vous avez gardés de Gramps Web et pour ceux qu'écrivent d'autres outils, comme le « Gramps URL » que Bifrost met sur les documents de Paperless.

Les individus, familles, évènements, lieux, sources, citations, dépôts, notes et médias fonctionnent tous ainsi. Si l'arbre n'a aucun enregistrement avec cet ID, un bref avis le dit et vous restez sur l'Accueil.
