## Introduction 

Les modals repository qui se trouvent dans le dossier src ont pour but de répertorier toutes les fonctions pouvant servir sur plusieurs fichiers .

## Fonctionnement
Ce fichier va nous permettre de référencer toute les fonctions lié au front afin de faciliter le traitement et de ne generer qu'un seul fichier dont on fera appel . 


## Exemple

En exemple nous avons le dashboardBlocModal et qui va retourner les fonctions présentent dans le dashboard on va notamment pouvoir faire appel à ses fonctions ce qui nous facilite l'implantation du code.

 
On va alors pouvoir gérer les fonctions qui font appel au front du dashboard dans un même fichier et faire appel a celle ci dans les différents fichiers qui en nécessite le besoin.


En exemple nous avons dans le DashboardBlocModal la fonction set Title qui attribue un tire à notre bloc 



 public function setTitle($title)
    {
        $this->title = ucfirst(strtolower($title));
    }











 









 




 



 
