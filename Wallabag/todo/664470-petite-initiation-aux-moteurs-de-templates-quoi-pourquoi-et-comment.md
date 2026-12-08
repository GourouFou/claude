---
title: " Petite initiation aux moteurs de templates : Quoi, Pourquoi et Comment"
url: "http://blog.idleman.fr/?p=2383"
domain: "blog.idleman.fr"
created_at: "2017-05-23T02:18:09+0200"
updated_at: "2017-05-23T02:18:23+0200"
language: ""
reading_time: 9
wallabag_id: 664470
status: unread
tags: []
---

#  Petite initiation aux moteurs de templates : Quoi, Pourquoi et Comment

Source : [blog.idleman.fr](http://blog.idleman.fr/?p=2383)

Voilà plusieurs années que je me promets de toucher un mot au sujet des moteurs de templates et de leurs applications, je profite de votre air éveillé et taquin de ce début de soirée pour placer le sujet (ce sera chose faite).

## Une grossière présentation

Pour faire simple, un moteur de Template est une technique de programmation populaire qui permet de séparer distinctement **l’interface graphique** du reste de votre application.

Notez que par interface graphique j’entends toute la partie visuelle, la GUI, l’interface, l’IHM, le skin, le visage, la moumoute, appelez ça comme vous voulez, ça n’en restera pas moins la partie qui constitue la communication visuelle avec l’utilisateur, on ne parle donc pas uniquement du design mais aussi de la structure, de l’ergonomie, des animations, etc…

Typiquement, un template de projet web contiendra tous les fichiers html (structure), css et images (style/design) et JavaScript (animations).

Ainsi dans un projet web par exemple, le moteur de template vous permettra d’avoir un fichier purement html/css/javascript d’un coté, et un fichier purement php/asp/java/… de l’autre, vous dissociez donc d’un côté la vue (l’aspect visuel html/css etc..) des contrôleurs (le traitement pur des données via php/asp/java/ etc..)

## Pourquoi ?

Pourquoi utiliser cette technique me direz-vous ? Ça peut de prime abord paraître contraignant, inutile de dupliquer des fichiers pour rien.

- S’il est vrai que la gestion des templates multiplie légèrement le nombre de fichiers de votre application, ce n’est rien face aux avantages résultants :
- Vous pouvez changer d’interface graphique pour votre application sans avoir à retoucher au code et en un clic
- Si vous travaillez en équipe, les designers/intégrateurs peuvent travailler en toute sécurité sur les vues (design, ergonomie) pendant que vous bossez sur les contrôleurs (traitement)
- Vos utilisateurs peuvent proposer/échanger/personnaliser des interfaces graphiques pour votre application sans connaitre autre chose que du simple html et sans modifier à tort et à travers le noyau de votre application
- Votre structure projet devient plus carrée, le code plus simple à distinguer, voir plus élégant,
- Vous retrouverez plus vite les endroits où modifier ce qui concerne la présentation, ou le traitement
- Si vous utilisez le même moteur de template pour plusieurs projets, vous pourrez alors tous les rassembler quand bon vous semblera sous une interface unique et ce, très simplement.

Vous l’aurez compris de très nombreux avantages s’offrent à vous avec ce modèle de développement.

***Mais, ça fonctionne comment au juste ?***

Eh bien typiquement ça dépend un peu du moteur de templates utilisé, mais généralement ça reste très simple :

au lieu de créer une page index.php contenant tout votre code, vous allez placer votre code php dans une page index.php et votre html dans une page index.html.  
Puis à la fin du php vous signalerez que vous souhaitez lier cette page de traitement à la vue index.html :).

***Attends, attends !! Mais il va forcement y avoir un problème là : comment je vais faire pour afficher mes variables dans l’index.html ?***

Encore une fois, cela dépendra du moteur de templates utilisé, mais en gros, les variables seront toutes disponibles dans l’index.html via des balises “spéciales”.

***Oulah, ça m’a l’air compliqué ton truc !!***

