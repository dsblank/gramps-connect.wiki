<!-- translated-from-sha: 0b75d015225f -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Evidence-Board) · [Deutsch](Evidence-Board.de) · [Español](Evidence-Board.es) · [Nederlands](Evidence-Board.nl)*
<!-- wiki-i18n:available-in:end -->

# Tableau des preuves

Le tableau des preuves est le tableau de liège d'un détective, pour travailler sur une seule question de recherche. Vous y épinglez les personnes et les enregistrements concernés, vous les reliez avec du fil, et vous enregistrez quand le dossier tient debout. Il ne montre que les principaux détails de chaque enregistrement et les liens entre eux, avec les preuves au premier plan. L'édition complète reste dans les éditeurs et les listes habituels.

Rien de ce que vous faites sur le tableau n'entre dans l'arbre avant que vous n'enregistriez. D'ici là, chaque changement attend comme un *point en suspens*, et vous pouvez regarder toute la liste, en retirer des éléments ou tout abandonner.

## Les dossiers <a id="case-files"></a>

### Commencer un dossier <a id="starting-a-case"></a>

Chaque tableau appartient à un *dossier*. Ouvrez **Dossiers** dans la barre de navigation et cliquez sur **Nouveau dossier**. Donnez un nom au dossier et, si vous le voulez, la question à laquelle il cherche à répondre (« Qui étaient les parents de Ruth Carter ? »). Les deux s'affichent en haut du tableau, après **Tableau des preuves**. Cliquez sur l'un ou l'autre pour le changer.

