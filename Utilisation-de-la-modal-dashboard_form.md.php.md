La modal **dashboard_form.md.php** fonctionne à peu de chose près, de la même façon que sa soeur **form.md.php**.

La différence se trouve dans l'ajout de deux nouveaux boutons et la prise en compte de nouveaux champs.

***
Dans la suite de cette exemple, nous prendrons l'exemple du model [Blog](https://github.com/TOSLE/TOSLE-collaborators/blob/preproduction-master/Kernel/Models/Blog.class.php).

Exemple d'utilisation : 

<pre>
function configFormAddArticleText()
    {
        $slugs = Access::getSlugsById();
        return [
            "config"=> [
                "method"=>"post",
                "action"=>"", "submit"=>"Publier l'article",
                "save"=>"Sauvegarder sans publier"
            ],
            "input"=> [
                "title"=>[
                    "type"=>"text",
                    "placeholder"=>"Your title",
                    "required"=>true,
                    "maxString"=>100,
                    "label"=>"Insert title of your article"
                ]
            ],
            "ckeditor" => true,
            "exit" => $slugs["dashboard_blog"]
        ];
    }
</pre>

Les champs supplémentaire se trouvent en bas, et en haut dans le tableau de configuration.
## Le tableau de configuration "config"

On peut apercevoir l'aparition du **save** avec le message à afficher pour ce paramètre. Cela correspond en réalité à l'ajout d'un bouton de sauvegarde avec le texte qui convient. Très utile pour les éléments pouvant bénéficier d'un status "brouillon".

## Ckeditor

Le CMS Tosle, utilise un éditeur de texte externe qui est le suivant : [Ckeditor 4](https://ckeditor.com/ckeditor-4/).
Il est possible d'activer celui-ci avec un simple ajout du champ "ckeditor" et la valeur **true**.

## Exit

Exit, permet d'ajouter un bouton pour sortir du formulaire. Dans le cas de notre modèle **Blog**, le formulaire se trouve sur une page à part, le bouton **exit** rajoute en effet la possibilité de permettre l'affichage d'un bouton "Retour arrière", avec en valeur le lien vers la page à cibler. 

