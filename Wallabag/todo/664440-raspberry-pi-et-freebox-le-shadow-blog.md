---
title: "Raspberry Pi et Freebox - Le Shadow Blog"
url: "http://shadowblog.fr/article10/raspberry-pi-et-freebox"
domain: "shadowblog.fr"
created_at: "2017-05-23T02:17:57+0200"
updated_at: "2017-05-23T02:18:07+0200"
language: "fr"
reading_time: 4
wallabag_id: 664440
status: unread
tags: []
---

# Raspberry Pi et Freebox - Le Shadow Blog

Source : [shadowblog.fr](http://shadowblog.fr/article10/raspberry-pi-et-freebox)

![](https://framabag.org/camo/3f96c1f327c7d1754488dbd1b1a71bf0bbe79728/687474703a2f2f736861646f77626c6f672e66722f646174612f696d616765732f70695f696e5f66726565626f785f6d696e2e74622e6a7067/)

Dans ce billet je vais vous parler des différentes possibilités d'interaction entre le Raspberry Pi et la Freebox V6 et aussi comment avoir accès à son Raspberry Pi à partir de l’extérieur (Par extérieur comprendre en dehors de son réseau local).

##### Disque Dur 250Go de la Freebox

Le Raspberry Pi peut profiter pleinement du disque dur de la Freebox V6. Pour commencer créer un dossier *freebox* dans la racine par exemple:

``` brush
 mkdir /media/Freebox/ 
```

Il faut ensuite éditer le fichier *ftsab* afin de déclarer le disque dur:

``` brush
 sudo nano /etc/fstab 
```

Puis ajouter la ligne suivante *(Attention cette ligne n'est plus à jour avec la mise à jour du Raspbian)*:

``` brush
 //mafreebox.freebox.fr/disque\040dur/ /freebox cifs _netdev,rwx,uid=1000,gid=1000,credentials=/root/.smbcredentials,iocharset=utf8 0 0
```

***MAJ** (20-03-2013):*

*J'ai fait une mise à jour de la distribution Raspbian, et depuis rien à faire, la commande ci-dessus ne fonctionne plus. Il suffit de la remplacer par celle-ci :*

``` brush:bash;
//mafreebox.freebox.fr/Disque\040dur /media/Freebox cifs _netdev,rw,users,iocharset=utf8,uid=1000,sec=none,file_mode=0777,dir_mode=0777 0 0
```

  
Il faut à présent éditer le fichier *credentials*:

``` brush
 sudo nano /root/.smbcredentials 
```

et y ajouter les lignes suivantes:

``` brush
 username=
password=
```

Il faut les laisser vides tels quels.  
Enfin, il faut "monter" le disque dur en tapant:

``` brush
 mount /media/Freebox
```

Vous avez à présent accès à l'intégralité du disque dur de votre Freebox!

##### Redirections de ports

Afin d'avoir accès à son Raspberry Pi, il faut effectuer une redirection de port sur la Freebox car celle-ci fait office de routeur. Pour cela il faut se rendre sur <http://mafreebox.free.fr/>. Puis dans la section *Réseau Local/Redirection de ports* renseignez dans les compartiments définis comme suit :

- Port externe : Le port que par lequel vous arriverez sur le routeur (la Freebox). 4455 par exemple.
- Protocole : TCP.
- IP : Celle de votre Raspberry Pi. A obtenir en tapant ifconfig sur le terminal du Rpi. La mienne est par exemple 192.168.0.18.
- Port interne : 22 (Protocole utilisé pour le SSH).
- Commentaire : Redirection du port 4455 de la Freebox vers le port 22 du Rpi.

Personnellement, je préfère mettre le même port externe que l'interne. Comme ça je ne m'emmêle pas les pinceaux. Et surtout parce que certains ports sont bloqués au seins des réseaux publics. Je vous conseille donc de mettre 22 aussi pour le port externe à la place du 4455. Mais libre à vous de choisir!

Vous êtes à présent capable de vous connecter en SSH sur votre Raspberry Pi à partir de n'importe quel point ayant internet. Vous pouvez utiliser [**Putty**](http://blog.kerkouche.net/article5/connexion-en-ssh-sur-le-raspberry-pi) ou bien l'extension Chrome **[Secure Shell](https://chrome.google.com/webstore/detail/secure-shell/pnhechapfaindjhompbnflcldabbghjo?hl=fr)**.

Il faut renseigner dans le champ IP celui de votre Freebox, elle est renseignée sur la page d'accueil de <http://mafreebox.free.fr/>, dans le champ port, le port externe que vous avez choisi. Pour le nom d'utilisateur, celui de votre Raspberry ("pi" par défaut) et enfin votre mot de passe Raspberry ("raspberry" par défaut, que je vous conseille vivement de changer).

##### Fixer l'IP de son Raspberry Pi à partir de la Freebox

La Freebox peut ré-allouer au bout d'un certain temps une autre adresse IP de façon arbitraire. Il serait donc judicieux de fixer cette dernière. Plusieurs méthodes existe. Comme celle de modifier le fichier de configuration au sein du Rpi lui même. Je vais plutôt vous montrer ici comment le faire à partir de la Freebox. Le principe est simple, on récupère d'abord l'adresse MAC du Rpi, qui elle ne change pas en tapant *ifconfig* sur le terminal du Rpi.

  
Ensuite il faut se rendre sur <http://mafreebox.free.fr/> dans la section *Réseau Local/Redirection de ports/Baux Dynamiques*. Vous y trouverez l'ensemble des appareils actuellement connectés à la Freebox, dont le Rpi. Vérifier que avez bien la bonne adresse MAC qui renseignée ici aussi. Se rendre à présent dans la section *Réseau Local/Redirection de ports/Baux statiques* et renseigner les champs comme suit:

- MAC : l'adresse MAC du Rpi
- IP : l'IP que vous voulez fixer. (Lui donner celle que le Rpi utilise durant votre manipulation).
- Commentaire : Adresse IP fixe du Raspberry Pi

Voila pour ce que l'on peut faire avec une Freebox V6. J'imagine que cela doit être relativement similaire avec n'importe quel autre routeur.

##### Une place pour le Raspberry Pi dans votre Freebox V6

Non ce n'est pas une blague! Je suis tombé sur ce [blog](http://www.premslesite.fr/2012/07/raspberry-pi-petit-mais-costaud/comment-page-1/#comment-518) qui explique qu'il a tout simplement intégré le Rpi dans un emplacement vide situé derrière la Freebox, je reprends ici ses explications.

La Freebox V6 est en fait une coque assez vide. Elle possède une trappe à l’arrière, pour y loger une future carte d’extension. Ce logement est ventilé en plus ! On peut facilement y placer le Raspberry Pi. Pour l’alimentation, on peut utiliser l'un des ports USB que Free a eu la bonne idée d’implanter à l’arrière aussi.

![](https://framabag.org/camo/71e4c561eb748e8793c917c8ff167d19e95a4a04/687474703a2f2f736861646f77626c6f672e66722f646174612f696d616765732f70695f696e5f66726565626f782e6a7067/)

Résultat, un serveur totalement invisible. Notez la mousse subtilement collée sous la carte, afin d’isoler les composants soudés en dessous.

En ce qui me concerne j'avais acheté un boitier pour protéger mon Raspberry Pi, et il y a très largement la place pour que le Rpi s'y loge avec boitier. Je ne suis pas sûr que la mousse soit d'ailleurs une bonne idée pour des questions de conduction thermique.
