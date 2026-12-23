<!-- translated-from-sha: bb32295e5c27 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Gramplets) · [Deutsch](Gramplets.de) · [Español](Gramplets.es) · [Nederlands](Gramplets.nl) · [简体中文](Gramplets.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Gramplets et le Gramplet Store

Les Gramplets sont les extensions de Gramps Connect : de petits programmes
Python qui interrogent l'arbre et affichent un résultat, comme un tableau,
un diagramme, du texte brut ou du HTML. Pour écrire les vôtres, voir
[Écrire des Gramplets](Writing-Gramplets.fr).

![Installer le Gramplet « Age at Death by Decade » depuis le « Gramplet Store », puis le lancer depuis le menu « Gramplets » : il s’ouvre dans sa propre fenêtre et dessine son graphique](images/gramplets.gif)

## Deux sortes de Gramplets <a id="two-kinds-of-gramplet"></a>

- Les **Gramplets** s'exécutent depuis le menu **Gramplets**, dans leur
  propre fenêtre.
- Les **Gramplets de vue** se trouvent dans un panneau sous une liste
  (Individus, Familles ou tout autre type d'enregistrement) et suivent ce
  que vous y sélectionnez.

## Du vrai Python, dans votre navigateur <a id="real-python-in-your-browser"></a>

Chaque Gramplet est du vrai Python, exécuté directement dans l'onglet de
votre navigateur avec [Pyodide](https://pyodide.org/) (CPython compilé en
WebAssembly), sur des wheels compilés localement du propre modèle de
données de Gramps, `gramps.gen.lib`. Rien n'est installé sur votre machine
et rien ne s'exécute sur un serveur. Voir
[Architecture](Architecture.fr#add-ons-run-python-in-the-browser).

Cela veut aussi dire que chaque Gramplet est modifiable. Ouvrez-en un dans
l'éditeur de Gramplets de l'application et vous voyez son vrai code
source, que vous pouvez changer : l'aspect d'un diagramme, ce que cherche
une recherche, ou un nouveau Gramplet de zéro, le tout sans quitter
l'application.

## Qui peut utiliser les Gramplets <a id="who-can-use-gramplets"></a>

Toute personne connectée à l'arbre peut **exécuter** ses Gramplets. Seul
le **propriétaire** de l'arbre ou un **administrateur** du site peut les
**écrire** : en créer un, modifier son code, ou en installer, mettre à
jour ou supprimer un par le Store. Pour les autres, le Store,
**Nouveau Gramplet…** et les crayons de modification n'apparaissent pas.

| Rôle | Exécuter des Gramplets | Écrire / installer des Gramplets |
|---|---|---|
| Invité | ✓ (sauf les privés) | — |
| Membre | ✓ | — |
| Contributeur | ✓ | — |
| Éditeur | ✓ | — |
| Propriétaire | ✓ | ✓ |
| Admin | ✓ | ✓ |

### Pourquoi écrire demande des droits de propriétaire <a id="why-writing-needs-owner-rights"></a>

Le code d'un Gramplet s'exécute dans le navigateur de tous ceux qui
l'utilisent, donc le modifier affecte l'arbre de tout le monde, pas
seulement vos propres modifications. Cela demande plus que les droits
habituels d'un éditeur.

### Gramplets privés <a id="private-gramplets"></a>

Un Gramplet est stocké comme un objet média ordinaire étiqueté
*Gramplet*, les règles de confidentialité habituelles s'appliquent donc :
s'il est marqué privé, les invités ne le voient pas.

### Gramplets qui modifient des données <a id="gramplets-that-change-data"></a>

Seul un propriétaire ou un administrateur peut activer **Autoriser les modifications des données** pour un Gramplet (voir [Modifier des données](#changing-data)). Tout le monde peut ouvrir un tel Gramplet et voir un **aperçu** de ce qu'il changerait, ce qui n'enregistre rien. **Enregistrer** ses modifications demande des droits d'**éditeur** ou plus (les droits d'ajout, de modification et de suppression du serveur) ; pour les invités, membres et contributeurs, le bouton **Enregistrer ces modifications** est donc désactivé.

## Le Gramplet Store <a id="the-gramplet-store"></a>

Le Store est un catalogue dans l'application : ouvrez-le depuis **Gramplets → Gramplet Store…**. Installez, mettez à jour ou retirez n'importe quelle entrée en un clic.

Chaque entrée montre une image du Gramplet au travail, pour que vous voyiez ce qu'il fait avant de l'installer. Cliquez sur l'image pour la voir en taille réelle, où la molette ou deux doigts permettent de zoomer ; Échap revient au Store.

Le Store affiche la description de chaque entrée, pas son code. Un Gramplet n'est téléchargé que quand vous l'installez ou le mettez à jour, et il est d'abord comparé à ce qu'annonce le Store, si bien que ce qui est installé est exactement ce qui a été publié. Pour lire le code d'un Gramplet, installez-le et ouvrez-le dans l'éditeur de Gramplets.

Un Gramplet installé depuis le Store garde le nom de la personne qui l'a écrit, affiché sous son nom dans l'éditeur de Gramplets.

Chaque entrée affiche aussi sa licence, un lien Aide vers une page qui explique comment l'utiliser, et un lien vers sa page d'accueil, où se trouve son code et où l'on signale les problèmes, quand elle en a. Une entrée dont le code est tenu dans le dépôt de quelqu'un d'autre dit quel dépôt, et quelle version exacte (un commit), pour qu'on sache clairement que le code est le sien et ce qui a été empaqueté. Une entrée qui demande une version plus récente de Gramps Connect le dit, et ne peut être ni installée ni mise à jour avant que vous ne passiez à celle-ci.

Retirer ou mettre à jour un Gramplet peut s'annuler depuis l'Historique, comme tout autre changement.

### Trouver un Gramplet dans le Store <a id="finding-a-gramplet-in-the-store"></a>

Le Store s'ouvre sur **Nouveau ou à mettre à jour** : les Gramplets qui ne sont pas encore installés dans cet arbre, et ceux qui le sont mais ont une version plus récente, qui viennent en premier. Choisissez **Installé** ou **Tous** pour voir les autres.

La deuxième rangée choisit à quoi sert un Gramplet. Ceux de **Général** s'ouvrent dans leur propre fenêtre depuis le menu Gramplets. **Individus**, **Familles** et les autres montrent les Gramplets de vue que vous pouvez ajouter sous cette liste, y compris ceux qui fonctionnent sous toutes les listes.

Les deux rangées et le champ de recherche se combinent : **Nouveau ou à mettre à jour** avec **Individus** ne montre que les nouveautés pour la liste des individus. Le nombre à côté de chaque choix est celui des Gramplets qu'il afficherait. **Installer ceux-ci**, **Mettre à jour ceux-ci** et **Retirer ceux-ci** agissent sur les Gramplets affichés, après confirmation.

### Après l'installation <a id="after-installing"></a>

- Un Gramplet installé apparaît aussitôt dans le menu Gramplets, regroupé
  par catégorie.
- Un Gramplet de vue installé s'ajoute à une liste avec le **+** du
  panneau Gramplets de vue de cette liste.

### L'aide d'un Gramplet <a id="help-for-a-gramplet"></a>

Chaque Gramplet a un bouton **?**, sur son onglet sous une liste et dans la barre de titre de sa fenêtre. Il ouvre une courte page d'aide sur ce Gramplet : ce qu'il fait, comment l'utiliser et comment lire ce qu'il affiche, par exemple ce que signifient les couleurs et les marques d'un diagramme. En dessous figurent son auteur, sa version et un lien **Plus d'aide** quand il a sa propre page ailleurs.

L'aide est dans votre langue quand l'auteur du Gramplet l'a traduite, et en anglais sinon. Elle fait partie du Gramplet installé, donc elle fonctionne sans connexion au Store.

Quand vous écrivez votre propre Gramplet, saisissez son aide dans le champ **Aide** de l'onglet Configuration de l'éditeur (voir plus bas). Un Gramplet sans aide affiche quand même sa description.

### De nouveaux Gramplets sans mise à jour <a id="new-gramplets-without-upgrading"></a>

Le Store est publié indépendamment des versions de Gramps Connect. Le
catalogue est un contenu statique
([`gramplet-store/`](https://github.com/dsblank/gramps-connect/tree/main/gramplet-store)
dans le dépôt) que l'application télécharge pendant qu'elle tourne, et non
une partie de sa compilation ; de nouveaux Gramplets peuvent donc
apparaître sans que personne ne mette Gramps Connect à jour.

### Être informé des nouveaux Gramplets <a id="hearing-about-new-gramplets"></a>

Gramps Connect consulte le Store en arrière-plan peu après son démarrage, puis une fois par jour tant qu'il reste ouvert. Il cherche les Gramplets ajoutés depuis votre dernière visite du Store, et des versions plus récentes de ceux qui sont installés dans cet arbre. Seuls ceux qui peuvent installer des Gramplets (propriétaires et administrateurs) sont prévenus.

Quand il y a du nouveau, un petit avis le dit, avec un bouton **Ouvrir le Store** qui y mène directement. Un point apparaît aussi sur le menu **Gramplets**, avec un nombre à côté de **Gramplet Store…**. Ouvrir le Store les efface.

Ce que vous avez déjà vu est mémorisé par chaque ordinateur (et par chacun de ses navigateurs), pour chaque arbre. La première vérification sur un ordinateur, ou dans un arbre que vous n'y aviez pas encore ouvert, ne peut donc pas savoir ce que vous avez vu ailleurs. Elle considère comme connu tout ce qui est déjà dans le Store, pour qu'une nouvelle installation ne vous signale pas tous les Gramplets d'un coup, et ne signale que les mises à jour de ceux qui sont installés dans cet arbre. Les Gramplets ajoutés au Store après cette première vérification sont des nouvelles comme d'habitude.

Pour arrêter la vérification, désactivez **Rechercher des nouvelles de Gramps Connect** dans **Préférences → Général**. Cela arrête aussi la vérification du blog dans le menu Aide, et c'est un réglage de ce navigateur seulement.

### Pour quelles listes est un Gramplet de vue <a id="which-lists-a-view-gramplet-is-for"></a>

Chaque Gramplet de vue dit sous quelles listes il peut être ajouté : une (la plupart sont pour les individus), quelques-unes ou toutes. Le Store l'affiche à côté de son nom, par exemple **Individu**, ou individu et famille, ou **Tous**.

Quand vous écrivez le vôtre, choisissez-les sous **Vues** dans l'éditeur de Gramplets. Prenez toutes celles pour lesquelles il a un sens, ou laissez vide pour toutes les listes.

### Des diagrammes de parenté dans vos propres Gramplets <a id="relationship-charts-in-your-own-gramplets"></a>

Le [diagramme Relation](Charts.fr#relationship-chart) fait partie de l'application, donc n'importe quel Gramplet peut en montrer un. `db.get_relationship_paths()` trouve les chaînes entre deux individus. Chaque chaîne liste tous ceux qui s'y trouvent, comment chacun est relié au précédent, et un libellé qui dit quelle est sa relation avec le premier. `relationship_chart(paths)` dessine une chaîne, ou plusieurs avec des boutons de page. Des options limitent la recherche aux parents par le sang (`blood_only=True`), à moins de liens (`depth`) ou à moins de chaînes (`max_paths`). Un chemin n'est que des données, donc un Gramplet peut d'abord changer le libellé d'une carte, ou construire un chemin lui-même. Voir l'aide **Écrire un Gramplet** de l'éditeur.

### Cliquer sur une personne dans un dessin <a id="clicking-a-person-in-a-drawing"></a>

Dans le dessin de personnes d'un Gramplet, comme un arbre familial, cliquer sur une personne ouvre à côté une petite fenêtre. Elle montre sa naissance, ses mariages et son décès enregistrés, avec dates et lieux, et deux boutons : **Modifier l'individu** ouvre son éditeur, et **Faire de cet individu la racine** le sélectionne, si bien qu'un Gramplet qui suit la sélection se redessine autour de lui.

Double-cliquer sur une personne en fait la racine tout de suite. Un clic ailleurs, ou Échap, ferme la petite fenêtre.

### Zoomer dans un dessin <a id="zooming-a-drawing"></a>

Le dessin d'un Gramplet a dans son coin des boutons pour réduire (−), agrandir (+) et ajuster (⤢). Pour zoomer avec la souris, maintenez Ctrl (ou ⌘ sur un Mac) et tournez la molette, ou utilisez deux doigts sur un pavé tactile. Faites glisser le dessin pour le déplacer.

La molette seule fait défiler le Gramplet, comme partout ailleurs, et les flèches haut et bas le font aussi une fois que vous avez cliqué dedans. Elles se remettent à parcourir la liste dès que vous cliquez à nouveau dans celle-ci.

### Enregistrer un dessin comme image <a id="saving-a-drawing-as-an-image"></a>

Le dessin d'un Gramplet a un bouton **Exporter l'image** (⭳) à côté de ses boutons de zoom, le même que les diagrammes en arbre et en éventail. Il enregistre le dessin en SVG, PNG, JPEG ou PDF.

Choisissez **Tout le graphique** pour enregistrer le dessin entier, quels que soient son zoom et sa position à l'écran, ou **Vue actuelle** pour n'enregistrer que ce que vous voyez.

### Vos propres fenêtres et boîtes de dialogue <a id="your-own-popups-and-dialogs"></a>

Un Gramplet peut montrer son propre contenu quand on clique sur une personne de son dessin. Donnez une clé au dessin, `html(svg, key="chart")` ; lors de l'exécution que le clic déclenche, cet appel renvoie le handle de la personne au lieu que l'application montre sa petite fenêtre.

Pour montrer quelque chose dans une boîte de dialogue, décorez une fonction avec `@st.dialog("Title")`, comme dans Streamlit. Tout ce que la fonction écrit (`print()`, `html()`, tableaux, boutons et autres commandes) apparaît dans une boîte de dialogue quand elle est appelée :

```python
@st.dialog("Person")
def show(handle):
    person = sync_db.get_person_from_handle(handle)
    print(person.get_primary_name().get_name())

clicked = html(svg, key="chart")
if clicked:
    show(clicked)
```

### Des bibliographies dans vos propres Gramplets <a id="bibliographies-in-your-own-gramplets"></a>

Comme le diagramme Relation, une bibliographie est dessinée par l'application, donc n'importe quel Gramplet peut en montrer une : `bibliography(citations, title=None)` prend une citation ou une liste de citations (objets Citation, enregistrements de `citations()`, ou leurs handles) et les liste comme les rapports de Gramps impriment les notes de fin. Chaque source apparaît une fois, numérotée, avec en dessous ses citations marquées de lettres :

```
1. "St Peter's Parish Register", Leeds
   a. p. 12, no. 96 - 3 May 1820
   b. p. 40, no. 311 - 9 June 1823 [High]
2. Jane Doe, "A History of Leeds", London: Smith & Co., 1890
   a. p. 45
```

Chaque citation est écrite exactement comme le montre sa propre citation mise en forme : son texte manuel, ou le format choisi pour elle, pour sa source ou pour l'arbre (voir [Citations](Citations.fr)). Une citation avec un texte manuel est une entrée à part, puisque son texte nomme déjà la source.

La liste est triée comme **Citations** à côté d'un enregistrement : les sources par dépôt, puis par titre, et les citations de chaque source par date, puis par page. Une source sans dépôt vient après celles qui en ont un, et une citation sans date après celles qui en ont une. Une cote peut apparaître dans la citation écrite, mais elle ne change pas l'ordre, pas plus que l'ordre dans lequel le Gramplet donne les citations. Les répétitions ne figurent qu'une fois, une citation que le lecteur ne peut pas voir est omise, et **Copier** copie toute la liste, italiques compris. Le numéro d'une source et la lettre d'une citation sont des liens : cliquez dessus pour le même menu que propose un enregistrement dans le tableau d'un Gramplet, par exemple **Ouvrir dans Sources** ou **Ouvrir dans Citations**. Le Gramplet de vue **Bibliographie** du Store en est un exemple complet.

### Des graphiques dans vos propres Gramplets <a id="charts-in-your-own-gramplets"></a>

Un Gramplet peut montrer des graphiques, et l'application les dessine pour vous. Pour un graphique interactif, construisez une figure [Plotly](https://plotly.com/python/) et passez-la à `print()` :

```python
import plotly.graph_objects as go
fig = go.Figure(go.Bar(x=["Births", "Marriages", "Deaths"], y=[42, 18, 37]))
fig.update_layout(title="Events by type")
print(fig)
```

Le graphique apparaît avec le zoom, le déplacement et le survol habituels de Plotly, et il s'adapte à la taille de sa fenêtre. Pour une image fixe, passez de même à `print()` une figure [Matplotlib](https://matplotlib.org/), ou donnez à `html()` le SVG d'un graphique [pygal](https://www.pygal.org/) :

```python
import pygal
chart = pygal.Bar()
chart.title = "Events by type"
chart.add("count", [42, 18, 37])
html(chart.render(is_unicode=True))
```

À côté des graphiques, `html(markup)` montre votre propre HTML ou SVG mis en forme, et des images (y compris celles que vous construisez dans le Gramplet et passez comme URL de données). Les liens de ce balisage fonctionnent aussi : un lien vers un enregistrement (`#/person/…`) l'ouvre dans l'application, et un lien vers une page extérieure (l'adresse web ou le DOI d'une source, par exemple) s'ouvre dans un nouvel onglet. Le Gramplet **Pygal Charts** du Store en est un exemple complet.

### Vos Préférences dans vos propres Gramplets <a id="your-preferences-in-your-own-gramplets"></a>

Un Gramplet qui utilise le code de Gramps affiche les noms et les lieux, et décide qui peut être encore en vie, comme le reste de l'application. Avant chaque exécution, les Préférences de l'arbre sont transmises à Gramps comme ses propres réglages :

- **Individus vivants** : l'âge limite des vivants, que le code de Gramps lit sous `config.get("behavior.max-age-prob-alive")`.
- **Noms** : le format de noms, pour que l'afficheur de noms de Gramps (`gramps.gen.display.name.displayer`) les écrive de la même façon. Les formats propres à l'arbre viennent aussi, donc un nom réglé pour s'afficher d'une façon particulière le reste.
- **Lieux** : si les lieux sont écrits d'après leur hiérarchie, et avec quel format, pour que l'afficheur de lieux de Gramps (`gramps.gen.display.place.displayer`) corresponde aux titres de lieux de l'application.
- **Dates** : la portée d'une date « vers » (`config.get("behavior.date-about-range")`). Le format de date choisi se lit sous `config.get("preferences.date-format")`, mais l'affichage des dates de Gramps n'est pas encore disponible dans les Gramplets.

Gramps sur ordinateur lit les mêmes réglages dans ses propres Préférences, donc le code d'un Gramplet écrit ainsi se comporte de la même façon dans les deux.

## L'éditeur de Gramplets <a id="the-gramplet-editor"></a>

Nouveau Gramplet…, dans le menu Gramplets, **Créer un nouveau Gramplet de vue**, dans le panneau d'une liste, et le crayon (✎) sur un Gramplet existant ouvrent tous l'éditeur de Gramplets.

### Configuration et Code <a id="settings-and-code"></a>

L'éditeur a deux onglets. **Configuration** contient le nom, le genre (un Gramplet dans sa propre fenêtre, ou un Gramplet de vue sous une liste), la description et l'**Aide** : comment l'utiliser, affichée par son bouton **?**, écrite en Markdown (`**bold**`, listes, `[links](https://…)`). Un Gramplet y a aussi sa catégorie et **Autoriser les modifications des données**. Un Gramplet de vue y a ses **Vues** et l'indication s'il se relance quand la sélection ou le filtre change.

**Code** contient le code lui-même, **Exécuter** et le résultat. Un nouveau Gramplet s'ouvre sur Configuration, pour que vous puissiez d'abord le nommer, et un Gramplet existant sur Code. Si le nom est déjà pris par un autre Gramplet, l'onglet Configuration devient rouge et Enregistrer attend que vous le changiez.

### L'essayer sur des enregistrements <a id="trying-it-on-records"></a>

Au-dessus du code, trois choix tiennent lieu de la liste sur laquelle un Gramplet tournerait normalement, pour que vous puissiez en essayer un qui travaille sur un enregistrement sélectionné sans l'enregistrer d'abord :

- **Exécuter sur la liste** choisit la liste, par exemple Individus ou Familles. Un Gramplet de vue ne propose que ses propres vues. Un Gramplet dans sa propre fenêtre peut aussi tourner avec **Aucune liste**.
- **Sélectionné(e)** choisit les enregistrements sélectionnés dans cette liste. Saisissez du texte pour en chercher d'autres. Le premier est ce que `get_selected()` donne au code, et l'ensemble est `get_selection()`.
- **Filtre** choisit le filtre appliqué à la liste, parmi ses filtres enregistrés, ses filtres prédéfinis et les règles personnalisées. C'est ce que `get_filter()` donne au code.

L'éditeur part de la liste d'où vous l'avez ouvert quand quelque chose y est sélectionné ou filtré. Sinon il part des individus, avec celui qui est sélectionné dans leur liste, votre individu par défaut, ou à défaut le premier. Toute autre liste part de son propre enregistrement sélectionné, ou sinon du premier. Chaque liste garde ce que vous y avez choisi tant que l'éditeur est ouvert. Une fois que vous avez appuyé sur **Exécuter**, changer l'un des trois relance le code.

## Les tableaux de résultats <a id="result-tables"></a>

Beaucoup de Gramplets affichent leur résultat sous forme de tableau. Ceux-ci fonctionnent de la même façon dans l'onglet d'un Gramplet de vue et dans la fenêtre propre d'un Gramplet.

### Les liens vers les enregistrements <a id="links-to-records"></a>

Un enregistrement dans un tableau est un lien, libellé comme partout ailleurs dans l'application, par exemple dans la liste **Référencé par** d'un enregistrement : d'abord son ID Gramps, puis le nom d'un individu, les parents d'une famille, le type et la date d'un évènement, ou la source et la page d'une citation. Les noms et les dates suivent les **Préférences** de l'arbre.

Le lien d'une famille montre le nom de ses parents même quand le Gramplet n'a cherché que la famille elle-même. L'application trouve les noms à la fin du Gramplet, donc les résultats partiels d'une longue exécution peuvent n'afficher que « Famille » jusque-là.

Cliquez sur le lien pour un menu qui ouvre l'enregistrement dans sa liste, ou le montre sur le Plan, le Graphique temporel ou l'Arbre.

## Le panneau Gramplets de vue <a id="the-view-gramplets-panel"></a>

Sur chaque liste (Individus, Familles, Évènements, …), les Gramplets de
vue que vous avez ajoutés apparaissent comme onglets dans un panneau
repliable **Gramplets de vue** sous le tableau.

Le panneau est replié au départ, et un Gramplet de vue ne s'exécute que
lorsque le panneau est ouvert : le déplier exécute l'onglet sélectionné.
Garder le panneau replié ne coûte rien, car aucun Python n'est chargé
avant que vous l'ouvriez.

La première exécution d'une session charge aussi l'environnement Python
du navigateur, elle peut donc prendre quelques secondes. Les suivantes
sont rapides.

### Voir un Gramplet de vue en plus grand <a id="a-bigger-view-of-a-view-gramplet"></a>

Cliquez sur ⤢, à l'extrémité droite de la rangée d'onglets des Gramplets de vue, pour ouvrir celui qui est sélectionné dans sa propre fenêtre flottante, la même sorte que pour un Gramplet : déplacez-la par sa barre de titre, redimensionnez-la par n'importe quel bord ou coin, ou agrandissez-la au maximum. Votre navigateur retient séparément la taille et la position de la fenêtre de chaque Gramplet de vue.

Réduisez-la (▾) et elle devient une pastille en bas de l'écran, à côté des autres fenêtres de Gramplets réduites. Cliquez sur la pastille pour la rouvrir.

### Plusieurs Gramplets de vue ouverts à la fois <a id="several-view-gramplets-open-at-once"></a>

Chaque Gramplet de vue a sa propre fenêtre, vous pouvez donc en avoir plusieurs côte à côte. La fenêtre reste sur son Gramplet de vue : passer à un autre onglet la laisse ouverte et montre le nouvel onglet dans le panneau, d'où vous pouvez l'ouvrir lui aussi dans sa fenêtre. Chaque fenêtre se met à jour chaque fois que son Gramplet de vue le ferait dans le panneau, par exemple quand vous choisissez une autre ligne de la liste.

Vous pouvez replier le panneau pour rendre sa place à la liste et garder les fenêtres ouvertes. Fermez une fenêtre, ou cliquez sur **Afficher ici** dans son onglet, pour remettre son résultat dans le panneau. Une fenêtre se ferme aussi quand vous allez dans une liste à laquelle ce Gramplet de vue n'est pas ajouté, ou quand vous le retirez de la liste.

## Gramplets dans leur propre fenêtre <a id="gramplets-in-their-own-window"></a>

Un Gramplet (par opposition à un Gramplet de vue) n'est lié à aucune
liste. Choisissez-en un dans le menu **Gramplets**, regroupé en
sous-menus par catégorie dès qu'il y en a plusieurs, et il s'ouvre dans
une fenêtre flottante.

### Exécution <a id="running"></a>

Un Gramplet s'exécute dès que sa fenêtre s'ouvre. Celui qui a d'abord
besoin d'une saisie, comme un nom de famille ou un nombre de générations,
dessine ses propres champs et un bouton **Exécuter**, les mêmes widgets
que ceux des Gramplets de vue.

Les Gramplets qui modifient des données (marqués ✎ dans le menu) ne montrent qu'un aperçu jusqu'à ce que vous cliquiez en dessous sur **Enregistrer ces modifications**. Voir [Modifier des données](#changing-data).

### La liste derrière lui <a id="the-list-behind-it"></a>

Si une liste est ouverte dans la vue principale, le Gramplet voit son
enregistrement sélectionné et son filtre actuel, tels qu'ils étaient au
début de l'exécution. Naviguer ailleurs ensuite ne change pas une
exécution en cours.

### Progression et Arrêter <a id="progress-and-cancel"></a>

Un Gramplet plus long affiche une barre de progression pendant qu'il
travaille. **Arrêter** l'interrompt aussitôt et garde ce qu'il avait
produit jusque-là.

### Travailler pendant qu'il s'exécute <a id="working-while-it-runs"></a>

Réduisez une fenêtre (▾) et elle devient une petite puce en bas de
l'écran indiquant son avancement ; l'exécution continue. Quand un
Gramplet réduit a fini, vous recevez une notification avec un bouton
**Afficher**.

Plusieurs Gramplets peuvent s'exécuter en même temps (jusqu'à cinq
fenêtres), chacun indépendamment, et ils restent ouverts pendant que vous
passez d'une vue à l'autre.

### Modifier son code <a id="editing-its-code"></a>

Pour le propriétaire de l'arbre ou un administrateur du site, la barre de
titre de la fenêtre a un crayon (✎) qui ouvre l'éditeur de Gramplets.
Enregistrer redémarre la fenêtre avec vos modifications.

### Complétion par Tab dans les requêtes <a id="tab-completion-in-queries"></a>

Dans l'éditeur de Gramplets, les chaînes de requête que vous passez à `people()`, `families()` et aux autres fonctions d'enregistrements, ainsi qu'à `filter("Person", ...)`, `count(...)` et `db.get_number_of(...)`, ont la même complétion par Tab que le champ de recherche GOQL (voir [Recherche et filtres](Search-and-Filters.fr#tab-completion-in-goql-search)). Le type d'enregistrement vient de la fonction, ou du premier argument de `filter()`. La liste s'ouvre juste au curseur.

Partout ailleurs dans le code, Tab indente comme d'habitude. À l'intérieur d'une chaîne `"..."`, un guillemet suggéré s'écrit `'`, pour ne pas terminer votre chaîne Python. Les parties de f-string comme `{surname}` sont traitées comme des valeurs.

### Fermeture <a id="closing"></a>

Pour réexécuter un Gramplet depuis le début, fermez sa fenêtre et
choisissez-le à nouveau dans le menu. Fermer une fenêtre encore en cours
d'exécution demande confirmation, tout comme quitter ou recharger la page.
Fermer l'onglet du navigateur arrête toutes les exécutions.

Les résultats ne s'affichent que dans la fenêtre ; ils ne sont encore
enregistrés nulle part.

## Modifier des données <a id="changing-data"></a>

Un Gramplet (jamais un Gramplet de vue) peut modifier et supprimer des
enregistrements une fois **Autoriser les modifications de données**
activé pour lui. Ces Gramplets sont marqués ✎ dans le menu, et rien de ce
qu'ils font n'est enregistré avant que vous le demandiez.

### D'abord un aperçu <a id="preview-first"></a>

Ouvrir la fenêtre montre un aperçu. Rien n'est enregistré ; sous la sortie, un cadre jaune **Aperçu** liste chaque enregistrement qui serait ajouté ou modifié, avec l'ancienne et la nouvelle valeur de chaque champ changé, et chaque enregistrement qui serait supprimé, avec le nombre d'autres qui y font encore référence. Un champ qui pointe vers un autre enregistrement, comme une étiquette ou un lieu, montre le nom de celui-ci, même quand la même exécution est en train de le créer (une nouvelle étiquette, par exemple).

Changer l'un des champs ou boutons du Gramplet (une étiquette à utiliser, un nom à chercher) met l'aperçu à jour. Cela n'enregistre jamais rien, même juste après un enregistrement.

### Enregistrer ces modifications <a id="save-these-changes"></a>

Une fois l'aperçu lu, **Enregistrer ces modifications**, en dessous, enregistre exactement cela : le Gramplet tourne à nouveau avec les mêmes choix et la même liste derrière lui, cette fois pour de bon. Si l'aperçu ne changerait rien, il n'y a pas de bouton.

Chaque groupe de modifications est enregistré comme une transaction, et apparaît donc comme une seule entrée dans l'historique de l'arbre. Tant que le résultat d'une exécution qui enregistre est affiché, la barre de titre indique **Enregistrement des modifications**, et le cadre sous la sortie devient vert et marque chaque groupe comme *enregistré*.

Si le serveur refuse un groupe, le plus souvent parce que quelqu'un
d'autre a modifié l'un de ses enregistrements après que le Gramplet l'a
lu, rien de ce groupe n'est enregistré, l'exécution s'arrête avec une
erreur, et les groupes enregistrés avant restent enregistrés.

### Annuler <a id="undo"></a>

Après un enregistrement, la fenêtre indique combien de groupes ont été enregistrés et affiche sous la sortie un bouton **Annuler**, qui les défait, en commençant par le dernier. Annuler refuse un groupe dont quelqu'un a modifié les enregistrements depuis, plutôt que d'écraser ces modifications. Il n'est proposé que pour le résultat actuel de la fenêtre : changer l'un des champs du Gramplet, ou fermer sa fenêtre, y met fin.

Pour écrire un Gramplet qui modifie des données, voir
[Écrire des Gramplets](Writing-Gramplets.fr#changing-data-from-code).

## Les Gramplets en plusieurs fichiers <a id="gramplets-with-several-files"></a>

La plupart des Gramplets sont un seul morceau de code, écrit et modifié directement dans l'éditeur de Gramplets. Un plus grand peut se composer de plusieurs fichiers Python, comme un addon de Gramps sur ordinateur est un répertoire de fichiers. Son code peut alors importer ses propres fichiers par leur nom.

### En ajouter un <a id="adding-one"></a>

Un tel Gramplet est un fichier zip qui contient `gramplet.json` (son nom, son genre, ses vues et ses autres réglages), `gramplet.py` (le code qui s'exécute) et ses autres fichiers. Le propriétaire de l'arbre ou un administrateur du site l'ajoute avec **Gramplets → Téléverser un zip de Gramplet…**. Il est gardé dans l'arbre comme tout autre Gramplet, donc tous ceux qui utilisent l'arbre l'ont, et rien n'est téléchargé d'ailleurs quand il s'exécute. Annulez l'ajout depuis l'Historique comme tout autre changement.

Si son `gramplet.json` n'indique pas d'`author`, vous en devenez l'auteur, comme pour un Gramplet que vous écrivez dans l'éditeur.

### En modifier un <a id="changing-one"></a>

L'éditeur de Gramplets modifie son nom, sa description, ses vues et ses autres réglages, ainsi que son propre code (`gramplet.py`), comme pour n'importe quel Gramplet : modifiez-le, essayez-le avec **Exécuter**, et enregistrez. L'enregistrement réécrit le changement dans le zip.

Une liste **Fichier** choisit lequel de ses fichiers regarder. Les autres sont affichés, mais ne peuvent pas être modifiés dans l'éditeur. Pour changer l'un d'eux, modifiez les fichiers et téléversez un nouveau zip.

Deux Gramplets peuvent avoir chacun un fichier du même nom, comme `utils.py`. Chacun ne voit que le sien.

## Ce que les Gramplets ne savent pas encore faire <a id="what-gramplets-cant-do-yet"></a>

Il n'existe pas encore d'équivalent pour les autres types d'addons de Gramps (outils, rapports). Voir [Feuille de route et limitations connues](Roadmap.fr) pour l'état actuel.