Meuhnaaann ! Tu vas voir ça gère la cacahuète, le meilleur reste encore de mettre la main à la pâte pour comprendre les enjeux et les gains du template, alors allons-y gaiement bande de moules ! ![:D](https://framabag.org/camo/4a93b88a0cd94181247c993aadadd83d14be5b09/687474703a2f2f626c6f672e69646c656d616e2e66722f77702d636f6e74656e742f7468656d65732f7477656e74797477656c76652f736d696c652f69636f6e5f6c6f6c2e706e67/)

***Alors quel moteur de templates choisir ?***

En réalité je ne vais pas être très objectif là-dessus ^^, bien que le plus populaire (du fait de son grand âge surtout) soit le moteur de template [Smarty](http://www.smarty.net/), nous utiliserons ici le moteur [RainTPL](http://www.raintpl.com/).

![image](https://framabag.org/camo/5e6c62817ea7c95e09fcd8cb32f62bd4af655880/687474703a2f2f626c6f672e69646c656d616e2e66722f77702d636f6e74656e742f75706c6f6164732f323031332f30342f696d6167655f7468756d62312e706e67/ "image")

***Va falloir t’expliquer Idle, tu t’en sortiras pas comme ça ![:D](https://framabag.org/camo/4a93b88a0cd94181247c993aadadd83d14be5b09/687474703a2f2f626c6f672e69646c656d616e2e66722f77702d636f6e74656e742f7468656d65732f7477656e74797477656c76652f736d696c652f69636f6e5f6c6f6c2e706e67/) !!***

Bon okay okay, vous l’aurez voulu, zallez vous taper une autre liste pour la peine :

- **RainTpl** est constitué de … 1 fichier, quand Smarty en possède plus d’une centaine, RainTpl fout donc moins le bordel dans votre architecture
- **RainTpl** est plus léger (34ko tout mouillé contre 1,01Mo pour Smarty)
- **RainTpl** est plus simple à utiliser, il suffit de connaitre 4 balises pour se débrouiller dans 99.9% des cas, là où Smarty demande de constantes recherches dans la doc et sur les forums
- **RainTpl** est plus performant/rapide et moins gourmand ([une petite courbe](http://www.raintpl.com/PHP-Template-Engines-Speed-Test/)  vaut un long discours)
- **RainTpl** est fichtrement stable : en deux ans d’utilisation sur plus de 30 projets perso et pro, je n’ai jamais eu le moindre soucis lié à son utilisation
- **RainTpl** est plus logique, là où Smarty s’amuse à renommer ses vues avec une extension pourrie type “.tpl” non reconnue par la plupart des colorateurs syntaxiques, voire non ouvert par certains IDE, rainTPL conserve ce bon vieux .html, les balises sont aussi plus courtes et plus suggestives, j’aime quand on ne réinvente pas la roue pour rien
- **RainTPL** possède [une doc claire simple et concise](http://www.raintpl.com/Documentation/) là où Smarty vous propose 12 pages et 60 clics entre vous et le bonheur (le tout sur un wiki qui ressemble au papier peint de ma grand-mère)
- **RainTpl** est évidemment gratuit (Smarty aussi hein !! :p) et sous licence GNU/GPL

Je ne pense pas me tromper en affirmant qu’il va vite devenir la référence du template, pour moi c’est déjà le cas, et je ne suis pas le seul à le clamer haut et fort.

(voilà pour la p’tite explication :p)

Notez que parmi les développeurs, il y a quelques aigris qui critiquent vivement les systèmes de templates, si on ôte à ceux-ci ceux qui cachent leur ignorance derrière le dédain, on  
peux retrouver quelques raisons fallacieuses type :

> ‘Moi je n’utilise pas de Template parce que c’est moins rapide que du php pur et dur’.

… (j’ai sorti mes petits points désapprobateurs, je vais me fâcher tout rouge !!)

C’est complètement faux, en effet RainTPL à l’instar de 99% des moteurs de templates utilise un **système de cache** en générant les php finaux sous formes de fichiers php générés, donc au final c’est du php simple, sauf que c’est totalement invisible pour nous (et tant mieux).

Bon arrêtons la papote et mettons les mains dans l’cambouis !

Téléchargeons rainTpl sur le site officiel : <http://www.raintpl.com/Download/>. On va créer un ptit projet de test avec une **page index.php** pour le traitement, et une **page index.html** pour la vue.

Dans l’archive de rainTPL, seul le fichier inc/rain.tpl.class.php nous intéresse, c’est la librairie en elle-même, le reste est fioriture (on jette ![Tire la langue](https://framabag.org/camo/d1657fc33a0e58690b1384338638ec49e9db2ed3/687474703a2f2f626c6f672e69646c656d616e2e66722f77702d636f6e74656e742f75706c6f6164732f323031332f30342f776c456d6f7469636f6e2d736d696c6577697468746f6e6775656f75742e706e67/)), dans mon exemple je mets donc ce fichier que j’ai renommé rainTpl.php au même niveau que l’index.php et l’index.html.

Voilà le code de chacun fichier :

**index.php**

[![image](https://framabag.org/camo/ee34ca831a9495869e2c270069aa172ff36c8127/687474703a2f2f626c6f672e69646c656d616e2e66722f77702d636f6e74656e742f75706c6f6164732f323031332f30342f696d6167655f7468756d62322e706e67/ "image")](http://blog.idleman.fr/wp-content/uploads/2013/04/image2.png)

**index.html**

[![image](https://framabag.org/camo/072ff4a61eb524866415d09c46dba9fe154c9e8f/687474703a2f2f626c6f672e69646c656d616e2e66722f77702d636f6e74656e742f75706c6f6164732f323031332f30342f696d6167655f7468756d62332e706e67/ "image")](http://blog.idleman.fr/wp-content/uploads/2013/04/image3.png)

(oui j’ai mis un peu de style, le time new roman me file des crises d’épilepsie).

Si pour une raison **vraiment étrange** votre copier-coller ne fonctionne pas sur les screenshots (:D), vous pouvez trouver [les sources direct ICI](http://www.idleman.fr/blog/wp-content/uploads/2013/04/rainTpl.zip) (bande de fainéants).

Toujours est-il que vous obtenez un, ô combien magnifique, premier template fonctionnel :

[![image](https://framabag.org/camo/ad50de5749b5b4dca58c839cd67a156699cb0881/687474703a2f2f626c6f672e69646c656d616e2e66722f77702d636f6e74656e742f75706c6f6164732f323031332f30342f696d6167655f7468756d62342e706e67/ "image")](http://blog.idleman.fr/wp-content/uploads/2013/04/image4.png)

## A retenir

Vous noterez donc deux fonctions (méthodes) importantes pour la partie traitement(index.php) :

**assign(nom variable, valeur variable) :** permet de déclarer une variable qui sera utilisable dans la vue, on peut lui fournir n’importe quoi : un objet, un tableau, un entier, une chaîne, un furet, il en fera de l’or…

**draw(nom de la vue) :** permet de définir la vue qui sera attachée au traitement, de cette manière on peut par exemple attacher une vue erreur en cas d’erreur ou la vue index quand tout se passe bien (ok ok je vous embrouille, dites-vous juste que ça permet de donner le html à afficher).

Coté vue (index.html), les balises “spéciales” dont je vous parlais et qui sont à connaître sont au nombre de 4 :

**{\$variable} :** affiche une variable (comme si vous aviez fait un ‘echo \$variable’)

**{if=”condition”}{/if}** : affiche selon une condition (équivalent de if(condition){consequence} en php)

**{loop=”array”}{/loop}** : permet de parcourir un tableau (équivalent de foreach(\$array){ } en php)

**{include=”template”}** : permet d’inclure une vue dans une autre (pratique pour inclure les header et footer que l’on retrouve partout dans l’application).

Vous avez évidemment d’autres balises à dispo avec un ptit exemple [pour chacune dans la doc.](http://www.raintpl.com/Documentation/)

## Quelques conseils pour avoir une structure correcte

RainTPL est assez permissif par rapport à la structure de votre projet, il suffit de lui indiquer des chemins, ce qui est bon et mauvais à la fois car s’il autorise une plus grande souplesse et n’interfère pas avec l’architecture projet, il n’incite pas non plus à instaurer une bonne structure.

Dans ce domaine, je pense que **personne** n’a le droit d’imposer une structure en arguant comme je l’ai maintes fois entendu que “c’est ce qu’il faut faire”, mais puisque qu’ici c’est moi le patron (![Tire la langue](https://framabag.org/camo/d1657fc33a0e58690b1384338638ec49e9db2ed3/687474703a2f2f626c6f672e69646c656d616e2e66722f77702d636f6e74656e742f75706c6f6164732f323031332f30342f776c456d6f7469636f6e2d736d696c6577697468746f6e6775656f75742e706e67/)) je vais au moins me permettre de vous proposer une structure de projet avec rainTPL, que j’utilise pour [Leed](http://projet.idleman.fr/leed), [DropCenter](http://projet.idleman.fr/Dropcenter) et bien d’autres projets pro/perso :

[![image](https://framabag.org/camo/a1a75a17178a13223fba3028340cc84d771b12e9/687474703a2f2f626c6f672e69646c656d616e2e66722f77702d636f6e74656e742f75706c6f6164732f323031332f30342f696d6167655f7468756d62352e706e67/ "image")](http://blog.idleman.fr/wp-content/uploads/2013/04/image5.png)

J’ai profité de la structure pour vous mettre deux templates que vous pouvez switcher en modifiant la constante **DEFAULT_THEME** dans le fichier configuration.php quelques exemples de lecture de variables, de tableau d’objets, d’utilisation de condition etc.. avec RainTPL  
Vous pouvez télécharger [cette structure et les exemples RainTPL qu’elle contient ICI](http://www.idleman.fr/blog/wp-content/uploads/2013/04/structure.zip).

On a bien deux templates (légèrement fait à l’arrache) pour les mêmes traitements / contrôle de données, il est donc possible d’en switcher sans toucher à quoique ce soit d’autre que la constante **DEFAULT_THEME.**

[![image](https://framabag.org/camo/a2f5f88328cdf7ef1a8144c05630c437cd115c4e/687474703a2f2f626c6f672e69646c656d616e2e66722f77702d636f6e74656e742f75706c6f6164732f323031332f30342f696d6167655f7468756d62362e706e67/ "image")](http://blog.idleman.fr/wp-content/uploads/2013/04/image6.png)[![image](https://framabag.org/camo/fee79f5b04cb03db7335c1f76f9aae61af95d6bb/687474703a2f2f626c6f672e69646c656d616e2e66722f77702d636f6e74656e742f75706c6f6164732f323031332f30342f696d6167655f7468756d62372e706e67/ "image")](http://blog.idleman.fr/wp-content/uploads/2013/04/image7.png)

## Et sinon, dois-je utiliser les templates tout le temps et pour n’importe quel projet ?

Bien sûr que non, il est évident qu’un petit script de deux pages contenant chacune trois lignes n’a pas réellement besoin d’un gestionnaire de templates,  
cela dit pour les moyens et gros projets, je vous encourage vivement a partir d’instinct sur un moteur de templates.

Si vous n’en voyez pas l’utilité sur le moment, vous la verrez certainement par la suite, votre projet sera toujours plus simple à maintenir, évoluer, fusionner, embellir par la suite.

De plus cela vous obligera à tendre vers l’architecture MVC dont la redoutable efficacité n’est plus à prouver (*bien qu’il y ai aussi des contestataires à ce sujet, mais bon on trouve de tous les avis sur le web il faut faire avec*) et rainTPL est si discret que ça n’en alourdira pas votre projet pour autant.

Je sais que le sujet est entendu pour la plupart des développeurs de ce blog, mais si je suis parvenu à convertir un nouveau lecteur au “templarisme” et surtout à l’excellent **RainTPL**, je m’en satisferais !

Templatement votre,

Idle
