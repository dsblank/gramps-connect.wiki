<!-- translated-from-sha: 99d3ca9d5df7 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](GOQL) · [Deutsch](GOQL.de) · [Español](GOQL.es) · [Nederlands](GOQL.nl) · [简体中文](GOQL.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# GOQL

Chaque vue de liste dans Gramps Connect (Individus, Familles, Évènements, et ainsi de suite) a un champ de recherche. Par défaut, y
saisir effectue une correspondance rapide en texte simple sur la
poignée de champs courants de cette vue (pour Individus : ID Gramps et
nom ; pour Lieu : ID, titre et nom du lieu ; et ainsi de suite) : suffisant pour la plupart des recherches quotidiennes, et le
comportement par défaut parce que c'est plus simple qu'un langage de
requête.

À côté du champ se trouve une case à cocher : **« Utiliser le Gramps
Object Query Language ».** L'activer, et ce même champ accepte à la
place une condition GOQL complète (gramps-object-query-language), un
petit langage construit spécifiquement pour interroger les enregistrements de
Gramps, capable de choses qu'une correspondance en texte simple ne peut
absolument pas toucher : atteindre à travers des relations (une
jointure, en termes de base de données, « chaque famille dont la mère
et le père partagent un nom de famille »), et même remonter à travers
elles en sens inverse (« chaque note vers laquelle plus rien ne
pointe »). Cette page s'adresse à quiconque veut écrire une de ces
conditions : aucune expérience de programmation nécessaire.

![Activer GOQL dans la zone de recherche de la liste des individus et saisir 'London' in birth.place.title, qui va de chaque personne au lieu de son évènement de naissance : la liste se réduit aux 18 personnes nées à Londres](images/goql.gif)

GOQL est aussi ce qui fait fonctionner les appels
`filter()`/`db.get_number_of()` des [Gramplets](Gramplets.fr) et
l'argument `where=` de `people()`/`families()`/etc. : la même syntaxe
que l'on taperait dans le champ de recherche avec la case cochée
fonctionne aussi depuis le code Python d'une extension. (`db.
get_number_of()`/l'ancien `count()` tout court sont des fonctions de
l'API Gramplet pour compter les enregistrements correspondants, pas le
`any`/`len` propre à GOQL couvert plus bas : une chose différente, le
même nom.)

Vous ne voulez pas du tout l'écrire à la main ? Le bouton
**« Filtres »** à côté du titre de chaque liste propose des dizaines de
règles courantes sous forme de simples cases à cocher, combinables
avec ET/OU, imbricables, et niables, et construit dessous exactement
le même GOQL, affiché en lecture seule pour voir ce qu'il a écrit. Voir
la liste des fonctionnalités de la page Aperçu à ce sujet. Son
« + Nouvelle règle personnalisée… » est le seul endroit dans cette
boîte de dialogue qui accepte encore une condition GOQL brute à la
main, même syntaxe que toute cette page : une fois enregistrée et
nommée, elle est réutilisée comme une case à cocher ordinaire à partir
de là, jamais retapée.

## L'idée de base <a id="the-basic-idea"></a>

Une requête s'écrit toujours dans le contexte d'une vue (Individu, Famille, Évènement, et ainsi de suite), et n'est qu'une seule
condition :

```python
surname == 'Smith'
```

Cela se lit comme : *dans la vue Individu, trouver les enregistrements où le nom
de famille est égal à 'Smith'*. La vue dans laquelle on cherche fixe le
type d'enregistrement auquel la condition s'applique.

Quelques symboles reviennent sans cesse :

| Symbole | Signification |
|--------|-------|
| `==`, `!=` | est égal à / est différent de |
| `<`, `<=`, `>`, `>=` | est inférieur à, au plus, supérieur à, au moins (plus tôt/plus tard, plus petit/plus grand) |
| `and`, `or`, `not` | combiner des conditions, ou en inverser une |
| `in [ ... ]` | correspond à l'une quelconque d'une liste de valeurs |
| `'texte' in field` | correspond si `field` contient `'texte'` n'importe où |
| `like(field, 'motif')` | correspond à un motif de texte, où `%` signifie « n'importe quoi » |
| `regex(field, 'motif')` | correspond à une expression régulière, pour ceux qui les connaissent déjà |

Les valeurs textuelles vont entre apostrophes simples (`'Smith'`) ; pas
les nombres (`1968`).

## Combiner des conditions <a id="combining-conditions"></a>

`and` exige que les deux côtés soient vrais ; `or` n'en a besoin que
d'un. Les deux se lisent naturellement : `gender == Person.MALE and
surname == 'Smith'` trouve chaque homme nommé Smith, tandis que
`given_name == 'John' or surname == 'Doyle'` trouve tous ceux nommés
John *ou* n'importe qui nommé Doyle. Mélanger les deux fonctionne comme l'arithmétique ordinaire, où la multiplication passe avant l'addition : `and` est vérifié avant `or`, mais les parenthèses
rendent l'intention claire dans tous les cas : `(gender == Person.MALE
and surname == 'Smith') or given_name == 'Mary'` trouve chaque Smith
masculin, plus quiconque nommé Mary de n'importe quel genre.

`not` inverse une condition, correspondant chaque fois que ce qu'elle
contient *n'est pas* vrai : `not (surname == 'Smith')` désigne tous
ceux dont le nom de famille n'est pas Smith. Les comparaisons peuvent
aussi être enchaînées, comme le permet le vrai Python : `Date('Jan 1,
1900') < birth.date.sortval < Date('Jan 1, 1950')` trouve tous ceux nés
strictement entre ces deux dates, en une ligne au lieu de deux jointes
par `and`.

## Correspondance de texte <a id="matching-text"></a>

Au-delà d'un simple `==`, quelques façons plus souples de faire
correspondre du texte couvrent la plupart des recherches quotidiennes.
`given_name in ['John', 'Jane']` correspond à n'importe quel nom de la
liste : en ajouter autant que voulu. `'an' in given_name` correspond
n'importe où dans le nom (Jane, Alexander, Susan, …) sans avoir besoin
de caractères génériques. `like(field, 'J%')` correspond à un motif où
`%` signifie « n'importe quoi », `like(given_name, 'J%')` correspond
donc à John, Jane, James, et ainsi de suite. Pour ceux déjà à l'aise
avec les expressions régulières, `regex(field, 'motif')` est encore
plus puissant : `regex(surname, '^[SD]')` trouve chaque Smith et Doyle
d'un coup, quelque chose que `like(...)` ne peut pas exprimer sans
écrire une condition séparée pour chaque lettre de départ.

## Atteindre des enregistrements liés <a id="reaching-related-records"></a>

Un champ n'a pas besoin de résider directement sur l'enregistrement recherché.
`birth` et `death` mènent d'une personne à son évènement de naissance
ou de décès, `birth.date.sortval` est donc la date de cet évènement, et
`birth.place.title` va un pas plus loin, jusqu'au lieu de cet
évènement. La même idée fonctionne sur d'autres types d'enregistrements :
`father` et `mother` mènent d'une famille au propre enregistrement Individu de
chaque parent (`father.surname == 'Smith'`), `source` mène d'une
citation à ce qu'elle cite, et `enclosed_by` mène d'un lieu au lieu qui
l'englobe (le comté d'une ville, par exemple : et cela s'enchaîne avec
lui-même, `enclosed_by.enclosed_by.title` remonte donc de deux
niveaux).

Les deux côtés d'une comparaison peuvent être l'un de ces chemins, pas
seulement une valeur fixe, ce qui rend possible une requête comme
« familles où la mère et le père partagent un nom de famille » :
`father.surname == mother.surname`. Enchaînement et comparaison se
combinent librement : `father.birth.date.sortval < Date('Jan 1,
1850')` fait deux pas depuis une famille (vers le père, puis vers *son*
évènement de naissance) pour trouver des générations plus anciennes
sans savoir à l'avance qui elles sont.

Il n'y a pas de limite au nombre de ces sauts qu'un chemin peut
traverser, et chaque saut peut atterrir sur un type d'enregistrement
entièrement différent. En partant de la vue Famille,
`father.birth.place.title == 'Chicago, Cook, Illinois, USA'` mène de la
famille au propre Individu du père, de là à son Évènement de naissance,
et de là au Lieu de cet évènement : trois sauts à travers trois types
d'enregistrements différents, se terminant au nom du lieu, tout en une seule
ligne. Le même enchaînement fonctionne depuis n'importe quelle vue,
dans toute combinaison que les relations ci-dessus permettent.

## Collections : `any` et `len` <a id="collections-any-and-len"></a>

Un individu a exactement un évènement de naissance, mais un nombre quelconque d'enfants, de notes, de citations ou de médias rattachés : il faut pour cela une autre sorte de vérification. `any(c.given_name == 'Steve' for c in children)` correspond à une famille si *n'importe lequel* des enfants remplit la condition ; sans condition (`any(n for n in notes)`), on demande simplement si quelque chose est rattaché, et c'est ainsi que `not any(n for n in notes)` trouve les individus sans aucune note. `len(...)` demande « combien » au lieu d'« au moins un » : `len([c for c in children]) > 2` trouve les familles de plus de deux enfants, et `len([c for c in children if c.gender == Person.MALE]) > 1` restreint cela aux seuls fils. On peut comparer deux comptes entre eux : `len([c for c in child_ref_list if c.frel == "Birth" and c.mrel == "Birth"]) == len(children)` trouve les familles où tous les enfants le sont par naissance des deux parents.

La liste peut aussi recueillir un champ de chaque entrée, et `distinct(...)` autour compte chaque valeur différente une seule fois : `len(distinct([f.father for f in parent_families])) > 1` trouve les individus qui ont plus d'un père dans l'ensemble de leurs familles parentales (un homme qui est père dans deux d'entre elles compte une fois), et `len(distinct([e.place for e in events])) > 1` ceux dont les évènements ont eu lieu à plus d'un endroit. Les entrées où le champ est vide sont omises, donc `len([f.father for f in parent_families])` compte les familles qui ont un père. Pour l'instant, `distinct` ne peut qu'être compté, et demande GOQL 0.5.19 ou plus récent sur le serveur.

Pour suivre une entrée d'une collection, indexez-la : `parent_families[0]` est la première famille parentale d'un individu, que Gramps traite comme ses parents principaux, et le chemin continue à partir de là comme après `father` ou `birth`. `parent_families[0].father.primary_name` est le père d'un individu et, depuis la vue Familles, `father.parent_families[0].father.birth.place.title == father.birth.place.title` trouve les familles dont le père est né au même endroit que son propre père. Il en va de même pour `families[0]`, `children[0]`, `citations[0]` et les autres collections de l'enregistrement. Un individu sans famille parentale n'a simplement pas de valeur à cet endroit.

Une fois qu'on a suivi un lien ainsi, une collection de l'autre côté peut elle aussi seulement être indexée : `parent_families[0].children[0].gender` fonctionne, mais pas `len(parent_families[0].children)`, et la complétion par Tab la propose donc sous la forme `children[`. Pour compter, utilisez la liste d'enfants propre à la famille : `len(parent_families[0].child_ref_list) - 1` est le nombre de frères et sœurs d'un individu dans sa famille parentale principale. Faire un calcul sur un tel compte, après un lien, demande GOQL 0.5.21 ou plus récent sur le serveur.

Pour choisir selon une condition plutôt que selon une position, prenez une entrée d'une liste en compréhension : `[a.value for a in attribute_list if a.type == 'Occupation'][0] == 'Farmer'` trouve les individus dont le premier attribut Occupation est Farmer, et `[f for f in parent_families if f.father.surname == 'Smith'][0].mother.primary_name` continue de la même façon dans la famille choisie.

Pour les attributs, il existe un raccourci : `attribute_list['Occupation'].value == 'Farmer'` signifie la même chose que la compréhension ci-dessus. Il fonctionne pour les types d'attribut de Gramps et pour ceux que vous avez inventés (« Film », « Hair color »), sur l'enregistrement lui-même ou à un lien de distance (`source.attribute_list['Film'].value` depuis une citation).

## Références inverses : `backlinks` <a id="reverse-references-backlinks"></a>

Chaque collection ci-dessus mène *vers l'extérieur* : les propres
enfants d'une famille, les propres notes d'une personne. `backlinks`
est la seule collection qui mène dans l'autre sens : quelque chose
d'autre dans l'arbre pointe-t-il *vers* cet enregistrement ? Elle est
disponible depuis chacun des dix types d'enregistrements, même ceux sans
propres collections vers l'extérieur (une Étiquette n'a pas d'enfants
ni de notes propres, mais beaucoup d'enregistrements peuvent être étiquetés,
la propre condition `backlinks` de `Tag` trouve donc les étiquettes que
rien n'utilise) :

```python
not any(bl for bl in backlinks)                                    # rien ne référence cette fiche du tout
any(bl._class == 'Person' for bl in backlinks)                     # au moins un Individu la référence
any(bl for bl in backlinks) and len([bl for bl in backlinks]) > 1  # référencée par plus d'une chose
```

C'est ce qui rend possible une requête comme « chaque source que plus
personne ne cite » ou « chaque lieu sans évènement enregistré à cet
endroit » : `not any(bl for bl in backlinks)`, exécutée dans la vue
Source ou Lieu.

`_class` est le seul champ qu'une condition `backlinks` peut tester : le propre type d'enregistrement du référent (`'Person'`, `'Family'`, …). Puisque
le référent d'un rétro-lien peut être n'importe lequel des dix types
d'enregistrements à la fois, `_class` ne peut pas être suivi plus profondément
comme le permettrait une relation normale (il n'y a pas de `_class.primary_name`), mais il accepte `in`/`not in` contre une liste :

```python
any(bl._class in ['Person', 'Family'] for bl in backlinks)
any(bl._class != 'Media' for bl in backlinks)
```

`len([bl for bl in backlinks])` fonctionne exactement comme `len(...)`
ci-dessus.

## Calculs <a id="arithmetic"></a>

Les nombres peuvent être additionnés, soustraits, multipliés et divisés
: `+`, `-`, `*`, `/`, et `//` pour arrondir à l'entier inférieur.
`death.date.dateval[2] - birth.date.dateval[2] > 90` trouve les
personnes décédées plus de 90 ans après leur année de naissance ;
`(death.date.sortval - birth.date.sortval) // 365` compte plutôt les
années entières entre les dates exactes (`sortval` compte des jours).
Depuis la vue Familles, `mother.birth.date.dateval[2] >
father.birth.date.dateval[2] + 10` trouve les mères de plus de dix ans
plus jeunes que le père.

Une date n'est pas un nombre en soi : utilisez donc son `.sortval` ou
son `.dateval[2]` (l'année). Lorsqu'une valeur manque, comme un décès
non enregistré ou un évènement de naissance saisi sans date, le résultat
est vide plutôt que faux.

### Assembler du texte <a id="joining-text"></a>

`+` assemble aussi du texte : `primary_name.first_name + ' ' + primary_name.surname_list[0].surname` donne « John Smith », ce qui fait une colonne utile (voir plus bas). On ne peut pas assembler un texte et un nombre, et s'il manque une partie, le résultat est vide.

### Prendre la première valeur non vide <a id="picking-the-first-value-that-isnt-empty"></a>

`or` entre deux valeurs donne la première qui n'est pas vide : `primary_name.call or primary_name.first_name` est donc le prénom usuel d'un individu, ou son prénom s'il n'en a pas. Cela marche aussi avec des nombres : `birth.date.dateval[2] or death.date.dateval[2]` est l'année de naissance, ou celle du décès quand la naissance n'a pas de date. Mettez-le entre parenthèses pour le combiner avec autre chose : `(primary_name.call or primary_name.first_name) + ' ' + primary_name.surname_list[0].surname`. Dans un filtre, comparez-le à quelque chose, comme `(primary_name.call or primary_name.first_name) == 'Will'` ; `or` entre des conditions fonctionne comme avant.

Assembler du texte et choisir une valeur avec `or` demandent GOQL 0.5.28 ou plus récent sur le serveur.

## Dates

`Date('...')` comprend le texte de date ordinaire, `birth.date.sortval
>= Date('Jan 1, 1968')` trouve donc tous ceux nés à cette date ou
après. Une chose à savoir : `sortval` est toujours un point unique
dans le temps, sans qualificatif « vers », « avant » ou « estimé »
attaché : une date de naissance saisie comme « avant 1968 » a le
*même* `sortval` que le simple « Jan 1, 1968 », une comparaison `>=`
compterait donc cette personne comme née à cette date ou après, même
si « avant » signifie le contraire. Quand cette distinction compte,
comparer plutôt `birth.date.modifier` à une constante nommée, comme
`Date.MOD_ABOUT`.

## Constantes nommées <a id="named-constants"></a>

Certains champs, comme le genre d'une personne ou la confiance d'une
citation, se comparent à une constante nommée plutôt qu'à un nombre
brut, `gender == Person.MALE` ou `confidence >= Citation.CONF_HIGH`, tirées directement de Gramps lui-même pour qu'elles ne dérivent jamais
de ce que Gramps stocke réellement.

### Comparer un type à son nom <a id="comparing-a-type-with-its-name"></a>

Un type, comme celui d'un évènement, celui de la relation d'une famille ou celui du lien d'un enfant avec un parent, peut être comparé à son nom : `type == 'Census'` dans les évènements, `type in ['Birth', 'Baptism']`, `birth.type == 'Baptism'` dans les individus, ou `any(c.frel == 'Adopted' for c in child_ref_list)` dans les familles. Les majuscules ne comptent pas. Le nom peut être celui de Gramps en anglais ou celui de la langue dans laquelle Gramps tourne sur le serveur.

Un nom que Gramps n'a pas parmi les siens est pris comme un type personnalisé que vous avez inventé, donc `type == 'Tax list'` trouve les évènements dont le type a été saisi « Tax list ». C'est la seule façon de demander un type personnalisé précis ; les constantes nommées ci-dessus ne couvrent que ceux de Gramps.

Comparer un type à son nom demande GOQL 0.5.20 ou plus récent sur le serveur.

## Afficher une valeur dans une colonne <a id="showing-a-value-as-a-column"></a>

Les mêmes chemins qui filtrent peuvent aussi être affichés : la boîte de
dialogue Colonnes d'une liste (l'engrenage à côté de son titre) ajoute
une colonne pour n'importe quelle expression, comme `birth.place.title`
ou `len(citations)`. Voir [Les colonnes d'une
liste](Search-and-Filters.fr#a-lists-columns).

## Ce que GOQL ne peut pas faire <a id="things-goql-cant-do"></a>

GOQL est un petit ensemble fixe de briques de base, pas un langage de
programmation complet : tout ce qui sort des motifs ci-dessus est
rejeté avec une erreur plutôt que deviné.

## En savoir plus <a id="learning-more"></a>

Cette page couvre les motifs quotidiens ; le propre bouton « i » du
champ de recherche, à côté du champ de recherche de chaque vue, liste
les champs et relations exacts disponibles pour *cette* vue. Pour la
référence de syntaxe complète, chaque opérateur, relation, collection
et cas particulier, avec le raisonnement derrière chacun, voir
[`where_expr.md`](https://github.com/dsblank/gramps-object-query-language/blob/main/docs/where_expr.md)
dans le dépôt
[gramps-object-query-language](https://github.com/dsblank/gramps-object-query-language),
le projet sur lequel GOQL est construit.
