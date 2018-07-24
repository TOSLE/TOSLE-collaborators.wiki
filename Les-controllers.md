# Introduction: 

Les controllers sont les chefs d'orchestre de notre cms elles affectent les fonctions aux differentes pages et contiennent les requêtes necessaire au bon fonctionnement des pages.

# Réalisation : 

 A travers les controllers on réalise toutes les fonctions nécessaire à notre page
 


# Exemple :

Nous avons le editAction qui va nous permettre d'affecter l'édition d'un bloc bien définis et l'affecter à la vue qu'il vous . 

   > function editAction($params)
    {
        $routes = Access::getSlugsById();
        if(isset($params["URI"][0])){
            if(is_numeric($params["URI"][0])) {
                $Blog = new BlogRepository();
                $View = new View("dashboard", "Dashboard/add_article_blog");
                $arrayReturn = $Blog->editArticle($params["URI"][0]);
                $arrayBlog = $arrayReturn["blog"];
                $pathFile = (isset($arrayReturn["file"]))?$arrayReturn["file"]->getPath().$arrayReturn["file"]->getName():null;
                $configForm = $arrayReturn["configForm"];
                $configForm["data_content"] = [
                    "title" => $arrayBlog->getTitle(),
                    "content" => $arrayBlog->getContent(),
                    "link" => $arrayBlog->getContent(),
                    "file_img" => $pathFile,
                    "selectedOption" => $arrayReturn['selectedOption']
                ];
                switch($arrayBlog->getType()){
                    case 1:
                        $typeArticle = "text";
                        break;
                    case 2:
                        $typeArticle = "image";
                        break;
                    case 3:
                        $typeArticle = "video";
                        break;
                    default:
                        return -1;
                        break;
                }
                if((isset($_FILES) && !empty($_FILES)) || (isset($params["POST"]) && !empty($params["POST"]))){
                    $resultAdd = $Blog->addArticle($_FILES, $params["POST"], $typeArticle, $params["URI"][0]);
                    if($resultAdd == 1){
                        header('Location:'.$routes['dashboard_blog']);
                    }
                }
                $View->setData("errors", "");
                $View->setData("configForm", $configForm);
            }
        } else {
            header('Location:'.$routes['dashboard_blog']);
        }
        $View->setData('controller', "DashboardController");> 
    }

