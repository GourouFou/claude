---
title: "Installer Subsonic sur un Synology «"
url: "http://korben.info/subsonic-synology.html"
domain: "korben.info"
created_at: "2017-05-23T02:18:26+0200"
updated_at: "2017-05-23T02:18:26+0200"
language: ""
reading_time: 1
wallabag_id: 664623
status: unread
tags: []
---

# Installer Subsonic sur un Synology «

Source : [korben.info](http://korben.info/subsonic-synology.html)

Vous êtes plutôt pour louer votre musique sur [Spotify](http://www.korben.info/spotify-sans-invitation.html) ? Ou pour la confier à [Google](http://www.amazon.fr/s/ref=sr_nr_n_0?fst=as%3Aoff&rh=n%3A301061%2Ck%3Agoogle&keywords=google&tag=amazon03abc-21&ie=UTF8&qid=1447084683&rnid=1703605031) Music ?

Dans les 2 cas, il peut y avoir des soucis... Si votre abonnement Spotify s'arrête ou si Google suspend votre compte, vous pouvez dire adieu à votre musique. La solution idéale, ici c'est un gros [disque dur](http://www.amazon.fr/s/ref=as_li_ss_tl?_encoding=UTF8&camp=1642&creative=19458&field-keywords=disque%20dur&linkCode=ur2&rh=i%3Aaps%2Ck%3Adisque%20dur&tag=amazon03abc-21&url=search-alias%3Daps) avec vos bons vieux MP3 dessus et un logiciel comme Subsonic qui permet de faire tout pareil mais en local avec vos propres fichiers.

J'ai déjà parlé de [Subsonic](http://korben.info/subsonic-creez-votre-propre-clone-de-deezer.html), donc je ne reviendrai pas dessus. Ça s'installe très facilement. Mon tuto d'aujourd'hui va vous permettre simplement d'installer Subsonic sur un serveur Synology (un NAS).

Vous allez, voir, ça se fait assez vite puisqu'un développeur à packagé tout cela pour notre plus grand bonheur.

Loggez-vous sur votre interface DSM et allez dans le centre de packages.

[![](https://framabag.org/camo/38e14939a828a56b63860759845f33221c13d8de/687474703a2f2f6b6f7262656e2e696e666f2f77702d636f6e74656e742f75706c6f6164732f323031322f30312f63656e7472657061636b6167652e6a7067/ "centrepackage")](https://framabag.org/camo/38e14939a828a56b63860759845f33221c13d8de/687474703a2f2f6b6f7262656e2e696e666f2f77702d636f6e74656e742f75706c6f6164732f323031322f30312f63656e7472657061636b6167652e6a7067/)

Cliquez sur le bouton paramètres et ajoutez le dépôt suivant (Sources de paquet) :

> http://pcloadletter.comlu.com

Vous vous retrouverez alors avec les applications suivantes dans l'onglet "Autres source" :

[![](https://framabag.org/camo/de940d16e78f65db4cd3b464e61c4a68c46e3231/687474703a2f2f6b6f7262656e2e696e666f2f77702d636f6e74656e742f75706c6f6164732f323031322f30312f6175747265736f75726365732e6a7067/ "autresources")](https://framabag.org/camo/de940d16e78f65db4cd3b464e61c4a68c46e3231/687474703a2f2f6b6f7262656e2e696e666f2f77702d636f6e74656e742f75706c6f6164732f323031322f30312f6175747265736f75726365732e6a7067/)

Easy... Pour fonctionner, Subsonic a besoin de Java SE. Installez la version 6. J'ai testé avec la version 7 et ça ne fonctionne pas. Installez donc Java SE for Embedded 6. Il se peut que l'install de Java vous demandent 2 fichiers pour fonctionner. Téléchargez les et placez les sans les décompresser, dans le répertoire "public" de votre NAS :

Lancez ensuite l'install de JavaSE. Une fois que c'est ok, passez à l'installation de Subsonic. Une fois finie, retournez dans l'onglet "Installé" et cliquez sur le lien "Lancer" pour démarrer le service.

[![](https://framabag.org/camo/7264d6a7f11b19e2574fe384d4f9c20a6d3a1f84/687474703a2f2f6b6f7262656e2e696e666f2f77702d636f6e74656e742f75706c6f6164732f323031322f30312f737562736f6e69636c616e6365722e6a7067/ "subsoniclancer")](https://framabag.org/camo/7264d6a7f11b19e2574fe384d4f9c20a6d3a1f84/687474703a2f2f6b6f7262656e2e696e666f2f77702d636f6e74656e742f75706c6f6164732f323031322f30312f737562736f6e69636c616e6365722e6a7067/)

Et voilà. Maintenant, pour accèder à Subsonic, il suffit d'aller sur l'IP de votre NAS suivi du port 4040 (http://192.168.X.X:4040 par exemple) ou de passer par l'icone Subsonic présente dans le menu de DSM.

Ensuite, à part le client web, je vous invite à jeter un oeil aux clients [Windows, Mac, Air, Android, iPhone](http://www.subsonic.org/pages/apps.jsp)...etc

[![](https://framabag.org/camo/809e3c17fc10b26eefe76748b9bfda5ce31fceac/687474703a2f2f6b6f7262656e2e696e666f2f77702d636f6e74656e742f75706c6f6164732f323031322f30312f436c69656e744169722e6a7067/ "ClientAir")](https://framabag.org/camo/809e3c17fc10b26eefe76748b9bfda5ce31fceac/687474703a2f2f6b6f7262656e2e696e666f2f77702d636f6e74656e742f75706c6f6164732f323031322f30312f436c69656e744169722e6a7067/)

Maintenant, vous n'avez plus d'excuse pour foutre votre musique n'importe où dans le cloud alors qu'elle peut être bien au chaud sur un disque dur, chez vous.
