

Les modals repository qui se trouvent dans le dossier src ont pour but de répertorier toutes les fonctions pouvant servir sur plusieurs fichiers .

En exemple nous avons le dashboardBlocModal et qui va générer les fonctions présentent dans le dashboard on va notamment pouvoir faire appel à ses fonctions dans d'autres pages ce qui nous facilite l'implantation du code.


On va alors pouvoir gérer les fonctions qui font appel au front du dashboard dans un même fichier et faire appel a celle ci dans les différents fichiers qui en nécessite le besoin.

En exemple nous avons dans le DashboardBlocModal la fonction set Title qui attribue un tire à notre bloc 

 public function setTitle($title)
    {
        $this->title = ucfirst(strtolower($title));
    }











 









 




 



 
