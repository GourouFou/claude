---
title: "[Tuto] Creer un alias sous ubuntu / Tutoriaux / Geek-Community"
url: "http://www.geek-community.eu/viewtopic.php?id=2565"
domain: "www.geek-community.eu"
created_at: "2017-05-23T02:18:26+0200"
updated_at: "2017-05-23T02:18:26+0200"
language: ""
reading_time: 1
wallabag_id: 664619
status: unread
tags: []
---

# [Tuto] Creer un alias sous ubuntu / Tutoriaux / Geek-Community

Source : [www.geek-community.eu](http://www.geek-community.eu/viewtopic.php?id=2565)

##### Un alias,

Un alias, est un raccourci d'une commande dans le terminal. Cela visant un gain en rapidité et en efficacité dans les gestions des commandes.  
Il se trouve que vous avez déjà des alias prés configuré ; tel *ll* qui équivaut à *ls -alF*.... et il se trouve que c'est un très bon truc pour les fainéants!

##### La technique,

Pour créer des alias, nous allons nous servir de deux fichiers, .bashrc et .bash_aliases.

Premièrement, vous allez vérifier  dans .bashrc que les lignes suivantes sont bien présentes.  
Pour ouvrir .bashrc  

     gedit ~/.bashrc & 

Lignes à vérifier :  

    if [ -f ~/.bash_aliases ]; then
        . ~/.bash_aliases
    fi

Si oui, vérifiez qu'elle ne soit pas en commentaire, c'est à dire précédé du caractère **\#**, i le cas se présente enlevez les caractères **\#** et

##### on ne touche plus à se fichier!

Si non, rajoutez les, et sauvegardez.

Ensuite il vous faut créer le .bash_aliases dans lequel vous mettrez tout les alias que vous désirerez! C'est **LE SEUL** et **L'UNIQUE**  fichier que vous modifierez!

Pour le créer :  

    gedit ~/.bash_aliases &

Maintenant dans ce fichier nous allons pouvoir créer et personnaliser nos alias.

Code pour définir et créer un alias :  

     alias nom_alias='commande à remplacer' 

     alias nom_alias="commande à remplacer" 

Ce qui donne par exemple  
*alias instal="sudo apt-get install"  
alias upd='sudo apt-get update'  
alias upg='sudp apt-get upgrade'*  
....

Pour finir , fermez toutes les fenêtres et tapez dans la console le code suivant pour bénéficier de vos alias.  

    source ~/.bashrc

Et voilà encore un truc bien pratique pour les fainéants, j'espère que cela vous servira!  

_(Petite dédicace à Anthrax ![tongue](https://framabag.org/camo/550a5841f62225196a485ce646cb9e9510d13e01/687474703a2f2f7777772e6765656b2d636f6d6d756e6974792e65752f696d672f736d696c6965732f746f6e6775652e706e67/) qui a découvert les alias il y peu!)

------------------------------------------------------------------------

**Vous avez aimez ce topic ? Partagez le sur Facebook ou Twitter !**

  
[Tweet](http://twitter.com/share)

------------------------------------------------------------------------

![?di=TKXC](https://framabag.org/camo/af72e3af2a373191e4476baead13853192b92b0e/687474703a2f2f696d672e6765656b2d636f6d6d756e6974792e65752f3f64693d544b5843/)![archlinux-user.png](https://framabag.org/camo/d4b5a17128fb2b7fbadc619a65d8bf616547ce93/687474703a2f2f7374617469632e64616564756c75732e6e65742f692f617263686c696e75782d757365722e706e67/)  
                                                               ＳＨＵＴ ＵＰ ＡＮＤ ＥＮＪＯＹ ＴＨＥ ＭＵＳＩＣ！  
                                                                                ╭∩╮（︶︿︶）╭∩╮