Un nouveau tableau montre une carte avec deux façons de débuter : **Trouver quelqu'un dans l'arbre**, qui épingle des enregistrements existants, et **Une piste ?**, qui part d'une photo ou d'un document (voir [Une piste ?](#got-a-lead) plus bas).

### Ouvrir un dossier <a id="opening-a-case"></a>

Sélectionnez un dossier dans la liste Dossiers et cliquez sur **Ouvrir le tableau des preuves** dans ses détails. La liste montre le nom de chaque dossier, sa question, son état, son nombre de cartes, qui l'a commencé et quand il a changé pour la dernière fois.

### Où en est un dossier <a id="where-a-case-stands"></a>

Chaque dossier a un état : **Ouvert** tant que vous y travaillez, **Affaire non résolue** quand il est bloqué pour l'instant et attend de nouvelles preuves, ou **Clos** une fois la réponse trouvée. Réglez-le dans les **Notes du dossier**, sur le tableau. Un nouveau dossier est ouvert au départ, et un dossier non résolu ou clos peut être remis à Ouvert à tout moment pour le reprendre.

Les **Notes du dossier** ont aussi un champ **Conclusion**, séparé des **Notes sur le dossier** : les notes servent à démêler les choses, et la conclusion est ce que montrent les preuves, et pourquoi. Comme le reste du dossier, les deux sont conservées quand vous enregistrez.

L'état est une colonne de la liste Dossiers, et les détails du dossier sélectionné montrent son état, ses notes et sa conclusion.

Changer l'état ne ferme pas le tableau. **Fermer**, à droite de la barre d'outils, vous ramène seulement à la liste (voir [Fermer le tableau](#closing-the-board) plus bas).

### Ce que contient un dossier <a id="whats-in-a-case"></a>

Vous n'avez pas besoin d'ouvrir le tableau pour voir ce que contient un dossier. Sélectionnez-le dans la liste Dossiers, et ses détails listent sous **Sur le tableau** les enregistrements épinglés, groupés par type, ainsi que ses **Notes adhésives**.

Cliquez sur un enregistrement pour voir ses détails dans le panneau en dessous, comme pour un enregistrement lié depuis n'importe où ailleurs. Les noms sont ceux que portent les enregistrements maintenant, pas ceux du moment où le dossier a été enregistré. Un enregistrement que quelqu'un a changé depuis est marqué **Modifié depuis l'enregistrement du dossier**. Un enregistrement supprimé figure, barré, sous **N'est plus dans l'arbre**. Si vous ne pouvez pas voir les enregistrements privés, ceux que vous ne voyez pas sont seulement comptés.

Vous voyez ainsi le dossier tel qu'il a été enregistré pour la dernière fois. Le travail non enregistré que vous avez gardé dans ce navigateur n'apparaît que quand vous ouvrez le tableau.

### Fermer le tableau <a id="closing-the-board"></a>

**Fermer**, à droite de la barre d'outils, vous ramène à Dossiers. S'il y a du travail non enregistré, il demande d'abord :

- **Enregistrer…** ouvre la boîte de dialogue d'enregistrement.
- **Garder pour plus tard** ferme le tableau et garde votre travail non enregistré dans ce navigateur, donc tout est là quand vous y rouvrez le dossier. Personne d'autre ne le voit, et il n'est pas sur vos autres ordinateurs.
- **Abandonner les modifications** jette le travail non enregistré.

Le tableau garde aussi votre travail non enregistré dans le navigateur au fur et à mesure, donc un onglet fermé ou un plantage ne le perd pas.

## Sur le tableau <a id="on-the-board"></a>

### Épingler des enregistrements <a id="pinning-records"></a>

**Ajouter…** cherche dans tout l'arbre. Choisissez un individu, un évènement, un lieu, une source ou tout autre enregistrement pour épingler sa carte sur le tableau. La même boîte de dialogue peut créer un nouvel enregistrement (**Nouvel individu**, **Nouvel évènement**…), qui va sur le tableau comme brouillon jusqu'à ce que vous enregistriez.

**Ajouter…** utilise l'index de recherche de l'arbre. Si l'index n'a pas encore été construit, la boîte de dialogue le dit au lieu de ne rien trouver. Les propriétaires et administrateurs y ont directement un bouton **Construire l'index de recherche** ; la recherche se relance quand il est prêt.

Quand une carte est sélectionnée, son panneau latéral liste les enregistrements où elle mène (la famille des parents d'un individu, les personnes d'une photo, le lieu d'un évènement). **Épingler** en met un sur le tableau à côté d'elle. **Désépingler**, en haut du panneau, retire une carte du tableau. Désépingler ne change jamais l'arbre, et **Annuler**, dans l'avis qui suit, remet la carte où elle était.

### Le lien des enfants d'une famille <a id="how-a-familys-children-are-related"></a>

Quand la carte d'une famille est sélectionnée, ses pistes listent chaque enfant avec le mot **enfant** à côté quand il est né des deux parents, ce qui est le cas habituel.

Sinon, c'est la relation avec chaque parent qui s'affiche, le père d'abord et la mère ensuite : naissance et enfant du conjoint pour le beau-fils ou la belle-fille de quelqu'un, ou deux fois adoption pour un enfant adopté par les deux. Passez la souris dessus pour voir quel parent est lequel. Cela vient de la relation de l'enfant avec chaque parent dans l'enregistrement de la famille.

### Les associations d'un individu <a id="a-persons-associations"></a>

Le panneau latéral d'un individu liste aussi ses **Associations** : ceux qui lui sont liés dans l'arbre autrement que par la famille, comme un parrain, un témoin, un voisin ou un associé, avec cette relation à côté de chaque nom. Ce sont souvent les meilleures pistes quand la famille elle-même ne donne plus rien.

**Épingler** met cette personne sur le tableau à côté de lui, et **Afficher** en trouve une qui y est déjà. Quand plusieurs n'y sont pas encore, **Les épingler tous** les épingle tous. Épingler ne change jamais l'arbre.

### Les associations sous forme de fil <a id="associations-as-yarn"></a>

Quand les deux personnes sont sur le tableau, leur association est un fil violet, qui porte ce qu'elle est (« Parrain », « correspondance ADN »), ou « associé » quand ce n'est pas indiqué. C'est utile pour les liens que vous ne savez pas encore où placer, comme des petits-enfants nommés dans un avis de décès dont on ne connaît pas encore les parents.

Pour en ajouter une, faites glisser de l'épingle d'une personne à celle de l'autre et choisissez qu'elles **sont associés**. Cliquez sur le fil pour dire ce que la seconde personne est pour la première, dans le champ **Ce que … est pour …**. **Retirer le lien** enlève l'association quand vous enregistrez, comme pour tout autre fil.

### Les cartes et leurs tailles <a id="cards-and-their-sizes"></a>

Chaque genre d'enregistrement est un papier différent : une fiche cartonnée pour un individu, une carte géographique pour un lieu, un tirage pour une photo, une feuille dactylographiée pour une source. Chaque carte a trois tailles, **Icône**, **Fiche** et **Dossier**, choisies en haut de son panneau latéral. Double-cliquer sur une carte passe à la taille suivante. La taille Dossier montre plus de détails, et celle d'un lieu a une petite carte quand le lieu a des coordonnées. Celle d'une famille est une fiche de groupe familial : elle liste le père, la mère et tous les enfants, épinglés ou non sur le tableau.

Le panneau latéral d'une carte montre les faits principaux de l'enregistrement. Une photo, ou un individu qui a une photo, montre aussi l'image. Pour un individu, c'est seulement la partie de la photo identifiée comme étant lui. Cliquez dessus, ou sur **Voir en taille réelle et identifier des personnes**, pour voir toute la photo.

### Ce que signifient les marques d'une carte <a id="what-the-marks-on-a-card-mean"></a>

- Un tampon rouge **NON PROUVÉ** : un évènement que rien n'appuie encore dans l'arbre. Reliez-y une citation ou une source.
- **modifié**, au crayon en haut : l'enregistrement a changé dans l'arbre depuis le dernier enregistrement de ce dossier.
- **date ?**, au crayon en bas : une photo ou un document sans date. Voir [Photos et documents sans date](#undated-photos-and-documents).
- Un trombone au lieu d'une épingle, et un contour en tirets : un enregistrement créé sur le tableau et pas encore enregistré.
- Un nombre rouge entouré en haut à droite d'un individu ou d'une famille : combien de ses évènements rien n'appuie encore. Voir plus bas.

### Les évènements sans preuve <a id="events-with-no-evidence"></a>

La carte d'un individu ou d'une famille montre un nombre rouge entouré quand certains de ses évènements (une naissance, un mariage, un recensement) n'ont pas de citation. C'est un moyen rapide de voir où un dossier demande encore des recherches. Passez la souris dessus pour lire ce qu'il compte.

Sélectionnez la carte pour voir ces évènements dans son panneau latéral, sous **Évènements sans preuve**, avec la date de chacun. **Épingler** met un évènement sur le tableau, avec le tampon NON PROUVÉ, pour que vous puissiez y relier une source ou une citation. Une fois que chaque évènement a une preuve, le nombre disparaît.

Seuls les évènements que l'arbre vous laisse voir sont comptés.

### Les preuves d'une carte <a id="a-cards-evidence"></a>

Le panneau latéral d'une carte a une section **Preuves** qui compte les citations derrière l'enregistrement. Pour un individu ou une famille, les citations de ses propres évènements comptent aussi : une famille dont le mariage est cité est appuyée, même si rien n'est cité sur la famille elle-même. Le décompte dit combien d'entre elles sont sur ses évènements.

Les citations des relations d'un enregistrement comptent aussi : celles du lien d'un enfant avec la famille de ses parents, d'une association, de la part d'un individu dans un évènement ou du lien d'une photo (voir [Citer une relation entre parent et enfant](Data-Model-and-Editing.fr#citing-a-parent-and-child-relationship)). Elles sont indiquées par « sur ses relations ». Le lien d'un individu avec ses parents n'est compté que quand le tableau a les détails de cette famille, par exemple quand elle est épinglée.

Quand rien n'est cité sur l'enregistrement, la section dit **Non prouvé**. Si certains de ses évènements sont de ceux que vous ne pouvez pas voir, elle dit seulement que rien de ce que vous voyez n'est cité, puisqu'il peut y avoir des preuves pour le reste.

### Comment une citation est écrite <a id="how-a-citation-is-written"></a>

La carte d'une citation, à la taille Dossier, et son panneau latéral montrent la citation écrite dans le format de citation de l'arbre, le même texte que **Citation mise en forme** dans la page de la citation : la source sur la première ligne, puis l'endroit et la date. Si une source ou une citation a son propre format, ou son propre texte manuel, c'est lui qui sert. **Copier**, dans le panneau latéral, la copie avec ses italiques, pour la coller dans un document.

Les modifications faites sur le tableau apparaissent tout de suite, dans les formats standard comme dans les modèles de citation propres à l'arbre, donc une citation que vous n'avez pas encore enregistrée a déjà l'aspect qu'elle aura. Un modèle qui fait plus que lire des champs (une fonction GOQL comme `len()`) est rempli par le serveur : jusqu'à ce que vous enregistriez, une citation qui en utilise un est montrée dans le format standard.

### Ce que dit une citation <a id="what-a-citation-says"></a>

Un même document peut dire plusieurs choses, et certaines sont de meilleures preuves que d'autres : un acte de décès connaît le décès de première main, mais la naissance seulement par les souvenirs de la famille. Le panneau latéral d'une citation a une section **Ce qu'elle dit** pour en garder la trace, fait par fait.

**Ajouter un fait** propose les dates et lieux des évènements auxquels la citation est reliée, puis d'autres faits courants comme « Nom » ou « Parents ». Vous pouvez saisir n'importe quoi d'autre. Pour chaque fait, vous pouvez ensuite cliquer sur :

- **primaire**, **secondaire** ou **indéterminée** : si l'information vient de quelqu'un qui était là, de quelqu'un qui n'y était pas, ou si on ne peut pas le savoir ;
- **directe**, **indirecte** ou **négative** : si le document le dit clairement, le suggère seulement, ou dit quelque chose en ne le mentionnant pas.

Les deux sont facultatifs, et cliquer une seconde fois sur l'un d'eux l'efface. Le menu **⋯** à côté d'un fait a un **Niveau de confiance** pour ce seul fait (par exemple bas, quand une bonne source semble avoir une faute de frappe), et **De qui s'agit-il ?** pour quand ce n'est pas clair : choisissez une personne, ou deux pour une relation.

Chaque fait est gardé dans un attribut de la citation nommé « Fact », comme « Birth date; Secondary; Direct ». Il apparaît dans les attributs de la citation ici et dans Gramps, et peut y être modifié. Les mots sont toujours gardés en anglais, et une personne par son ID Gramps (« Parents (I0012, I0013) »), donc si vous changez l'ID de quelqu'un, changez-le aussi dans le fait.

### Type de source <a id="source-type"></a>

Le panneau latéral d'une source a un **Type de source** : original (le document lui-même), dérivé (une copie, une transcription ou un index) ou rédigé (le récit propre à quelqu'un, comme une histoire familiale). Ses citations utilisent le même type. Si une citation diffère du reste de sa source, réglez **Type de source** sur cette citation. Il est gardé dans un attribut nommé « Source type ».

### Et maintenant ? <a id="whats-next"></a>

Comme le Gramplet du même nom dans Gramps, le tableau signale ce qui manque, mais seulement pour les enregistrements de ce dossier. Le panneau latéral d'une carte montre **Et maintenant ?** quand il manque quelque chose, et une carte à la taille Dossier liste la même chose en bas :

- pour un individu : un prénom, un nom, une naissance (ou un baptême), des parents, et un décès pour quelqu'un né il y a plus de 110 ans ;
- pour une famille : l'autre partenaire, et un mariage (sauf si la famille est marquée comme non mariée) ;
- pour un évènement : une date et un lieu ;
- pour un évènement dont les citations [disent ce qu'elles montrent](#what-a-citation-says) : une information de première main, quand tout ce qui porte sur sa date ou son lieu est secondaire ; et une preuve directe, quand tout est indirect ou négatif. Une seule citation meilleure suffit, et un fait où ce point est laissé ouvert n'est jamais retenu contre lui.

Il tient compte des changements non enregistrés du tableau, donc relier quelqu'un à ses parents sur le tableau enlève aussitôt « parents ».

### Agir sur ce qui manque <a id="acting-on-whats-next"></a>

Les manques sont des boutons, sur le panneau latéral d'une carte comme sous **Et maintenant ?** dans les Notes du dossier. Cliquer sur l'un d'eux ajoute ce qui manque, déjà relié à la carte, et le sélectionne pour que vous puissiez le remplir :

- **+ naissance**, **+ décès** ou **+ mariage** ajoute cet évènement ;
- **+ parents** ajoute la famille des parents, avec l'individu comme enfant, au-dessus de sa carte ;
- **+ autre partenaire** ajoute un nouvel individu comme autre partenaire de la famille.

Comme tout le reste sur le tableau, chacun est un point en suspens jusqu'à ce que vous enregistriez, et **Enlever** le reprend. Un manque qui se remplit sur la carte elle-même (un nom, ou la date ou le lieu d'un évènement) est montré dans les propres champs de la carte ; dans les Notes du dossier, cliquer dessus sélectionne cette carte. Les boutons n'apparaissent que pour quelqu'un qui peut enregistrer le tableau.

### Le fil <a id="yarn"></a>

Le fil montre comment les enregistrements sont reliés dans l'arbre, et sa couleur dit de quelle façon :

- **Rouge** : la famille (parents, enfants, partenaires).
- **Bleu** : quand et où (les évènements d'un individu ou d'une famille, le lieu d'un évènement).
- **Vert** : les preuves. Seuls les citations, les sources et les dépôts sont verts.
- **Violet** : une association (un parrain, une correspondance ADN…).
- **Gris** : une photo ou une note.

Pour relier deux enregistrements, faites glisser de l'épingle d'une carte à une autre carte, et choisissez quel est le lien (qu'Anna est une enfant de John et Ruth, que c'est une preuve du mariage…). Lâchez plutôt le fil sur une partie vide du tableau pour créer un nouvel enregistrement déjà relié au premier.

Cliquez sur un fil pour voir ce qu'il dit. **Retirer le lien** l'enlève quand vous enregistrez. Les deux enregistrements restent dans l'arbre, et **Le remettre** revient en arrière avant l'enregistrement.

### Se déplacer <a id="moving-around"></a>

Faites glisser le tableau vide pour vous déplacer, et utilisez la molette ou deux doigts pour zoomer. **Ajuster** montre toutes les cartes et notes adhésives à la fois. **Ranger** redresse les cartes et les notes adhésives et les rapproche. **Annuler**, dans l'avis qui suit, les remet où elles étaient.

Le panneau latéral à droite s'élargit ou se rétrécit en faisant glisser son bord gauche. Double-cliquez sur le bord pour le remettre en place.

### Sélectionner plusieurs cartes <a id="selecting-several-cards"></a>

Pour travailler sur plusieurs cartes à la fois, maintenez **Ctrl** (**⌘** sur un Mac) ou **Maj** et cliquez sur chacune. Cliquer ainsi de nouveau sur une carte sélectionnée la retire. Ou bien maintenez **Maj** et faites glisser sur le tableau vide pour dessiner un cadre : tout ce qu'il touche est sélectionné. Les notes adhésives se sélectionnent de la même façon.

Faites glisser l'une des cartes sélectionnées et elles se déplacent toutes ensemble, en gardant leurs places les unes par rapport aux autres.

Le panneau latéral liste ce qui est sélectionné. Vous pouvez y mettre toutes les cartes à **Icône**, **Fiche** ou **Dossier** d'un coup, **Disposer** seulement ces cartes (voir plus bas), ou **Tout désépingler** pour les retirer ensemble du tableau. Désépingler laisse sur le tableau les notes adhésives sélectionnées. Comme pour une seule carte, désépingler ne change jamais l'arbre, et **Annuler**, dans l'avis, les remet toutes.

Sélectionnez exactement deux individus et le panneau latéral montre plutôt quel est leur lien de parenté (voir [Le lien de parenté entre deux individus](#how-two-people-are-related)). Vous pouvez quand même les faire glisser ensemble.

### Disposer le tableau <a id="arranging-the-board"></a>

**Disposer**, dans la barre d'outils, arrange le tableau pour vous, de l'une de ces deux façons : **En arbre familial** ou **En cercles**.

**En arbre familial** : les individus vont en rangées, une génération par rangée, chaque famille ayant sa propre rangée entre les parents et leurs enfants. Quelqu'un entré dans la famille par mariage va sur la rangée de son partenaire.

Les autres cartes vont en colonne à côté de l'individu ou de la famille auxquels elles sont reliées : un évènement à côté de son individu, et le lieu et les citations de cet évènement à côté de l'individu aussi. Une note adhésive va en bas de la colonne de la carte dont elle parle (la première, si ses traits vont vers plusieurs). Les cartes et notes adhésives reliées à rien vont en rangées en dessous. Dans chaque rangée, les cartes gardent leur ordre de gauche à droite quand l'arbre le permet.

**En cercles** : la carte qui a le plus de liens va au milieu. Celles qui lui sont reliées vont en anneau autour, celles reliées à ces dernières dans l'anneau suivant, et ainsi de suite. Tous les liens comptent : le fil, les parents et enfants d'une famille, et les traits d'une note adhésive vers les cartes dont elle parle. Chaque carte se place du côté de son anneau le plus proche de la carte intérieure à laquelle elle est reliée, donc une citation se retrouve juste à l'extérieur de l'évènement qu'elle appuie. Les groupes de cartes sans lien entre eux ont leurs propres cercles, côte à côte, et les cartes reliées à rien vont en rangées en dessous.

Le bouton de la barre d'outils arrange toujours tout le tableau. Pour n'arranger que certaines cartes, sélectionnez-les (voir [Sélectionner plusieurs cartes](#selecting-several-cards)) et utilisez plutôt **Disposer** dans le panneau latéral : ces cartes, et les notes adhésives sélectionnées avec elles, sont arrangées là où elles sont, et le reste du tableau ne bouge pas. **Annuler**, dans l'avis qui suit, remet tout en place.

### Les notes adhésives <a id="sticky-notes"></a>

Une note adhésive est une intuition que vous voulez garder sous les yeux, comme « La Mary du recensement de 1880 serait-elle la mère de Ruth ? ». Ajoutez-en une depuis **Ajouter…**, sous **Sur ce tableau seulement**, et écrivez dans le panneau latéral. Faites glisser les notes comme des cartes. **La jeter** en retire une.

Les notes adhésives sont enregistrées avec le dossier, donc tous ceux qui l'ouvrent les voient. Elles n'entrent jamais dans l'arbre, et on ne peut pas y attacher de fil.

### De quoi parle une note adhésive <a id="what-a-sticky-note-is-about"></a>

Une note peut désigner les cartes dont elle parle, comme « Les signatures ne semblent pas correspondre ? » à côté de deux documents signés. Faites glisser du ruban adhésif en haut de la note jusqu'à une carte, et un trait en tirets au crayon les joint. Recommencez pour chaque carte. Ou choisissez les cartes dans la liste **Au sujet de ces cartes** de la note, dans le panneau latéral, qui sert aussi à en retirer une.

Les traits ne sont que des marques sur le tableau, pas des liens dans l'arbre, donc ils ne ressemblent en rien au fil. Sélectionner la note, ou l'une de ses cartes, fonce ses traits. Désépingler une carte enlève aussi ses traits. Dans la liste Dossiers, chaque note montre sous son texte de quoi elle parle.

## Travailler sur les enregistrements <a id="working-on-the-records"></a>

### Modifier sur une carte <a id="editing-on-a-card"></a>

Le panneau latéral d'une carte peut changer les faits principaux d'un enregistrement : le nom et le sexe d'un individu, le type, la date, le lieu et la description d'un évènement, le nom d'un lieu, le titre, l'auteur et le [type](#source-type) d'une source, [ce que dit une citation](#what-a-citation-says), le texte d'une note. Chaque modification devient un point en suspens. Tout le reste se change toujours dans les éditeurs, ailleurs dans l'application.

### Ouvrir un enregistrement dans sa liste <a id="opening-a-record-in-its-list"></a>

Le panneau latéral d'une carte a un lien vers la liste propre à l'enregistrement, comme **Ouvrir dans Individus** ou **Ouvrir dans Lieux**, avec l'enregistrement déjà sélectionné. Vous y trouverez son éditeur complet, tout ce qui y fait référence, et son historique. Le tableau reste tel que vous l'avez laissé, donc **Retour**, dans l'en-tête, vous y ramène directement. Ctrl+clic (⌘+clic sur un Mac) ouvre plutôt la liste dans un nouvel onglet.

La liste montre l'enregistrement tel qu'il est dans l'arbre. Si vous l'avez changé sur le tableau sans encore enregistrer, une note sous le lien dit que vos changements n'y apparaîtront pas encore. Un nouvel enregistrement qui n'a pas été enregistré n'a pas de lien, car il n'est pas encore dans l'arbre.

### Chercher sur d'autres sites web <a id="searching-other-websites"></a>

Le panneau latéral d'un individu a un bouton **Recherche externe**. Il ouvre la même fenêtre flottante que **Recherche externe** dans la page d'un individu (voir [Chercher sur d'autres sites de généalogie](Data-Model-and-Editing.fr#searching-other-genealogy-websites)), avec des liens vers cette personne sur FamilySearch, Ancestry, WikiTree et d'autres sites. La fenêtre reste ouverte pendant que vous travaillez sur le tableau, pour que vous puissiez continuer à vérifier des pistes en épinglant et reliant des enregistrements.

La recherche utilise l'individu tel qu'il est sur le tableau, y compris les changements pas encore enregistrés : un nom corrigé, ou une naissance que vous venez d'ajouter avec sa date et son lieu. Sélectionner un autre individu et cliquer de nouveau sur **Recherche externe** fait passer la fenêtre à celui-ci.

### Ce qui change l'arbre <a id="what-changes-the-tree"></a>

Une petite marque en forme d'arbre apparaît sur chaque bouton qui changera l'arbre quand vous enregistrerez : ajouter un lien, en retirer un, un nouvel enregistrement, une modification, un visage identifié sur une photo. Les boutons qui ne l'ont pas, comme **Épingler**, **Désépingler**, ou le déplacement d'une carte ou d'une note adhésive, ne changent que le tableau.

Chaque fois que quelque chose s'ajoute à vos points en suspens, un court avis le dit, et leur décompte dans la barre d'outils clignote.

### Les photos et ceux qui y figurent <a id="photos-and-the-people-in-them"></a>

Le panneau latéral d'une photo liste **Sur cette photo** tous ceux que l'arbre y place, avec un recadrage de chaque visage, plus ceux que vous avez ajoutés sur le tableau et pas encore enregistrés. Un **?** en tirets veut dire que la personne est sur la photo mais que l'endroit n'est pas encore marqué. Le **⋯** à côté d'une personne a **Identifier sur la photo…** (ou **Changer leur emplacement…**) et **Pas sur cette photo**.

Le panneau latéral d'un individu a une section **Photo** : celle de sa carte, avec les mêmes choix. S'il est aussi sur d'autres photos, **Utiliser sur la carte** fait de l'une d'elles celle que montre sa carte.

Pour ajouter quelqu'un à une photo, ouvrez-la avec **Voir en taille réelle et identifier des personnes** et dessinez un cadre autour de son visage (voir [Identifier les personnes d'une photo](Stories-and-Photos.fr#identifying-people-in-a-photo)). Sur le tableau, cela devient un point en suspens comme tout le reste.

### Le lien de parenté entre deux individus <a id="how-two-people-are-related"></a>

Sélectionnez un individu, puis faites **Ctrl+clic** (**⌘+clic** sur un Mac) sur un autre. Les deux cartes sont entourées d'un cercle rouge, et le panneau latéral dit quel est leur lien de parenté, avec un diagramme du chemin qui les relie. Vous pouvez aussi choisir **Quel est le lien de parenté de … avec…** dans le panneau latéral d'un individu et prendre quelqu'un d'autre sur le tableau.

Le bouton qui épingle les individus intermédiaires met sur le tableau tous ceux qui sont sur ce chemin, avec les familles qui les joignent, disposés entre les deux cartes pour que le fil montre toute la chaîne. **Graphe** ouvre le même diagramme dans sa propre fenêtre.

La recherche utilise l'arbre enregistré. Tant qu'il y a des points en suspens, le panneau latéral le dit : enregistrez pour y inclure les liens que vous venez de faire sur le tableau.

## Une piste ? <a id="got-a-lead"></a>

**Une piste ?**, dans la barre d'outils, transforme un document ou une photo en enregistrements qui le citent, en posant quelques questions simples dans le panneau latéral. Vous pouvez vous arrêter à tout moment et finir à la main sur le tableau, car chaque réponse y est ajoutée au fur et à mesure.

1. **Commencez par la preuve elle-même.** Choisissez une numérisation ou une photo, faites glisser le fichier de votre ordinateur sur le cadre en tirets, trouvez-en un déjà dans les médias de l'arbre en saisissant une partie de son titre ou de son chemin, ou cliquez sur **Je n'en ai pas de copie**. Un nouveau fichier va dans les médias de l'arbre dès que vous le choisissez ou le déposez. Tout le reste attend Enregistrer. **Le mettre dans le répertoire** le range dans l'un des répertoires de la liste des médias (voir [Répertoires](Stories-and-Photos.fr#folders-for-photos-and-documents)), ou dans un nouveau que vous saisissez, comme `Census/1900`. Le guide se souvient du répertoire pour la fois suivante.
2. **Qu'est-ce que c'est ?** Prenez un genre (une photo, un acte de naissance, une page de recensement…) et donnez-lui un titre court. Cela devient la source, et une citation de celle-ci, que citeront tous les faits du document. Si vous avez choisi un fichier, **Joindre le fichier à** dit sur quels enregistrements il va (voir [Où va le fichier](#where-the-file-goes) plus bas). **Plus de détails pour la citation** vous permet de remplir tout de suite le reste de la citation (voir [plus bas](#more-details-for-the-citation)).

   Si c'est une partie d'une source déjà dans l'arbre, comme une autre page du même recensement, choisissez plutôt cette source sous **Ou partie d'une source déjà dans l'arbre** : les sources déjà sur le tableau et celles que vous avez consultées récemment sont proposées, ou cherchez-en une. Dites ensuite **Où dedans ?** (une page, une entrée). Seule une nouvelle citation de cette source est ajoutée, et la question suivante est sautée puisque la source dit déjà où elle est conservée. Le fichier ne va jamais sur cette source, qui représente tout le recensement ou tout le registre, pas cette page.
3. **Où l'avez-vous obtenu ?** Des archives, une bibliothèque, ou un nouvel endroit comme « La collection de tante Martha ». Cette question peut être sautée.
4. **Qui y figure, ou y est nommé ?** Votre famille proche est proposée d'abord, déterminée d'après votre individu par défaut (le guide demande qui vous êtes si vous n'en avez pas défini). Une fois que quelqu'un de l'arbre est nommé, sa propre famille proche (parents, frères et sœurs, partenaires, enfants) est proposée aussi, sous **Leurs familles**. Vous pouvez également chercher dans l'arbre ou ajouter quelqu'un de nouveau. Pour quelqu'un de nouveau, **Quel est leur lien de parenté ?** le relie : choisissez ce qu'il est (**Un enfant de**, **Un parent de**, **Un frère ou une sœur de**, **Un partenaire de**) et de qui, parmi les autres personnes du document, vous ou vos parents, puis **Relier**. L'enfant de quelqu'un qui a un partenaire va dans la famille de ce couple. **Pas encore sûr** laisse cela pour plus tard.
5. **Quelle est l'occasion ?** Un mariage, une naissance, un baptême, une remise de diplôme, un décès, un enterrement, un recensement, une réunion ou autre chose. Le genre de document pris à l'étape 2 en choisit une pour commencer (une page de recensement part sur Recensement, un acte de décès sur Décès), que vous pouvez changer. Si l'arbre l'a déjà, le guide demande **Est-ce le même ?**. Si oui, le document en devient une preuve. Sinon, donnez la date (une année suffit) et le lieu. Pour autre chose, **Qu'était-ce ?** la nomme si vous le savez ; laissé vide, c'est enregistré comme un évènement de type inconnu.
6. **Quel rôle ont joué les autres ?** Témoin, demoiselle d'honneur, garçon d'honneur, invité, officiant, membre de la famille, ou autre chose.

À la fin, choisissez **Enregistrer…**, commencez **Un autre document**, ou **Fermer**.

### Où va le fichier <a id="where-the-file-goes"></a>

Le genre de document que vous prenez décide à quels enregistrements le fichier est rattaché. Une photo va sur la source, la citation, l'occasion et tous ceux qui y figurent, donc elle apparaît dans leurs galeries et peut leur servir d'image. Une page de recensement, un acte ou une coupure de journal va seulement sur sa citation, pour qu'une page de recensement ne devienne pas la photo de tout le monde. Une lettre va sur la source, la citation et les personnes concernées.

Pour changer cela, cochez ou décochez **La source**, **Cette citation**, **L'occasion** et **Les personnes qui y figurent** sous **Joindre le fichier à**, dans **Qu'est-ce que c'est ?**. Votre choix vaut pour le reste de ce document.

### Plus de détails pour la citation <a id="more-details-for-the-citation"></a>

Sous **Qu'est-ce que c'est ?**, **Plus de détails pour la citation** ouvre les champs qu'écrit votre format de citation, pour que vous les remplissiez au passage au lieu de les ajouter plus tard un à un à la source et à la citation. Il reste fermé tant que vous ne l'ouvrez pas, et une fois ouvert il le reste la fois suivante.

Les champs viennent du format lui-même. Avec le format standard de Gramps, ce sont l'auteur, les informations de publication et l'abréviation de la source, et la page et la date de la citation. Avec l'un des modèles propres à l'arbre (voir [Citations](Citations.fr)), c'est ce que ce modèle utilise, comme **Place** sur la source et **Item** et **Film** sur la citation d'un document d'archives. Remplissez ce que vous savez et laissez le reste vide.

Sous les champs, le guide montre la citation telle qu'elle sera écrite, mise à jour pendant la saisie. Pour une nouvelle source, quand l'arbre a ses propres modèles, **Modèle de citation** montre la citation écrite avec chacun d'eux côte à côte, pour que vous choisissiez d'après l'aspect. En prendre un demande ce que ce format écrit. En prendre un autre que celui de l'arbre l'enregistre sur la source, donc toutes ses citations l'utilisent. Pour une page d'une source déjà dans l'arbre, le guide utilise le format de cette source et n'interroge que sur cette citation ; la source elle-même n'est pas changée.

### Partir d'un fichier déjà dans l'arbre <a id="starting-from-a-file-already-in-the-tree"></a>

Si la photo ou le document est déjà dans les médias de l'arbre, vous pouvez partir du fichier plutôt que du tableau. Sélectionnez-le dans la liste des médias (en liste ou par répertoires) et cliquez sur **Une piste ?** au-dessus de ses détails.

Cela ouvre un nouveau tableau des preuves, pas encore enregistré, avec le fichier déjà épinglé et le guide sur **Qu'est-ce que c'est ?**, donc vous n'avez pas à le rechercher. Ensuite tout fonctionne comme ci-dessus, et rien n'est enregistré avant que vous ne choisissiez **Enregistrer…** sur le tableau. Le bouton n'est là que pour ceux qui peuvent modifier l'arbre.

### Revenir en arrière, et reprendre plus tard <a id="going-back-and-picking-up-later"></a>

**← Retour**, à côté de la barre de progression, va à l'étape précédente. Vous pouvez aussi cliquer sur n'importe quelle partie déjà parcourue de la barre de progression pour y aller directement, et cliquer de nouveau pour revenir.

À une étape déjà répondue (le fichier, ce que c'est, où vous l'avez obtenu, l'occasion), le guide montre **Votre réponse**. **Continuer** poursuit sans rien changer. **Répondre à nouveau** reprend ce que cette réponse avait ajouté, pour que vous répondiez autrement. Il dit d'abord combien de points en suspens il va reprendre, en comptant tout ce qui s'y est ajouté depuis : répondre à nouveau à **Qu'est-ce que c'est ?** reprend aussi les personnes qui le citent. Les étapes sur ceux qui y figurent et le rôle qu'ils ont joué permettent simplement d'en ajouter ou de changer un rôle.

Si vous quittez le tableau en cours de route, le guide est gardé avec le travail non enregistré du dossier dans votre navigateur. Rouvrez le dossier et il est là où vous l'avez laissé. Reprendre un point en suspens depuis les Notes du dossier ou avec Ctrl+Z (⌘+Z) retire aussi sa réponse du guide. Une fois enregistrée, une réponse est dans l'arbre, donc le guide la montre mais ne propose pas d'y répondre à nouveau ; changez-la plutôt dans l'arbre.

Si vous abandonnez le dossier avant d'enregistrer, la boîte de dialogue de fermeture propose de supprimer aussi les fichiers que vous avez téléversés pour lui.

## Enregistrer <a id="saving"></a>

### Les points en suspens <a id="loose-ends"></a>

Les **Notes du dossier**, affichées dans le panneau latéral quand rien n'est sélectionné, listent vos points en suspens : chaque changement qui attend d'être enregistré, dans l'ordre. **Afficher** le trouve sur le tableau. **Enlever** le retire, avec tout ce qui en dépend. Ctrl+Z (⌘+Z) retire le dernier.

Les Notes du dossier ont aussi le nom du dossier, sa question et ses notes, et les **Questions ouvertes** : les cartes reliées à rien, les évènements encore sans preuve, ce qui reste à faire, et les photos et documents sans date. **Pas encore de preuve** liste chaque évènement une fois, qu'il soit lui-même épinglé ou qu'il appartienne à un individu ou à une famille du tableau. **Épingler** met sur le tableau celui qui n'y est pas, pour que vous puissiez y relier une source.

### Photos et documents sans date <a id="undated-photos-and-documents"></a>

Une photo, une numérisation ou un autre fichier épinglé qui n'a pas de date à lui figure sous **Quand a-t-elle été prise ?** si c'est une image, et sous **De quand date-t-il ?** pour tout le reste, comme un livre, une lettre ou un enregistrement sonore.

Un fichier rattaché à un évènement ou une citation datés n'y figure pas : sa date vient de là. Seuls comptent les évènements et citations que le tableau a chargés, donc un fichier rattaché à un évènement ailleurs dans l'arbre peut quand même y figurer jusqu'à ce que cet évènement soit sur le tableau ou appartienne à un individu ou à une famille qui y est.

### Enregistrer le tableau <a id="saving-the-board"></a>

**Enregistrer** montre chaque point en suspens avec une case. Décochez ceux dont vous n'êtes pas encore sûr ; ils restent sur le tableau pour plus tard. **Enregistrer** met tous ceux qui sont cochés dans l'arbre ensemble, en un seul changement dans l'Historique de l'arbre, donc un seul **Annuler** reprend le tout. L'avis après l'enregistrement a aussi cet Annuler. Le dossier lui-même (son nom, ses notes, ses cartes et ses notes adhésives) est enregistré avec.

Si quelqu'un d'autre a changé l'un de ces enregistrements depuis que vous avez ouvert le tableau, rien n'est enregistré et le tableau le dit, plutôt que d'écraser son changement. Rouvrez le tableau pour le voir.

Enregistrer demande des droits d'éditeur. Tous ceux qui peuvent voir l'arbre peuvent ouvrir un dossier, épingler des enregistrements et arranger le tableau. Leur disposition est gardée dans leur propre navigateur.

### Quand l'arbre change sous un dossier <a id="when-the-tree-changes-under-a-case"></a>

Quand vous ouvrez un dossier, une barre jaune dit si certaines de ses cartes ont changé dans l'arbre depuis son dernier enregistrement, ou ont été supprimées (**Les désépingler** les enlève), ou si un changement non enregistré demande un second regard parce que son enregistrement a changé depuis.

## Partager un dossier <a id="sharing-a-case"></a>

### Discuter d'un dossier <a id="discussing-a-case"></a>

**Discuter de ce dossier**, dans les Notes du dossier, lance une discussion à son sujet dans la [Messagerie](Messaging.fr). Une fois qu'elle existe, le bouton dit **Discuter du tableau des preuves**, et la discussion a un lien de retour vers le tableau. Un dossier doit être enregistré avant qu'on puisse en discuter.

### Rédiger le dossier <a id="writing-up-the-case"></a>

**Rédiger le dossier**, dans les Notes du dossier, transforme le tableau en un court document que vous pouvez continuer à modifier ailleurs. Il commence par le nom du dossier, sa question, son état et sa conclusion, et vos notes sur le dossier. Viennent ensuite **Qui est concerné** (les individus et familles épinglés), **Ce qui s'est passé** (leurs évènements par ordre de date, avec dates et lieux), **Preuves** (les sources, citations, photos et notes épinglées) et vos notes adhésives.

Chaque fait est suivi d'un petit numéro pour chaque citation qui l'appuie, et les notes de fin numérotées écrivent ces citations dans le format de citation de l'arbre. Seules les citations épinglées sur le tableau ont une note de fin, sauf si vous cochez **Notes de fin pour chaque citation de ces enregistrements**.

Dès qu'une citation ou une source épinglée a des faits ou un type de source (voir [Ce que dit une citation](#what-a-citation-says)), le document les donne aussi. Voir [Peser les preuves](#weighing-the-evidence) plus bas.

Le document montre le tableau tel qu'il est maintenant, points en suspens compris. **Copier** le met dans le presse-papiers avec ses titres et ses italiques, prêt à coller dans un traitement de texte ou un e-mail. **Enregistrer comme note** l'ajoute à l'arbre comme une note épinglée sur le tableau ; comme tout point en suspens, elle entre dans l'arbre quand vous enregistrez, et vous pouvez la reprendre d'ici là.

### Peser les preuves <a id="weighing-the-evidence"></a>

Quand les citations d'un dossier disent ce qu'elles montrent, son document s'en sert à trois endroits :

- **Preuves** est groupé en sources originales, dérivées et rédigées, avec les faits de chaque citation listés en dessous. Les photos, documents et notes viennent en dernier, dans un groupe à part.
- **Les faits et leurs preuves** est un tableau avec une ligne pour chaque fait et citation. Les lignes d'un même fait sont ensemble, pour que vous voyiez d'un coup d'œil qu'une date de naissance, par exemple, ne repose que sur des informations secondaires.
- Chaque note de fin numérotée ajoute ce que montre sa citation, par exemple source originale et, pour la date de décès, information primaire et preuve directe.

Le tableau couvre les mêmes citations que les notes de fin. Une note ne peut pas contenir de tableau, donc avec **Enregistrer comme note** il devient une liste sous chaque fait. Coller dans un traitement de texte garde le tableau. Un dossier où rien n'a été rempli est rédigé sans tout cela.

### Télécharger un dossier <a id="downloading-a-case"></a>

**Télécharger ce dossier**, dans les Notes du dossier, enregistre le dossier dans un fichier : le tableau, ses notes, et une copie de chaque enregistrement épinglé, à garder ou à partager. Les points en suspens pas encore enregistrés sont seulement listés.
