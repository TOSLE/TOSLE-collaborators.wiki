## Présentation rapide

CoreSql est une class PHP qui va nous permettre d’interagir avec notre base de données. Elle contient des attributs qui lui seront pour la génération des requêtes et l'exécution.

**Il est important de spécifie que l'on appel jamais la class CoreSql directement, nous devons passer par un model**

***

## Utilisation de base

### Le constructeur
Le constructeur va initialiser certains attributs : 
* **pdo** : contient l'objet PDO permettant de préparer et exécuter nos requêtes SQL
* **table** : CoreSql est capable de gérer un appel depuis un model ou un Repository. Pour les autres cas il sera probablement nécessaire d'ajouter des options à l'initialisation de cet attribut
* **columnBase** : Comme pour table, CoreSql gère les cas pour nos models et nos Repository. Cet attribut est utile pour la suite et nous permettra de récupérer la base de nos tables. Nous y reviendrons

### setColumns
Il s'agit d'une fonction appelé automatiquement par la fonction **save**. Elle permet de séparer les attributs de nos **models** et de **CoreSql**. En effet, les attributs de CoreSql ne doivent pas polluer les requêtes. **setColumns** va donc permettre l'initialisation de **columns** qui contiendra les attributs du model uniquement.

### save
**save** est une fonction primordiale, elle permet de gérer les **INSERT** et les **UPDATE**. Son fonctionnement pour déterminer le type de requête à effectuer est simple. Elle récupère l'attribut **'id'** du modèle et détecte s'il est **null** ou pas. S'il est null, c'est un **INSERT**, sinon, s'il a une valeur, c'est qu'il s'agit d'une **UPDATE**.

**save** ne prend aucun paramètre, il faut juste réaliser les **setter** sur nos modèles et faire un appel de la fonction **save** qui va automatiquement ajouter en base nos modifications.
***
## Utilisation avancée pour le SELECT
CoreSql possède une légère amélioration pour gérer le cas de nos requêtes SELECT. Nous avons réalisés des setters pour tous les types de condition que le **SELECT** peut avoir. On retrouve donc un setter pour : 
* le WHERE
* le ORDER BY
* le LIMIT / OFFSET
* le LEFT JOIN

Nous verrons après la récupération de données.

### WHERE
Nous avons tenté de réaliser un setter pour cette partie du select, qui soit le plus simple possible. C'est pour cela que notre setter ne prend qu'au maximum, 2 paramètres, l'un d'eux étant optionnel.

Voici la fonction : `public function setWhereParameter($parameterAnd, $parameterOr = null)`

Comme nous pouvons le voir, elle a bien deux paramètres. Le premier **parameterAnd** contient un tableau qui va concernant la partie "AND" du **WHERE**. Le second, optionnel car moins utilisés dans notre projet, contient la partie "OR". La décision de le rendre optionnel à été adopté pour simplifié les appels qui peuvent être fait de la façon suivante : `$object->setWhereParameter($parameterAnd)`

** Bien faire son setter

Pour bien réaliser le setter, on doit lui envoyer un ou deux tableaux. Voici la forme qu'ils doivent avoir : 
* parameterAnd : `$parameterAnd = ['LIKE' => ['colonneName' => 'value'], 'NOT LIKE => ['colonneName' => 'value']];` 
* parameterOr : `$parameterAnd = ['LIKE' => ['colonneName' => 'value'], 'NOT LIKE => ['colonneName' => 'value']];`  

La composition des tableaux est simple et ne comporte pas d'obligation d'ordre. Par exemple, vous pouvez spécifier les "NOT LIKE" en premier et les colonnes peuvent être setter dans n'importe quel ordre. Mais revenons à leur composition.

Nous avons deux tableaux pour deux catégories, les **OR** et les **AND**. Les deux ont la même structure, ils contiennent au plus, deux sous tableaux a placer dans l'ordre que l'on souhaite. Ces deux sous tableaux ont besoin d'avoir en **key** : 
* **LIKE**
* **NOT LIKE**

