# Le principe
C'est notre routing nous allons utiliser des slugs qui vont permettre de determiner notre route dans les url et d'affecter une vue à chaque slug . 


# Un exemple pour mieux comprendre

 ],
        "bloghome" => [ // Blog  homepage
            "slug" => "blog-homepage",
            "controller" => "blog",
            "action" => "index",
            "security" => false
        ],

La construction du slug blog-home va permettre d'affecter une route à une page specifique la un l'occurence blog-homepage dans l'url . Il agit comme un routing dans notre CMS , on a egalement en paramètre le controller dont y fait appel et l'action auxquels il se rapporte concernant "security" il determine les droit d'accès à la page ici la page est accessible aupres d'un utilisateur non identifié 
ce qui n'est pas le cas du "security"=1 ou 2 qui lui limite l'accès à des utilisateur identifié . 


 private $backOffice = [
        "blog/status" => 2,
        "blog/add" => 2,
        "blog/edit" => 2,
        "class/add" => 2,
        "class/edit" => 2,

        "class/status" => 2,
        "chapter/add" => 2,
        "chapter/edit" => 2,
        "chapter/status" => 2,
        "chapter/order" => 2,
        "portfolio/add "=>2,
        "portfolio/edit"=>2,
        "index/config" => false,


        "user/delete" => 2,
        "group/delete" => 2,
        "group/manage" => 2,
        "group/edit" => 2,
        "group/unset" => 2,
        "group/gunset" => 2,
        "group/umanage" => 2,
        "class/follow" => 1,
        "chat/addconv" => 1,
        "chat/trash" => 2,
        "chat/untrash" => 2,
        "chat/delete" => 2,
        "index/deletecom" => 1,
        "user/editpassword" => 1,
    ];
la fonction $backoffice va permettre la gestion des différentes page accesible uniquement par un statut d'administrateur avec de pouvoir accèder au divers fonction de notre CMS . 