## Présentation rapide

CoreSql est une class PHP qui va nous permettre d’interagir avec notre base de données. Elle contient des attributs qui lui seront pour la génération des requêtes et l'exécution.

**Il est important de spécifie que l'on appel jamais la class CoreSql directement, nous devons passer par un model**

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

## Utilisation avancée pour le SELECT
CoreSql possède une légère amélioration pour gérer le cas de nos requêtes SELECT. Nous avons réalisés des setters pour tous les types de condition que le **SELECT** peut avoir. On retrouve donc un setter pour : 
* le WHERE
* le ORDER BY
* le LIMIT BY / OFFSET
* le LEFT JOIN

### WHERE

