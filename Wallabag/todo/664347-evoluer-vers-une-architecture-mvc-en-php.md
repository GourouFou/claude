---
title: "Évoluer vers une architecture MVC en PHP"
url: "http://bpesquet.developpez.com/tutoriels/php/evoluer-architecture-mvc/"
domain: "bpesquet.developpez.com"
created_at: "2017-05-23T02:17:41+0200"
updated_at: "2017-05-23T02:17:41+0200"
language: ""
reading_time: 13
wallabag_id: 664347
status: unread
tags: []
---

# Évoluer vers une architecture MVC en PHP

Source : [bpesquet.developpez.com](http://bpesquet.developpez.com/tutoriels/php/evoluer-architecture-mvc/)

Ce paragraphe constitue la partie la plus complexe de l'article. Il fait appel à des concepts avancés du développement Web et de la POO.

Toutefois, il n'est pas nécessaire de comprendre tout son détail pour pouvoir utiliser le framework ainsi construit.

Commençons la construction du framework par la partie Modèle. Les classes **Billet** et **Commentaire** sont directement liées à notre blog d'exemple et ne peuvent pas être réutilisées dans un autre contexte. En revanche, la classe abstraite **Modele** fournit des services totalement indépendants du schéma relationnel. On peut envisager de l'intégrer à notre framework.

Avant cela, il nous reste un problème à résoudre. Comme nous l'avons dit plus haut, l'accès à la base de données dans la classe abstraite **Modele** n'est pas paramétrable : les valeurs de la base MonBlog sont « en dur » dans son code source.

Modele.php

Sélectionnez

``` code_uniquement
<?php

abstract class Modele {

  
  private $bdd;

  
  protected function executerRequete($sql, $params = null) {
    if ($params == null) {
      $resultat = $this->getBdd()->query($sql);    
    }
    else {
      $resultat = $this->getBdd()->prepare($sql);  
      $resultat->execute($params);
    }
    return $resultat;
  }

  
  private function getBdd() {
    if ($this->bdd == null) {
      
      $this->bdd = new PDO('mysql:host=localhost;dbname=monblog;charset=utf8',
        'root', '', array(PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION));
    }
    return $this->bdd;
  }
}
```

Pour que cette classe soit totalement générique et donc intégrable à un framework, il faudrait pouvoir définir les paramètres de connexion à la BD sans modifier son code source. Pour cela, nous allons créer un nouveau composant dont le rôle sera de gérer la configuration du site. Ce composant prend la forme d'une classe appelée logiquement **Configuration**.

Configuration.php

Sélectionnez

``` code_uniquement
<?php

class Configuration {

  private static $parametres;

  
  public static function get($nom, $valeurParDefaut = null) {
    if (isset(self::getParametres()[$nom])) {
      $valeur = self::getParametres()[$nom];
    }
    else {
      $valeur = $valeurParDefaut;
    }
    return $valeur;
  }

  
  private static function getParametres() {
    if (self::$parametres == null) {
      $cheminFichier = "Config/prod.ini";
      if (!file_exists($cheminFichier)) {
        $cheminFichier = "Config/dev.ini";
      }
      if (!file_exists($cheminFichier)) {
        throw new Exception("Aucun fichier de configuration trouvé");
      }
      else {
        self::$parametres = parse_ini_file($cheminFichier);
      }
    }
    return self::$parametres;
  }
}
```

Cette classe encapsule un tableau associatif clés/valeurs (attribut **\$parametres**) stockant les valeurs des paramètres de configuration. Ce tableau est statique (un seul exemplaire par classe), ce qui permet de l'utiliser sans instancier d'objet **Configuration**.

La classe dispose d'une méthode statique publique nommée **get**() qui permet de rechercher la valeur d'un paramètre à partir de son nom. Si le paramètre en question est trouvé dans le tableau associatif, sa valeur est renvoyée. Sinon, une valeur par défaut est renvoyée. On rencontre au passage le mot-clé PHP **self** qui permet de faire référence à un membre statique.

Enfin, la méthode statique privée **getParametres**() effectue le chargement tardif du fichier contenant les paramètres de configuration. Afin de faire cohabiter sur un même serveur une configuration de développement et une configuration de production, deux fichiers sont recherchés dans le répertoire **Config** du site : **dev.ini** (cherché en premier) et **prod.ini**. La lecture du fichier de configuration utilise la fonction PHP [parse_ini_file](http://php.net/manual/fr/function.parse-ini-file.php)(). Celle-ci instancie et renvoie un tableau associatif immédiatement attribué à l'attribut **\$parametres**.

Grâce à cette classe, on peut externaliser la configuration d'un site en dehors de son code source. Voici par exemple le fichier de configuration correspondant à notre blog d'exemple.

dev.ini

Sélectionnez

``` code_uniquement


[BD]
dsn = 'mysql:host=localhost;dbname=monblog;charset=utf8'
login = root
mdp =
```

Un changement de paramètres de connexion, par exemple pour employer un autre utilisateur que **root**, nécessite uniquement une mise à jour de ce fichier de configuration.

De plus, nous pouvons rendre la classe abstraite **Modele** totalement générique et réutilisable.

Modele.php

Sélectionnez

``` code_uniquement
<?php

require_once 'Configuration.php';






@version10
@author

abstract class Modele {

    

    private static $bdd;

    


@paramstring$sql
@paramarray$params
@return

    protected function executerRequete($sql, $params = null) {
        if ($params == null) {
            $resultat = self::getBdd()->query($sql);   
        }
        else {
            $resultat = self::getBdd()->prepare($sql); 
            $resultat->execute($params);
        }
        return $resultat;
    }

    


@return

    private static function getBdd() {
        if (self::$bdd === null) {
            
            $dsn = Configuration::get("dsn");
            $login = Configuration::get("login");
            $mdp = Configuration::get("mdp");
            
            self::$bdd = new PDO($dsn, $login, $mdp, 
                    array(PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION));
        }
        return self::$bdd;
    }

}
```

Au passage, on transforme l'attribut **\$bdd** en attribut de classe (mot-clé **static**) afin de ne créer qu'une seule instance de la classe **PDO** partagée par toutes les classes dérivées de **Modele**. Ainsi, l'opération de connexion à la base de données ne sera réalisée qu'une seule fois.

On remarque que la syntaxe d'appel d'une méthode de classe (ici **Configuration::get**()) utilise la notation **::** comme en C++.

À présent, intéressons-nous à la partie **Contrôleur** de notre exemple. Les actions définies (affichage des billets, d'un billet, commentaire) sont spécifiques à notre contexte. En revanche, le routage d'une requête (choix de l'action à exécuter en fonction des paramètres de la requête) pourrait être rendu générique et intégré au framework.

Pour atteindre cet objectif complexe, nous allons commencer par ajouter une classe **Requete** dont le rôle est de modéliser une requête. Pour l'instant, le seul attribut de cette classe est un tableau rassemblant les paramètres de la requête. Par la suite, on pourrait y ajouter d'autres informations sur la requête : en-têtes HTTP, session, etc.

Requete.php

Sélectionnez

``` code_uniquement
<?php

class Requete {

  
  private $parametres;

  public function __construct($parametres) {
    $this->parametres = $parametres;
  }

  
  public function existeParametre($nom) {
    return (isset($this->parametres[$nom]) && $this->parametres[$nom] != "");
  }

  
  
  public function getParametre($nom) {
    if ($this->existeParametre($nom)) {
      return $this->parametres[$nom];
    }
    else
      throw new Exception("Paramètre '$nom' absent de la requête");
  }
}
```

Au début du routage, un objet **Requete** sera instancié afin de stocker les paramètres de la requête reçue.

Le routage d'une requête entrante consiste à analyser cette requête afin d'en déduire le contrôleur à utiliser et l'action (méthode du contrôleur) à appeler. Ce travail est réalisé par la classe **Routeur**, dont voici la version actuelle.

Routeur.php

Sélectionnez

``` code_uniquement
<?php

require_once 'Controleur/ControleurAccueil.php';
require_once 'Controleur/ControleurBillet.php';

require_once 'Vue/Vue.php';

class Routeur {

  private $ctrlAccueil;
  private $ctrlBillet;

  public function __construct() {
    $this->ctrlAccueil = new ControleurAccueil();
    $this->ctrlBillet = new ControleurBillet();
  }

  
  public function routerRequete() {
    try {
      if (isset($_GET['action'])) {
        if ($_GET['action'] == 'billet') {
          $idBillet = intval($this->getParametre($_GET, 'id'));
          if ($idBillet != 0) {
            $this->ctrlBillet->billet($idBillet);
          }
          else
            throw new Exception("Identifiant de billet non valide");
        }
        else if ($_GET['action'] == 'commenter') {
          $auteur = $this->getParametre($_POST, 'auteur');
          $contenu = $this->getParametre($_POST, 'contenu');
          $idBillet = $this->getParametre($_POST, 'id');
          $this->ctrlBillet->commenter($auteur, $contenu, $idBillet);
        }
        else
          throw new Exception("Action non valide");
      }
      else {  
        $this->ctrlAccueil->accueil();
      }
    }
    catch (Exception $e) {
      $this->erreur($e->getMessage());
    }
  }

  
  private function erreur($msgErreur) {
    $vue = new Vue("Erreur");
    $vue->generer(array('msgErreur' => $msgErreur));
  }

  
  private function getParametre($tableau, $nom) {
  if (isset($tableau[$nom])) {
    return $tableau[$nom];
  }
  else
    throw new Exception("Paramètre '$nom' absent");
  }
}
```

Pour l'instant, le choix de l'action s'effectue par comparaison du paramètre **action** de la requête avec différentes valeurs prédéfinies (« billet » et « commenter »). Cette opération est manuelle et devient complexe avec l'augmentation du nombre des actions possibles.

Un routage générique consisterait à déduire automatiquement le constructeur et la méthode d'action en fonction de la requête. Pour atteindre cet objectif, nous allons enrichir les URL de notre site. Jusqu'à présent, elles étaient de la forme **index.php?action=yyy&id=zzz**. Nous allons ajouter un troisième paramètre identifiant le contrôleur à utiliser. Nos URL sont maintenant de la forme **index.php?controleur=xxx&action=yyy&id=zzz**.

On peut à présent modifier en profondeur le code du routeur afin de rendre le routage automatique et donc générique.

Routeur.php

Sélectionnez

``` code_uniquement
<?php

require_once 'Requete.php';
require_once 'Vue.php';

class Routeur {

  
  public function routerRequete() {
    try {
      
      $requete = new Requete(array_merge($_GET, $_POST));

      $controleur = $this->creerControleur($requete);
      $action = $this->creerAction($requete);

      $controleur->executerAction($action);
    }
    catch (Exception $e) {
      $this->gererErreur($e);
    }
  }

  
  private function creerControleur(Requete $requete) {
    $controleur = "Accueil";  
    if ($requete->existeParametre('controleur')) {
      $controleur = $requete->getParametre('controleur');
      
      $controleur = ucfirst(strtolower($controleur));
    }
    
    $classeControleur = "Controleur" . $controleur;
    $fichierControleur = "Controleur/" . $classeControleur . ".php";
    if (file_exists($fichierControleur)) {
      
      require($fichierControleur);
      $controleur = new $classeControleur();
      $controleur->setRequete($requete);
      return $controleur;
    }
    else
      throw new Exception("Fichier '$fichierControleur' introuvable");
  }

  
  private function creerAction(Requete $requete) {
    $action = "index";  
    if ($requete->existeParametre('action')) {
      $action = $requete->getParametre('action');
    }
    return $action;
  }

  
  private function gererErreur(Exception $exception) {
    $vue = new Vue('erreur');
    $vue->generer(array('msgErreur' => $exception->getMessage()));
  }
}
```

La méthode principale **routerRequete**() de cette classe instancie un objet Requete en fusionnant les données des variables superglobales \$\_GET et \$\_POST, afin de pouvoir analyser toute requête issue soit d'une commande HTTP GET, soit d'une commande HTTP POST.

Ensuite, cette méthode fait appel à deux méthodes internes afin d'instancier le contrôleur approprié et d'exécuter l'action correspondant à la requête reçue.

La méthode **creerControleur**() récupère le paramètre **controleur** de la requête reçue et le concatène pour construire le nom du fichier contrôleur (celui qui contient la classe associée) et renvoyer une instance de la classe associée. En l'absence de ce paramètre, elle cherche à instancier la classe **ControleurAccueil** qui correspond au contrôleur par défaut.

La méthode **creerAction**() récupère le paramètre action de la requête reçue et le renvoie. En l'absence de ce paramètre, elle renvoie la valeur « **index **» qui correspond à l'action par défaut.

Cela n'est possible qu'en imposant à tous les contrôleurs des contraintes de nommage strictes : chaque contrôleur doit résider dans le sous-répertoire **Controleur/** sous la forme d'un fichier définissant une classe nommée **Controleur****XXX** (**XXX** correspondant à la valeur du paramètre **controleur** dans la requête). Le fichier doit porter le même nom que la classe.

Enfin, la méthode privée **gererErreur**() permet d'afficher la vue d'erreur.

Les plus attentifs d'entre vous auront remarqué que notre nouveau routeur fait appel aux méthodes **setRequete**() et **executerAction**() de l'objet contrôleur instancié. Il serait maladroit de dupliquer la définition de cette méthode dans tous nos contrôleurs. Nous allons donc définir une classe abstraite **Controleur** regroupant les services communs aux contrôleurs.

Controleur.php

Sélectionnez

``` code_uniquement
<?php

require_once 'Requete.php';
require_once 'Vue.php';

abstract class Controleur {

  
  private $action;

  
  protected $requete;

  
  public function setRequete(Requete $requete) {
    $this->requete = $requete;
  }

  
  public function executerAction($action) {
    if (method_exists($this, $action)) {
      $this->action = $action;
      $this->{$this->action}();
    }
    else {
      $classeControleur = get_class($this);
      throw new Exception("Action '$action' non définie dans la classe $classeControleur");
    }
  }

  
  
  public abstract function index();

  
  protected function genererVue($donneesVue = array()) {
    
    $classeControleur = get_class($this);
    $controleur = str_replace("Controleur", "", $classeControleur);
    
    $vue = new Vue($this->action, $controleur);
    $vue->generer($donneesVue);
  }
}
```

Cette classe a pour attributs l'action à réaliser et la requête. Sa méthode **executerAction**() met en œuvre le concept de [réflexion](http://fr.wikipedia.org/wiki/R%C3%A9flexion_(informatique)) : elle utilise les fonctions PHP [method_exists](http://php.net/manual/fr/function.method-exists.php) et [get_class](http://php.net/manual/fr/function.get-class.php) afin de faire appel la méthode ayant pour nom l'action à réaliser.

La méthode **index**() est abstraite. Cela signifie que tous nos contrôleurs, qui hériteront de **Controleur**, devront obligatoirement définir une méthode **index**() qui correspond à l'action par défaut (quand le paramètre **action** n'est pas défini dans la requête).

Enfin, la méthode **genererVue**() permet d'automatiser le lien entre contrôleur et vue : les paramètres de création de la vue sont déduits du nom du contrôleur et de l'action à réaliser. Au passage, le constructeur de la classe **Vue** doit évoluer.

Vue.php

Sélectionnez

``` code_uniquement
...
  public function __construct($action, $controleur = "") {
   
    $fichier = "Vue/";
    if ($controleur != "") {
      $fichier = $fichier . $controleur . "/";
    }
    $this->fichier = $fichier . $action . ".php";
  }
...
```

Ici encore, on impose une convention de nommage aux vues :

- chaque vue doit résider dans le sous-répertoire **Vue/ **;
- dans ce répertoire, chaque vue est stockée dans un sous-répertoire portant le nom du contrôleur associé à la vue ;
- chaque fichier vue ne contient plus le terme « vue », mais porte directement le nom de l'action aboutissant à l'affichage de cette vue.

L'automatisation du routage nous a conduit à définir pour notre site des URL de la forme **monsite.fr/index.php?controleur=xxx&action=yyy&id=zzz**. Afin de faciliter leur lisibilité et leur référencement, il serait souhaitable de les remplacer par des URL de la forme **monsite.fr/controleur/action/id**. Ce format d'URL est adopté par la plupart des plates-formes PHP modernes (frameworks, CMS, etc.). Par exemple, l'URL pour accéder à l'action **index** sur le billet 3 sera **monsite.fr/billet/index/3**.

Cette amélioration peut être réalisée grâce au mécanisme de **réécriture d'URL** (« URL rewriting »). Il consiste à configurer le serveur Web pour transformer à la volée l'URL reçue.

Le serveur Web Apache dispose d'un puissant module de réécriture d'URL nommé [mod_rewrite](http://httpd.apache.org/docs/current/fr/mod/mod_rewrite.html). Pour le mettre en œuvre, il faut ajouter à la racine de notre site un fichier de configuration nommé **.htaccess**.

.htaccess

Sélectionnez

``` code_uniquement

RewriteEngine on
RewriteRule ^([a-zA-Z]*)/?([a-zA-Z]*)?/?([a-zA-Z0-9]*)?/?$ index.php?controleur=$1&action=$2&id=$3 [NC,L]
```

Cependant, ce nouveau format d'URL provoque des erreurs avec les liens relatifs de nos vues (inclusion de feuilles de style, d'images, de fichiers JavaScript, etc.). En effet, le navigateur résout ces liens à partir du chemin relatif défini par la nouvelle URL et non plus depuis la racine du site. Pour résoudre ce problème, il faut ajouter dans toutes nos vues la balise HTML [base](http://www.startyourdev.com/html/tag-html-balise-base.php). La solution naturelle est d'inclure cette balise dans notre gabarit commun à toutes les vues.

gabarit.php

Sélectionnez

``` code_uniquement
<!doctype html>
<html lang="fr">
  <head>
    <meta charset="UTF-8" />
    <base href="<?= $racineWeb ?>" >
    ...
```

La valeur de l'élément **base** est donnée par la variable PHP **\$racineWeb** qui doit être définie au moment de la génération d'une vue. Pour cela, on modifie la méthode associée dans la classe **Vue**.

Vue.php

Sélectionnez

``` code_uniquement
...
  public function generer($donnees) {
    
    $contenu = $this->genererFichier($this->fichier, $donnees);
    
    
    
    $racineWeb = Configuration::get("racineWeb", "/");
    
    $vue = $this->genererFichier('Vue/gabarit.php',
      array('titre' => $this->titre, 'contenu' => $contenu,
            'racineWeb' => $racineWeb));
    
    echo $vue;
  }
  }
...
```

Grâce au composant de configuration créé plus haut, la valeur de racine Web est récupérée depuis le fichier de configuration du site. Dans ce fichier, elle doit correspondre au chemin relatif de déploiement sur le serveur Web. Par exemple, pour un site déployé dans **monsite.fr/MonBlog**, la valeur de **racineWeb** doit être la suivante :

dev.ini

Sélectionnez

``` code_uniquement


[Installation]
racineWeb = /MonBlog/
...
```

Jusqu'à présent, nous n'avons que très peu abordé les problématiques liées à la sécurité du site. Il s'agit d'un vaste sujet aux ramifications nombreuses. En matière de développement Web, la règle de sécurité essentielle est de **ne jamais faire confiance aux données reçues**. Le Web est un monde ouvert où il est facile de forger une requête HTTP contenant des paramètres intentionnellement incorrects. Deux exemples fréquents sont l'injection de code sur la page Web finale ([cross-site scripting](http://fr.wikipedia.org/wiki/Cross-site_scripting) ou XSS) et [l'injection SQL](http://fr.wikipedia.org/wiki/Injection_SQL) (exécution par le SGBD de requêtes SQL non prévues). Afin de se prémunir contre de telles attaques, il est indispensable de « nettoyer » (« sanitize ») les données reçues ou affichées par le site.

Concernant les injections SQL visant la base de données, la solution consiste à utiliser des requêtes paramétrées plutôt que de construire la requête SQL par concaténation d'instructions et de paramètres. Dans ce cas, le moteur du SGBD effectue un nettoyage automatique des paramètres. Notre partie Modèle utilise déjà des requêtes paramétrées : nous n'avons donc pas de précaution supplémentaire à prendre à ce sujet.

La méthode de lutte contre les injections de code sur la page Web finale consiste à nettoyer (« échapper ») systématiquement toute donnée insérée dans la page. Autrement dit, nous devons ajouter à nos vues un mécanisme de nettoyage des valeurs PHP insérées. Une solution simple est d'ajouter à la classe **Vue** une méthode de nettoyage.

Il existe plusieurs solutions pour nettoyer une valeur avant son insertion dans une page HTML. La fonction [htmlspecialchars](http://php.net/manual/fr/function.htmlspecialchars.php) utilisée ici remplace les caractères spéciaux comme « \< » ou « \> » par les entités HTML associées (ici, « \< » deviendra « &lt; » et « \> » deviendra « &gt; »). Ainsi, si la valeur est un script JavaScript (« \<script\>…\</script\> »), son nettoyage empêchera l'exécution du script par le moteur JavaScript du navigateur affichant la page HTML.

Bien entendu, toutes les vues doivent faire appel à cette méthode pour chacune des données dynamiques insérées dans les pages HTML.
