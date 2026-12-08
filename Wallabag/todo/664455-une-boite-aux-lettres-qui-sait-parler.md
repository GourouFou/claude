---
title: "Une boite aux lettres qui sait parler ..."
url: "http://www.touteladomotique.com/index.php?option=com_content&view=article&id=394"
domain: "www.touteladomotique.com"
created_at: "2017-05-23T02:18:08+0200"
updated_at: "2017-05-23T02:18:09+0200"
language: ""
reading_time: 3
wallabag_id: 664455
status: unread
tags: []
---

# Une boite aux lettres qui sait parler ...

Source : [www.touteladomotique.com](http://www.touteladomotique.com/index.php?option=com_content&view=article&id=394)

Il y a plusieurs années, sur ce site, je vous ai montré comment je détectais le passage du facteur grâce à un capteur sur ma boite aux lettres. Aujourd'hui, les technologies ont évolué, il est temps de remettre à niveau ma boite aux lettres :-)

![2012-04-09%252017.17.31.jpg](https://framabag.org/camo/48b2637bfdabd381f440e4060152ffbf49abddee/68747470733a2f2f6c68332e676f6f676c6575736572636f6e74656e742e636f6d2f2d764e4b4f4950467a7a38732f54344d392d7743517544492f41414141414141414534672f7770744838696a5f4336772f733634302f323031322d30342d3039253235323031372e31372e33312e6a7067/)

A l'époque, j'avais installé un capteur DS10A US (310Mhz) à l'extérieur de ma boite aux lettres. Et j'avais mis un capteur de porte sur le clapet. Je lisais ces infos depuis Homeseer, grâce à mon RFXCOM. J'avais constaté les inconvénients suivants:

- Le capteur en 310Mhz n'était pas utilisable avec ma Zibase, j'étais obligé de garder un PC avec Homeseer,
- J'avais pas mis de capteur sur l'ouverture de porte, donc je perdais certains dépots de colis,
- La réception de mon capteur 310mhz était parfois en erreur.

Dans cette nouvelle installation, j'essaye de résoudre tous ces problèmes. Tout d'abord, je place deux capteurs : Un sur le clapet et un sur la porte. Je branche ces deux capteurs en série sur mon DS10A.

![2012-02-18%252017.53.26.jpg](https://framabag.org/camo/0a67fae91d7eb8276e779658dc0f903ae1cad0be/68747470733a2f2f6c68352e676f6f676c6575736572636f6e74656e742e636f6d2f2d66596b6f44526b777331552f54344d2d695351673132492f41414141414141414535412f68626e334b55364e4e77772f733634302f323031322d30322d3138253235323031372e35332e32362e6a7067/)

Ensuite, j'ai voulu modifier mon DS10A US pour améliorer ses communications. J'ai trouvé sur internet une astuce pour améliorer l'antenne, mais après quelques tests et après une discussion avec Bert (notre expert de RFXCOM), je me suis rendu compte que ce n'était pas mieux. Je recevais encore moins bien !

Bert m'a conseillé de [modifier le DS10A pour le passer en 433Mhz](http://www.touteladomotique.com/index.php?option=com_content&view=article&id=388:2012040301&catid=5:domotique&Itemid=14). J'ai sauté sur l'occasion car ça m'a permis de déplacer mon automatisme de Homeseer vers la Zibase. C'est pour moi une étape de plus sur la longue route qui m'amène à éteindre définitivement mon PC Homeseer.

Voilà ce que ça donne une fois fini.

![2012-04-09%252017.17.38.jpg](https://framabag.org/camo/b81d232e21ec9f415a4cfa5f829d13a7dc9c64a7/68747470733a2f2f6c68342e676f6f676c6575736572636f6e74656e742e636f6d2f2d4758502d5f6f43416358302f54344d393934775a4375492f41414141414141414534632f6d544e635f54704a586f4d2f733634302f323031322d30342d3039253235323031372e31372e33382e6a7067/)

Il ne faut pas oublier de faire sortir l'antenne à l'extérieur de la boite aux lettres. Sinon, les signaux du DS10A n'arrivent pas à sortir.

![2012-04-09%252017.18.06.jpg](https://framabag.org/camo/b0af1af404411472c80c9fd26d55958dcdb267a2/68747470733a2f2f6c68362e676f6f676c6575736572636f6e74656e742e636f6d2f2d76444f5a4d4839674637632f54344d392d5078614175492f41414141414141414534592f6b446a456a44472d625a672f733634302f323031322d30342d3039253235323031372e31382e30362e6a7067/)

Maintenant, il faut passer à l'installation du coté de la Zibase. Il faut créer en premier un périphérique de type détecteur. Puis enregistrer l'identifiant du détecteur modifié.

![Sans%2520titre%25209.jpg](https://framabag.org/camo/70c92e9f16dccc2f238229f2b32d8fe1e257451d/68747470733a2f2f6c68332e676f6f676c6575736572636f6e74656e742e636f6d2f2d39524f716e774d325435382f54344e42546a70563670492f414141414141414145356f2f5974753969506c467672512f733634302f53616e73253235323074697472652532353230392e6a7067/)

Ensuite, il faut créer un scénario. Lorsque mon scénario est activé, j'appelle une URL pushingbox.com afin de notifier mon évènement sur mon Android, l'iphone de ma femme, mon iPad et le compte twitter de ma maison.

![Sans%2520titre%252010.jpg](https://framabag.org/camo/f0899ae818a980140ffb927527e2f7b8442d86c8/68747470733a2f2f6c68362e676f6f676c6575736572636f6e74656e742e636f6d2f2d4868423861476f48564c412f54344e425235354c6762492f41414141414141414535552f6a45386b4b4c516b6757772f733634302f53616e7325323532307469747265253235323031302e6a7067/)

La pushing box est un service agréable car vous pouvez modifier vos notifications au cours du temps. Sur mon installation, j'ai des Infos, des Alertes et des Alarmes. Je programme un niveau de notification différent selon le niveau du message.

Pour ma boite aux lettres, il s'agit d'une alerte...

![Sans%2520titre%252011.jpg](https://framabag.org/camo/6f5eaef1559c9fc416ca3e83620b1c25ab7811c1/68747470733a2f2f6c68352e676f6f676c6575736572636f6e74656e742e636f6d2f2d7731505355515f446447732f54344e42523958535167492f41414141414141414535632f47485256333445437074552f733634302f53616e7325323532307469747265253235323031312e6a7067/)

Les messages sont envoyés en push 3G vers tous les terminaux déclarés sur la pushing box.

![SC20120409-220752.png](https://framabag.org/camo/cfb2584166c695746f95212a677ee1de445b8c2c/68747470733a2f2f6c68332e676f6f676c6575736572636f6e74656e742e636f6d2f2d4979303859346e2d754b592f54344e42347879416c66492f41414141414141414535382f6b4b62586e69496448514d2f733634302f534332303132303430392d3232303735322e706e67/)

Toutes mes notifications sont aussi envoyées vers le compte twitter de ma maison. Je me sers de twitter comme un log qui est stocké en dehors de mon domicile. Ce compte twitter est personnel, je ne le partage qu'avec les membres de ma famille.

![Sans%2520titre%25208.jpg](https://framabag.org/camo/79e0488d9e926cf58a470097d509f5874dd64900/68747470733a2f2f6c68362e676f6f676c6575736572636f6e74656e742e636f6d2f2d31354e7266435f795068632f54344e42545657355f39492f41414141414141414535732f5449455f4a7a4d6d69414d2f733634302f53616e73253235323074697472652532353230382e6a7067/)

Pour finir, je fais comme pour ma sonnette intelligente. Lorsqu'une personne touche ma boite aux lettres, je me fais un petit mail avec 5 photos prises de ma caméra. [C'est en fait le même script que sur ce précédent article que je réutilise](http://www.touteladomotique.com/index.php?option=com_content&view=article&id=355:2012030901&catid=5:domotique&Itemid=14).

![Sans%2520titre%25202.jpg](https://framabag.org/camo/c54b949380280d44952bbafc89b47b609dbfbd07/68747470733a2f2f6c68352e676f6f676c6575736572636f6e74656e742e636f6d2f2d6f54517a7a766f626c6f4d2f54344e42534449524c7a492f41414141414141414535592f6a35574d50316b724a75592f733634302f53616e73253235323074697472652532353230322e6a7067/)

## En conclusion

Ma boite aux lettres est enfin revisée. J'espère que j'ai bien corrigé tous les défauts et que je n'en ai pas ajouté de nouveaux ! Pour l'instant ça fonctionne, et j'ai hâte de tester ces nouvelles fonctionnalités depuis mon travail.

Je vais pouvoir continuer à modifier mes DS10A pour améliorer mon frigo et ma chasse d'eau ... Je vous reparlerais ici dès que j'ai avancé ...

D'autres photos sont disponibles sur [l'album Picasa de cet article](https://picasaweb.google.com/110875323307651128116/ArticleBAL?authuser=0&feat=directlink).

 

[TABLE]
