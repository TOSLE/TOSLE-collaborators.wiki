# Les models de TOSLE

Emplacement : `Src/Models`

## A quoi servent-ils ?

Ils servent simplement à lié vos tables de base de données à votre Framework. On y retrouvera donc principalement les getters et setters.

## Comment manipule t-on les données avec la base de données

Les models héritent de **CoreSql**. Il est donc possible d'effectuer les requêtes d'insertions, de récupérations et de suppressions comme le wiki du **CoreSql** l'indique.

De manière générale, il suffira de faire les éléments suivant pour insérer une nouvelle donnée en base :

<pre>
$Model = new Model();
$Model->setName("MyName");
$Model->setAge(18);
$Model->save();
</pre>
Le code précédent ajoute une nouvelle donnée dans la table **Model**. Si nous voulions modifier la ligne et non pas l'ajouter, il aurait suffit de le faire de cette manière : 

<pre>
$Model = new Model();
$Model->setId(1);
$Model->setName("MyName");
$Model->setAge(18);
$Model->save();
</pre>
Le code précédent modifie la ligne ayant pour clé primaire l'identifiant 1.