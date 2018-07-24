# Definitions

Les models sont des classes qui font appel au coreSql on utilise les setter et getter .
 On fait appel au variable qui correspondent aux tables dans notre base pour préparer des requêtes ce fichier est également appelé dans les repository afin de faciliter le traitement des données et d'alléger le code . 


# En pratique : 
 
Le fichier fait référence à la table dans notre base de donnée , les models permettent l'utilisation de requête au sein des repository

# Exemple : 

Cette fonction retourne les commentaires appartenant à un utilisateur, permet l'identification d'un commentaire et retourne son proprietaire 



 public function getBlogCommentByIdentifier($_identifier, $_value)
    {
        switch($_identifier){
            case 'getuser':
                $paramIdentifier = 'comment';
                $opposite = 'user';
                break;
            default:
                return 0;
                break;
        };
        $target = ["id", "blogid", "userid", "commentid"];
        $parameter = [
            "LIKE" => [
                $paramIdentifier.'id' => $_value
            ]
        ];
        $this->setWhereParameter($parameter);
        $array = $this->getData($target);
        $returnArrayId= [];
        foreach($array as $category) {
            $tmpString = 'get'.ucfirst(strtolower($opposite)).'Id';
            $returnArrayId[] = $category->$tmpString();
        }
        return $returnArrayId;
    }
}