Encore une fois les deux fonctionnent de la même manière, en clé (**key**) nous retrouverons le nom de l'attribut, la colonne sans la base (ce qui est après le "_") et en valeur, le critère de recherche.

Ainsi : 
* `$parameterAnd = ['LIKE' => ['id' => '5'], 'NOT LIKE => ['title' => 'test']];` 

donnera : `WHERE article_id LIKE '5' AND article_title NOT LIKE 'test'`

NB : La requête précédente est un exemple !  

### ORDER BY
Afin de pouvoir générer des requêtes SELECT de manière simple et pour faire dans la continuité du **WHERE**, une fonction de type **setter** pour la partie **ORDER BY** a été créée.

Voici la fonction : `public function setOrderByParameter($arrayOrder)`

Ici, nous n'avons pas de paramètre optionnel, mais un tableau. Ce tableau est plus simple à l'utilisation que notre setter **WHERE**. Voici l'utilisation de notre fonction : 

Déclaration : `$arrayOrder = ['columnName' => 'ASC', 'columnName' => 'DESC']`

Comme on peut le voir, c'est un tableau avec **clé** / **valeur** où la clé est notre nom de colonne sans la base de notre table, à savoir ce qui se trouve après le '_' et la valeur correspond à : 
* ASC -> Croissant
* DESC -> Décroissant

Moins compliqué que le **WHERE** non ? :smiley: 

### LIMIT / OFFSET
Afin de pouvoir générer des requêtes SELECT de manière simple et pour faire dans la continuité du **WHERE** et du **ORDER BY**, une fonction de type **setter** pour la partie **LIMIT** a été créée.

Voici la fonction : `public function setLimitParameter($limit, $offset = 0)`

Pas de tableau pour cette fonction, juste des paramètres de type "integer". Voici l'utilisation de notre fonction : 
* **$limite** prend le nombre de ligne à sélectionner
* **$offset** correspond à la ligne de départ pour la sélection, par défaut à 0

Exemple 1 : "Nous souhaitons prendre les 5 premières entrées de notre table"
* `$object->setLimitParameter(5)`
OU
* `$object->setLimitParameter(5, 0)`

Exemple 2 : "Nous souhaitons prendre les 5 entrées de notre table, mais ne pas sélectionner les X premières"
* `$object->setLimitParameter(5, X)`

N.B : Pour cet exemple, nous partons du principe que notre **$object** a été correctement initialisé

### LEFT JOIN
Fonction cruciale de notre noyau. La fonction permettant d'initialiser le **LEFT JOIN**

**Comment elle marche ?**

Voici la fonction : `public function setLeftJoin($joinParameter, $whereParameter = null)`

Comment on peut le voir, elle a un paramètre obligatoire et un paramètre optionnel. On peut en effet rajouter un paramètre **WHERE** que l'on veut dans notre table **JOIN**. 

Le paramètre important est donc le premier. Pour utiliser cette fonction, c'est très simple : 
<pre> 
$joinParameter = [
 "table_to_join" => [
 "columnName_in_origin_table"
 ]
];
</pre>
**table_to_join**, c'est le nom de notre table de jointure, il ne faut pas spécifier la partie du nom avant le "_". Pour notre cas, on ne spécifie donc pas "tosle_".

**columnName_in_origin_table**, c'est un point **CRUCIAL**, on donne le nom de la colonne à joindre dans notre table d'origine ! 
Par exemple : 
Nous avons nos blog et voulons rechercher des catégories de nos blogs...
<pre> 
$joinParameter = [
 "categoryblog" => [
 "blog_id"
 ]
];
</pre>

** Le paramètre WHERE**

Le tableau à spécifier est le même, seulement, on rajoute une valeur à notre colonne.

Pour appliquer le **WHERE**, c'est le même procédé pour le nom de colonne, on spécifie la table d'origine : 
<pre>
$whereParameter = [
"categoryblog" => [
"blog_id" => $value
]
];
</pre>
