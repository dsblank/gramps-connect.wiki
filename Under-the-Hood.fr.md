<!-- translated-from-sha: 6861c1849d85 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Under-the-Hood) · [Deutsch](Under-the-Hood.de) · [Español](Under-the-Hood.es) · [Nederlands](Under-the-Hood.nl) · [简体中文](Under-the-Hood.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Sous le capot

Notes d'implémentation qui ne s'intègrent pas dans le fil narratif de
[Architecture](Architecture.fr) : des détails utiles à connaître si vous
déboguez quelque chose, vérifiez ce que l'application stocke et où, ou
vous demandez pourquoi elle se comporte d'une certaine façon.

## Stockage navigateur : `sessionStorage` vs `localStorage` <a id="browser-storage-sessionstorage-vs-localstorage"></a>

Les deux sont délimités au **profil de navigateur + origine**, pas à
qui est connecté. Si l'Utilisateur A se déconnecte et que l'Utilisateur
B se connecte sur le même navigateur (même machine, même profil de
navigateur), l'onglet de l'Utilisateur B démarre avec ce que le
stockage de cette origine contenait déjà : sauf si l'application
l'efface explicitement ou lui applique un espace de noms. Gramps
Connect répartit son stockage côté client entre les deux API exactement
selon cette ligne :

**`sessionStorage`** (`app/src/auth/auth.ts`) contient le jeton
d'accès, le jeton de rafraîchissement, le nom d'utilisateur et l'écart
entre l'horloge du serveur et celle du navigateur. `logout()` efface
explicitement les quatre, et `sessionStorage` lui-même ne survit pas à un
onglet fermé : une nouvelle connexion démarre donc toujours propre, et
rien ici ne fuit entre utilisateurs.

Les jetons d'accès durent 15 minutes. L'application en renouvelle un peu
avant son expiration, en jugeant l'expiration selon l'horloge du serveur
(mesurée à chaque nouveau jeton), pour qu'un navigateur dont l'horloge est
décalée n'envoie pas de jetons expirés. Une requête qui part malgré tout
avec un jeton expiré, typiquement une requête lancée juste avant la mise
en veille de l'ordinateur, est renvoyée une fois avec un jeton renouvelé
(`apiFetch()`), et une image qui ne se charge pas réessaie avec le jeton
actuel, si bien qu'au réveil de l'ordinateur aucune partie de la page ne
reste en échec.

**`localStorage`** contient les préférences d'interface et, contrairement aux jetons d'authentification, **rien de tout cela n'est effacé à la déconnexion**.

Toutes les clés, dans les deux stockages, sont définies dans un seul fichier, `app/src/store/storageKeys.ts`, et suivent un seul modèle : `gramps-connect:<camelCaseName>`, avec des parties séparées par `:` pour les clés construites à l'exécution (`gramps-connect:blogDraft:<treeId>:<username>`). Un test échoue si un autre fichier écrit une clé en toutes lettres ; une nouvelle clé doit donc être ajoutée là et marquée soit comme un réglage (couvert par l'export, l'import et la réinitialisation des réglages dans les Préférences), soit comme exclue (connexion, état propre à l'onglet, historique des visites et de l'activité).
Le choix clair/sombre de Mantine y est déplacé aussi, sous `gramps-connect:colorScheme`.

Quelques exemples :

| Clé | Portée | Fichier |
|---|---|---|
| `gramps-connect:homePerson` | par arbre (indexée par `getTreeId()`) | `app/src/store/homePersonPreference.ts` |
| `gramps-connect:columnWidths` | globale | `app/src/store/columnWidths.ts` |
| `gramps-connect:treeManualExpand` | globale | `app/src/store/treeExpandPreference.ts` |
| `gramps-connect:asideWidths` | globale | `app/src/App.tsx` |
| `gramps-connect:mapViewport` | globale | `app/src/components/visuals/MapCanvas.tsx` |
| `gramps-connect:browserNotifications` | globale | `app/src/store/browserNotifications.ts` |

Les anciennes versions utilisaient des noms disparates (`gramps-connect_column_widths`, `gramps-connect.lang`, `mantine-color-scheme-value`, ...). `app/src/store/storageMigration.ts` les déplace une seule fois vers les nouveaux noms, au démarrage, avant que quoi que ce soit ne les lise, y compris les clés de connexion, si bien que personne n'est déconnecté par la mise à jour.

Aucune n'a d'espace de noms par utilisateur, et seule `homePerson` en a un par arbre. Effet pratique : sur une machine partagée, la prochaine personne à se connecter (même dans un arbre différent, pour les clés globales) hérite des largeurs de colonnes, des tailles de panneaux, du cadrage de la carte et du réglage des notifications de l'utilisateur précédent et, si c'est le même arbre, de son choix d'individu par défaut. Rien de sensible n'est exposé (aucune donnée d'arbre ni aucun identifiant ne se trouve ici, seulement des préférences d'affichage), mais c'est un comportement réel qu'un utilisateur pourrait remarquer et sur lequel il pourrait poser des questions.

Si une isolation par utilisateur est un jour souhaitée, la solution est
le même schéma que `homePersonPreference.ts` utilise déjà pour la
délimitation par arbre : indexer l'objet stocké par ID utilisateur (ou
nom d'utilisateur) au lieu de, ou en plus de, l'ID d'arbre.

## Panneau lié/détail : redessin instantané en cas de nouvelle visite <a id="relateddetail-pane-instant-repaint-on-revisit"></a>

La récupération par enregistrement (`fetchObjectExtended`,
`app/src/store/objectDetail.ts`) du panneau supérieur droit (et du bas
« Détail de référence ») s'appuie sur un petit cache en mémoire,
« stale-while-revalidate », indexé par vue + handle et plafonné à 50
entrées (évincées en LRU). Quitter un enregistrement puis y revenir redessine
immédiatement le dernier détail connu au lieu d'afficher un indicateur
de chargement : les vues de liste sous-jacentes (`DataTable`) le
faisaient déjà via leur propre cache persistant `ViewStore`/SQLite
(voir [Architecture](Architecture.fr)) ; cela comble la même lacune pour
le panneau de détail, qui auparavant récupérait tout depuis zéro à
chaque montage.

Ce n'est pas un vrai cache au sens « éviter la récupération » : chaque
montage appelle toujours `fetchObjectExtended` exactement comme avant
et écrase l'entrée du cache avec le résultat frais. Comme les clés
`localStorage` ci-dessus, c'est un cache au niveau du module : non
effacé à la déconnexion ou au changement d'arbre.

Le panneau récupère aussi à nouveau chaque fois que la
[synchronisation en direct](Architecture.fr#live-sync) signale
*n'importe quel* changement de l'arbre, pas seulement un changement à
sa propre (vue, handle). Le chemin normal de la synchronisation en
direct n'incrémente que la révision d'un `ViewStore` pour un
changement correspondant à la propre table/handle de ce store, ce qui
est précis pour les vues de liste mais insuffisant ici : une
modification apportée à un *autre* enregistrement intégré dans les références
résolues de celle-ci (le texte d'une Note, la date d'un Évènement
ramenée via `extend=all`/rétro-liens) ne déclencherait sinon aucune
nouvelle récupération, et resterait donc obsolète jusqu'à ce que le
panneau soit remonté. Récupérer à nouveau à chaque changement de
l'arbre échange un peu de trafic de requêtes supplémentaire contre la
correctitude, plutôt que de redériver quels handles sont intégrés : cette forme varie selon le type d'objet (voir
[Modèle de données et édition](Data-Model-and-Editing.fr)).
