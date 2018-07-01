# Prérequis 

Il peut être utile de lire cette section avant : [[Appliquer des paramètres aux SELECT]]

# Introduction 

Il existe deux méthodes récupérations des données, le **GETDATA** et **GETONEDATA**.

# Récupérer des données

La méthode **GETDATA** : `public function getData($target)`

Pour utiliser cette fonction, il est nécessaire d'envoyer en paramètre un tableau des cibles que l'on veut récupérer, les cibles sont les champs visés.

Ainsi, notre tableau ressemblera à : 
<pre>
$target = [
'champ1',
'champ2',
'etc'
];
</pre>

Ensuite, on appel notre fonction avec ce paramètre.

## Récupérer des champs des tables de jointures
**IMPORTANT**, pour rechercher ces champs, il faut obligatoirement appliquer le paramètre **LEFT JOIN**.

Pour rechercher une donnée dans une des tables de jointure de notre requête, il faut la renseigner entière en ajoutant un '_' devant pour que le traitement de la fonction l'identifie comme étant une colonne d'une autre table. Exemple des blogs: 
<pre>
$target = [
'id', // champ de la table BLOG
'title', // champ de la table BLOG
'_categoryblog_id' // champ de la table CATEGORYBLOG
'etc'
];
</pre>

## Format de la réponse

La fonction retourne un tableau d'objet. Pour nos exemples on utilise le model **BLOG**. Du coup notre tableau sera un tableau d'objet **BLOG**. Pour la parcourir : 
<pre>
foreach($arrayRetournerParLaFonction as $blog){
/*
Ici, avec $blog, on peut utiliser les méthodes du model BLOG, à savoir les GETTER et SETTER
*/
echo $blog->getId();
echo '<br>';
echo $blog->getTitle();
}
</pre>

# Récupérer d'une donnée

La méthode **GETDATA** : `public function getOneData($target)`

Cette méthode marche exactement comme notre fonction '`public function getData($target)`', la seule différence se fait sur l'élément retourné.

## Format de la réponse

**GetOneData ne retourne aucune réponse**, car elle applique les éléments trouvés directement dans notre objet. Ainsi, dans notre exemple : 
<pre>
$Blog = new Blog();
/*
Ici, on placera nos paramètres et nos cible
*/
$Blog->getOneData($target); // Récupération des cibles et stockage dans $Blog
// Nous pouvons à présent utilisez nos cibles
echo $Blog->getId();
</pre>

J'espère que ce tutoriel aura été utile :)