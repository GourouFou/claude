---
title: "Mon environnement de travail"
url: "http://sametmax.com/mon-environnement-de-travail/"
domain: "sametmax.com"
created_at: "2017-05-23T02:17:52+0200"
updated_at: "2017-05-23T02:17:54+0200"
language: ""
reading_time: 11
wallabag_id: 664414
status: unread
tags: []
---

# Mon environnement de travail

Source : [sametmax.com](http://sametmax.com/mon-environnement-de-travail/)

En informatique, on passe beaucoup de temps à tester des logiciels, encore plus dans le monde du libre, pour trouver celui qui va être le plus adapté à ses besoins.

Du coup, partager sa config peut vraiment faire gagner beaucoup de temps à d’autres pour la découverte. Et je suis sûr que les comments vont être spammés de “moi j’utilise X”, ce qui pourrait nous faire connaître encore plus de truc.

Réfrénez-vous quand même de vendre ArchLinux / BSD, vim / emacs en comments. On sait que ça existe. On sait pourquoi vous les utilisez. Ca a été dit.

## Boulot

### Ubuntu 12.04 LTS

Bon, on commence par le banal, mais c’est mon OS principal. Je reste sur la LTS pour la stabilité, j’utilise Unity par goût, et occasionnellement Gnome Shell pour rester à la page.

J’ai un dual boot avec Windows 7 afin de pouvoir tester les sites sous IE. Et jouer à League of Legend. Mais c’est un détail.

### Sublime Text et quelques autres

Tout le monde sait qu’on est des [fans de ST](http://sametmax.com/liste-des-plugins-sublime-text-que-jutilise/) sur ce blog, mais pas que. J’utilise massivement vi (par paresse de toucher la souris quand je suis dans un shell, ou en remote) et un peu gedit pour des tâches très spécifiques.

Pour Python spécifiquement j’utilise dreampie et reinteract dans le cadre des formations.

[![Capture d'écran du logiciel Dreampie](https://framabag.org/camo/13a13308130b8010f8741e7fcd2a698895ead5bd/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f447265616d5069655f3031332e6a7067/ "Dreampie est pas mal pour montrer un gros bloc de code d'un coup qu'on execute et modifie puis relance")](https://framabag.org/camo/13a13308130b8010f8741e7fcd2a698895ead5bd/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f447265616d5069655f3031332e6a7067/)

Dreampie est pas mal pour montrer un gros bloc de code d'un coup qu'on execute et modifie puis relance

[![Capture d'écran du logiciel Reinteract](https://framabag.org/camo/a0cec9e97f3a654e3885b1bbd9d53c421bd1c162/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f7265696e7465726163742e6a7067/ "Reinteract est pas mal pour montrer la construction d'un script et le modifier par petit bouts tout en voyant l'évolution. Mais il est assez buggé.")](https://framabag.org/camo/a0cec9e97f3a654e3885b1bbd9d53c421bd1c162/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f7265696e7465726163742e6a7067/)

Reinteract est pas mal pour montrer la construction d'un script et le modifier par petit bouts tout en voyant l'évolution. Mais il est assez buggé.

### Guake

[Guake](http://guake.org/) est un terminal drop down, c’est à dire que je l’ai réglé pour qu’il apparaisse en glissant du haut de mon écran quand j’appuie sur la touche ², ce qui fait que j’ai toujours un shell sous la main. Il gère les tabs et la transparence, mais pas les profiles avancés ni les écrans splittés.

\[embedded content\]

J’attends beaucoup de [Terra](http://www.webupd8.org/2013/03/terra-terminal-update-brings-improved.html) pou combler ces manques, que j’essaye en ce moment. Oui, j’ai essayé TOUS vos terminaux alternatifs. Tous.

### Git

Directement en ligne de commande. Je n’utilise aucun autre client. Git reste mon logiciel de gestion de source favoris, après avoir essayé HG, bazar et SVN, mais j’utilise ces derniers quand même pour des raisons professionnelles de temps à autre.

[scm_breeze](http://sametmax.com/scm-breeze-facilite-la-selection-de-vos-fichiers-a-commiter-sous-git-avec/) aide tout de même beaucoup à l’usage. Si j’étais sous un autre OS j’utiliserais probablement le [client de Github](http://windows.github.com/).

### Le package Python habituel

[iPython](http://sametmax.com/nouvelle-config-ipython/) + [Pip](http://sametmax.com/votre-python-aime-les-pip/) + [virtualenv](http://sametmax.com/les-environnement-virtuels-python-virtualenv-et-virtualenvwrapper/) + [un tas de libs](http://sametmax.com/sept-petites-libs-qui-changent-la-vie-dun-dev-python/)

Là on va pas rentrer dans les détails, si ce n’est que je n’utilise presque jamais les versions deb des libs Python, que bpython ne m’a pas convaincu et que je déteste buildout qui a la simplicité de tous les outils issus de Zope.

[![Capture d'écran d'un clic droit montrant le menu des modèle nautilus](https://framabag.org/camo/01fd71779a894ee2bd43bebb95681afe0f568556/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f6e617574696c75732e6a7067/ "Les modèles Nautilus, un vrai bonheur")](https://framabag.org/camo/01fd71779a894ee2bd43bebb95681afe0f568556/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f6e617574696c75732e6a7067/)

Les modèles Nautilus, un vrai bonheur

### Grin (et grep)

J’en ai déjà parlé [ici](http://sametmax.com/grin-le-grep-python-sous-steroid/). Sublime Text fournit cette fonction en standard, mais je trouve grin plus lisible et flexible. Ou alors j’ai des habitudes de vieux con.

### Regexxer

C’est du search and replace dans tout un projet. [Simple et efficace.](http://regexxer.sourceforge.net/)

[![Capture d'écran du logiciel regexxer](https://framabag.org/camo/72cc011e9043fbc2b99d68a8576087f04ee3d086/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f72656765787865722e6a7067/ "Search and destroyyyyyyyyyyyyyyyy")](https://framabag.org/camo/72cc011e9043fbc2b99d68a8576087f04ee3d086/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f72656765787865722e6a7067/)

Search and destroyyyyyyyyyyyyyyyy

### Meld

Mon outil de comparaison de fichier par défaut, git est [réglé](http://nathanhoad.net/how-to-meld-for-git-diffs-in-ubuntu-hardy) pour l’utiliser, j’ai un add-on nautilus pour le proposer en clic-droit.

[![Capture d'écran du logiciel meld en train d'éditer le code de 0bin](https://framabag.org/camo/4db178c362d05b2b3cf9871fa4c2c2c32941efb5/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f6d656c642e6a7067/ "Il manque à Meld une meilleure intégration au VCS en cours, mais ça reste un bel outil. Écrit en Python :-)")](https://framabag.org/camo/4db178c362d05b2b3cf9871fa4c2c2c32941efb5/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f6d656c642e6a7067/)

Il manque à Meld une meilleure intégration au VCS en cours, mais ça reste un bel outil. Écrit en Python :-)

[![Capture d'écran de clic droit sur nautilus montrant "compare with meld"](https://framabag.org/camo/fb0a8b66755bdf3f7cdff29f326540785f73d69f/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f636f6d706172652d776974682d6d656c642e6a7067/ "Une des raisons qui font que je ne passe pas en 13.04: les plugins de Nautilus sont incompatibles")](https://framabag.org/camo/fb0a8b66755bdf3f7cdff29f326540785f73d69f/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f636f6d706172652d776974682d6d656c642e6a7067/)

Une des raisons qui font que je ne passe pas en 13.04: les plugins de Nautilus sont incompatibles

[Doc Ubuntu sur le Meld](http://doc.ubuntu-fr.org/meld).

Parfois sur le serveur je suis contraint d’utiliser vimdiff.

### GTG

Todo list flexible et simple. En plus c’est pondu par [ploum](http://ploum.net/post/gtg-0-2-9).

[![Capture d'écran du logiciel Getting Things Gnome](https://framabag.org/camo/28efc97c3d53c9492f87970783d9ef8d7b66e204/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f6774672e6a7067/ "J'ai eu ma période David Allen + LifeHacker")](https://framabag.org/camo/28efc97c3d53c9492f87970783d9ef8d7b66e204/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f6774672e6a7067/)

J'ai eu ma période David Allen + LifeHacker

### Redshift

Max vous en a parlé [ici](http://sametmax.com/redshift-f-lux-pour-eviter-de-sexploser-le-yeux-devant-lordi/), ça sert essentiellement à pas se tuer les yeux quand on passe ses journées sur un écran.

### Skype + Pidgin + Thunderbird

J’ai horreur de skype, mais c’est le seul truc en VOIP que je peux utiliser avec mes clients. Ils ne connaissent rien d’autre. Hyper relou, car c’est une bouse infame, lente et instable, et un gros spyware en prime. Je cherche toujours un moyen de m’en séparé puisque j’ai réussi à viré mes comptes Google, ça doit être possible sur le long terme.

[Pidgin](http://www.pidgin.im/) est le seul logiciel d’IM multiprotocole (ert multiplateforme) potable qui gère [OTR](http://www.cypherpunks.ca/otr/). Je vire toujours empathy d’Ubuntu, c’est absolument useless ce truc.

Thunderbird, parce ce que c’est le pire à l’exception de tous les autres. Et [enigmail](http://www.enigmail.net/home/index.php) marche bien. J’espère que Postler et Geary vont évoluer dans le bon sens, je les surveille régulièrement.

### Liferea

Le client Web, c’est pas pour moi. Il faudrait un client Web qui soit aussi intégré à l’OS et demande pas de setup. Faudra que je code ça un jour (car franchement l’explosion des clients Web que je lis dans le flux de Sebsauvage ne me donne pas envie).

En attendant, [liferea](http://lzone.de/liferea/) fait ma revue quotidienne.

[![Capture d'écran du logiciel Liferea](https://framabag.org/camo/a94d3006ba7e9dc7051e75b13857c53dd604a389/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f4c6966657265615f3030362e6a7067/ "Depuis la dernière version, Liferea ne freeze plus au reload de tous les flux. C'est pas trop tôt.")](https://framabag.org/camo/a94d3006ba7e9dc7051e75b13857c53dd604a389/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f4c6966657265615f3030362e6a7067/)

Depuis la dernière version, Liferea ne freeze plus au reload de tous les flux. C'est pas trop tôt.

### Truecrypt (et GPG)

J’ai fais [un article sur Truecrypt](http://sametmax.com/eviter-davoir-la-queue-a-lair-en-publique-avec-truecrypt/), je met tout dedans : clés SSH, mails, photos de mes copines à poil, etc.

Quand à GPG, pour le moment c’est surtout pour discuter avec mes potes paranos en chiffré, mais je sens que je fais l’utiliser de plus en plus. Internet est trop surveillé, ça devient n’importe quoi. Prochaine étape, le VPN systématique.

### Gimp (et shutter)

Pour retoucher les photos (ou faire des faux documents ^^), j’utilise The Gimp. Le [mode fenêtré](http://askubuntu.com/questions/136992/how-to-make-gimp-run-as-a-single-window) le rend vachement plus pratique.

Vous connaissez sans doute moins [shutter](http://doc.ubuntu-fr.org/shutter) : c’est un logiciel pour faire des captures d’écran très avancé qui possède moult options et en prime un éditeur d’image intégré super pratique.

[![Capture d'écran du logiciel Shutter](https://framabag.org/camo/39e9955d1889d9648d9b1a0e4a78f99b58d2720b/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f736875747465722e6a7067/ "Software inception. D'ailleurs le flou est aussi rajouté avec Shutter.")](https://framabag.org/camo/39e9955d1889d9648d9b1a0e4a78f99b58d2720b/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f736875747465722e6a7067/)

Software inception. D'ailleurs le flou est aussi rajouté avec Shutter.

### SSHplus

En gros, c’est un [menu docké](http://astuces.absolacom.com/ubuntu/sshplus-le-sshmenu-pour-unity/) en haut de l’écran qui permet de lancer des commandes arbitraires. Je m’en sers pour ouvrir un nouvel onglet dans guake et me connecter automatiquement à un serveur distant. J’ai tous mes parcs de serveurs listés là dedans.

[![Capture d'écran du logiciel SSHplus](https://framabag.org/camo/6ecd920f17b8abe961ed6b66083c234b964245db/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f737368706c75732e6a7067/ "Malgré le nom, ça ne sert pas qu'à SSH : toute automatisation en ligne de commande est possible.")](https://framabag.org/camo/6ecd920f17b8abe961ed6b66083c234b964245db/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f737368706c75732e6a7067/)

Malgré le nom, ça ne sert pas qu'à SSH : toute automatisation en ligne de commande est possible.

### Dropbox + Rsync + scp + wget + clé USB + disque dur externe + dukto + Filezilla

En matière de partage et de syncro des fichiers, y a rien de parfais. Alors j’utilise tout ce qui traîne selon la tâche, l’humeur et le destinataire.

Y a vraiment un truc à faire dans ce domaine. La synchro, le backup, le partage… C’est toujours pas résolu. Le mec qui solutionne ça fera des millions.

Moralité : un seul outil suffit rarement. En général, j’ai toujours une collection de soft. Même quand je vous en est listé un seul, la vérité c’est que j’ai 2/3 alternatives sous le coude, “au cas où”.

### WordPress

Sniff. On peut pas vivre avec (bug, lenteur, code immonde), mais on peut pas vivre sans (productivité sans pareille, 10000 plugins et thêmes, comments hébergés…).

J’ai longtemps penser à coder un blog, mais c’est super ingrat et chronophage.

### Bash (avec un bashrc bien chargé)

zsh ne m’a pas convaincu de son utilité. Je reste sur bash, avec un [.bashrc bien étudié](http://sametmax.com/a-linterieur-de-mon-bashrc/).

### Teamviewer

[C’est proprio](http://doc.ubuntu-fr.org/teamviewer), mais en même temps, c’est tellement bien foutu. C’est le soft le plus simple avec la meilleur qualité pour prendre le contrôle de l’ordi de ma maman à distance. Et c’est important les mamans.

### Inkscape + pdfmod

[Inkscape](http://inkscape.org/?lang=fr) permet de faire du dessin vectoriel à la Illustrator. C’est un très beau produit, pratique pour faire des schémas ou modifier un PDF (par exemple pour trafiquer sa fiche de paie et obtenir un meilleur job en frimant à l’entretien). Je rappelle que le faux et usage de faux est puni pénalement sévèrement, et je vous encourage donc… à ne pas vous faire prendre.

[![Capture d'écran du logiciel inkscape éditant le PDF du livre flatland](https://framabag.org/camo/0ca01916d5918dd1ee837dc6d2de7bb678a803d2/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f696e736b6170652e6a7067/ "C'est beau le logiciel libre quand même. Vous imaginez le boulot pour pondre un truc pareil ?")](https://framabag.org/camo/0ca01916d5918dd1ee837dc6d2de7bb678a803d2/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f696e736b6170652e6a7067/)

C'est beau le logiciel libre quand même. Vous imaginez le boulot pour pondre un truc pareil ?

[Pdfmod](https://live.gnome.org/PdfMod) est un petit soft qui permet de réorganiser les pages d’un ou plusieurs PDF pour en faire un nouveau document.

[![Capture d'écran du logiciel PDFmod](https://framabag.org/camo/6c2430b703de74d69b68c655175a71d4d6779790/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f7064666d6f642e6a7067/ ""Comment je fais pour modifier un PDF" est dans le top 10 des questions posées à un Geek")](https://framabag.org/camo/6c2430b703de74d69b68c655175a71d4d6779790/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f7064666d6f642e6a7067/)

"Comment je fais pour modifier un PDF" est dans le top 10 des questions posées à un Geek

### Make et GCC

Il faut ce qu’il faut ma chère Thérèse.

On fait pas toujours ce qu’on veut.

Demain est un autre jour.

Qui vol un oeuf vol un boeuf.

### Firefox, chromium, opera, epifany… et IE

Firefox est mon browser par défaut (ne serait-ce que parce qu’il a les [groupes d’onglets](http://support.mozilla.org/en-US/kb/tab-groups-organize-tabs) et [download video helper](https://addons.mozilla.org/fr/firefox/addon/video-downloadhelper/)). Après je test sur le reste des navigateurs. Parfois j’utilise Opera pour les sites qui font chier avec adblock.

### Qwit

Tout simplement l’interface la plus moche de tous les clients twitter du monde. Accessoirement aussi le client le plus rapide et le moins gourmand en ressource. [Simple, rapide, efficace](http://code.google.com/p/qwit/).

[![Capture d'écran de qwit](https://framabag.org/camo/d260617a6d4b1ae9e42ab171efde4b972170cd38/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f717769742e6a7067/ "Le compteur de mot n'est pas génial, mais ce logiciel à le bon goût de se faire oublier et de gérer les multicomptes.")](https://framabag.org/camo/d260617a6d4b1ae9e42ab171efde4b972170cd38/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f717769742e6a7067/)

Le compteur de mot n'est pas génial, mais ce logiciel à le bon goût de se faire oublier et de gérer les multicomptes.

### Gcolor

Un [color picker](http://gcolor2.sourceforge.net/) bien foutu avec pipette. Rien à dire, ça marche.

[![Capture d'écran du logiciel Gcolor2](https://framabag.org/camo/36cc9430bf3a2a7ed16993817156e1fdd7726936/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f67636f6c6f72325f3030392e6a7067/ "En jaune de Damas. J'ai le même à la maison.")](https://framabag.org/camo/36cc9430bf3a2a7ed16993817156e1fdd7726936/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f67636f6c6f72325f3030392e6a7067/)

En jaune de Damas. J'ai le même à la maison.

### Balsamiq mockup

Quand j’ai besoin d’un mockup pro pour un client, j’utilise ça. [Ca fait sérieux](http://www.balsamiq.com/products/mockups). En plus c’est ludique à utiliser.

### Transmission

Et oui, j’utilise ce [client bittorrent](http://www.transmissionbt.com/) pour le travail. Dès que je télécharge un gros truc, genre ISO linux, je passe par torrent. C’est juste plus efficace. J’en fais aussi usage pour télécharger des vidéos dans une autre langue que celle diffusée en France afin de pouvoir apprendre ce langage, ce que je fais entrer dans la catégorie “travail”.

Pour moi bittorent est devenu un protocole incontournable dans l’internet moderne.

### Baobab

Ce logiciel [analyse votre disque dur](http://www.marzocca.net/linux/baobab/) et trouve ce qui prend le plus de place. L’équivalent de Win Dir Stats, mais sous Linux. Simplissime. Indispenable quand vous avez un petit SSD pour pouvoir virer tous ces dossiers *.machin* accumulés au fil du temps.

[![Capture d'écran du logiciel Baobab](https://framabag.org/camo/9714cddc375455c3894d76759aa7647e243ee29a/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f416e616c79736575722d647574696c69736174696f6e2d6465732d646973717565735f3030312e6a7067/ "Le dossier le plus gros dans est le dossier "Musique". Le deuxième est le dossier "Work".")](https://framabag.org/camo/9714cddc375455c3894d76759aa7647e243ee29a/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f416e616c79736575722d647574696c69736174696f6e2d6465732d646973717565735f3030312e6a7067/)

Le dossier le plus gros dans est le dossier "Musique". Le deuxième est le dossier "Work".

### Evince

Le [visualiseur de documents](http://fr.wikipedia.org/wiki/Evince) (PDF principalement, mais pas que) par défaut sous Ubuntu, ce truc est rapide et fiable. J’adore ce genre de petit outil qui sait se faire oublier.

### sqliteman et pgadmin

Des UI pour administrer des bases [SQLite](http://sametmax.com/mon-environnement-de-travail/sqliteman) et [PostGres](http://www.pgadmin.org/). Quand l’ORM montre ses limites, on est très content de les trouver.

[![Capture d'écran du logiciel SqlMan](https://framabag.org/camo/afbe29e72422bfd1ee20e0b73af8e931407db3d2/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f73716c6974656d616e616765722e6a7067/ "Existe aussi en extension Firefox")](https://framabag.org/camo/afbe29e72422bfd1ee20e0b73af8e931407db3d2/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f73716c6974656d616e616765722e6a7067/)

Existe aussi en extension Firefox

[![Capture d'écran du logiciel PGadmin](https://framabag.org/camo/02e08a8f7f77f13eb27aa8a64d085e4bfcc15b90/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f706741646d696e2d4949495f3032312e6a7067/ "Postgres: 247 niveaux avant d'atteindre tes putains de table. Et mon client adore créer un cluster par appli.")](https://framabag.org/camo/02e08a8f7f77f13eb27aa8a64d085e4bfcc15b90/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f706741646d696e2d4949495f3032312e6a7067/)

Postgres: 247 niveaux avant d'atteindre tes putains de table. Et mon client adore créer un cluster par appli.

### LibreOffice

Que ce genre de produit aux capacités gigantesques existe en logiciel libre me fascine toujours. J’en utilise 10% des capacités mais ça reste indispensable pour faire des lettres, des calculs ou des slides en 2 secondes chrono.

## Pour la détente

Bon, je devais parler de mon env de travail, mais entre deux sessions de travail, y a bien une pause non ?

### Rhythmbox

Le lecteur de musique par défaut d’Ubuntu, ne casse pas 3 pattes à un canard, mais je ne veux surtout pas un truc plus gros. J’ai aucune envie de gérer ma collection musical, je veux juste un bouton play et un putain champ de recherche. Le bouton “play/pause” intégré dans le menu son de l’OS est un bonus.

[![Capture d'écran du logiciel rhythmbox](https://framabag.org/camo/5f4c0dbcbf05500406dcf871174f4d7f53c4e7bb/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f727974686d626f782e6a7067/ "Now paying *sweat child of mine*. Where do we go, where do we go now ?")](https://framabag.org/camo/5f4c0dbcbf05500406dcf871174f4d7f53c4e7bb/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f727974686d626f782e6a7067/)

Now paying \*sweat child of mine\*. Where do we go, where do we go now ?

### Sound Converter

[On ne peut pas faire plus simple](http://soundconverter.org/) pour convertir sa musique d’un format à un autre. On ne peut pas.

[![Capture d'écran du logiciel sound converter](https://framabag.org/camo/d229998108ae6ce1a1634aa86a5011e107f4d3f7/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f536f756e64436f6e7665727465725f3031382e6a7067/ "Et j'utilise handbrake pour la même chose pour les videos. Mais j'ai oublié de le mettre et maintenant j'ai la flemme d'éditer.")](https://framabag.org/camo/d229998108ae6ce1a1634aa86a5011e107f4d3f7/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f536f756e64436f6e7665727465725f3031382e6a7067/)

Et j'utilise handbrake pour la même chose pour les videos. Mais j'ai oublié de le mettre et maintenant j'ai la flemme d'éditer.

### Audacity

C’est le [The Gimp de l’audio](http://audacity.sourceforge.net/?lang=fr). C’est hyper dur à utiliser. Mais ça marche.

### Comix

Logiciel super sympas pour [lire les mangas](http://comix.sourceforge.net/) scannés. Ca gère les jpeg, en affiche deux d’un coup, permet un mode de sens de lecture inversé, lit une archive zip directement… Bref, pour les amateurs de scan, c’est cool.

### VLC

Bon. Heu. Hein.

### Caffeine

[Un applet](http://www.omgubuntu.co.uk/2011/01/the-omg-guide-to-must-have-indicator-applets) qui désactive l’écran de veille et l’hibernation quand une vidéo se joue. C’est con, mais il fallait y penser.

## Occasionellement

J’utilise peu ces trucs, mais ça arrive.

### Ghex

Pour [éditer de l’hexa](https://live.gnome.org/Ghex). Une fois tous les 5 ans. Par erreur. Bourré.

[![Capture d'écran du logiciel Ghex](https://framabag.org/camo/3198f0c45f83d606d88ba765bbdda47455b8d652/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f67686578312e6a7067/ "Je dois être très cuit, j'arrive rien à lire")](https://framabag.org/camo/3198f0c45f83d606d88ba765bbdda47455b8d652/687474703a2f2f73616d65746d61782e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30362f67686578312e6a7067/)

Je dois être très cuit, j'arrive rien à lire

### Virtualbox, vmware

De quoi faire toutes sortes de [machines virtuelles](https://www.virtualbox.org/).

Pour tester les nouvelles distribs ou un nouveau script fabric de déploiement. Ou même IE.

### Wireshark

Le [sniffeur de paquets](http://www.wireshark.org/).

Pour la culture. Pour me faire passer pour quelqu’un d’intelligent.

### Dia

Cette [immonde bous](http://doc.ubuntu-fr.org/dia)e de créateur de diagramme. C’est nul, mais alors c’est nulllllllll. Mais y a aucune alternative desktop sous Linux.

### Kompozer

Un éditeur HTML WYSIWYG. Quand j’ai besoin d’un tableau HTML, je le dessine là dedans. Maintenant appelé [BlueGriffon](http://www.bluegriffon.org/).

### Recordmydesktop

Pour [filmer mon bureau](http://doc.ubuntu-fr.org/recordmydesktop) pour des tutos.
