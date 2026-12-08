---
title: "TUTO : activer le VPN Freebox et s'y connecter : Configuration OpenVPN"
url: "http://www.gamergen.com/actualites/tuto-freebox-activer-vpn-configuration-pc-android-guide-207022-4"
domain: "www.gamergen.com"
created_at: "2017-05-23T02:17:52+0200"
updated_at: "2017-05-23T02:17:52+0200"
language: ""
reading_time: 3
wallabag_id: 664398
status: unread
tags: []
---

# TUTO : activer le VPN Freebox et s'y connecter : Configuration OpenVPN

Source : [www.gamergen.com](http://www.gamergen.com/actualites/tuto-freebox-activer-vpn-configuration-pc-android-guide-207022-4)

Grâce aux explications détaillées dans la page précédente, vous avez vu comment activer la configuration PPTP à travers l'interface *Freebox OS* et la mettre en place sur Windows/Android. Cette méthode est la plus simple, la plus rapide. Toutefois, PPTP n'est pas réputé pour sa sécurité. Préférez donc OpenVPN, même si la configuration est un peu plus longue.

Maintenant, il est l'heure de s'attaquer à la seconde option : la configuration OpenVPN. Choissez la configuration qui vous correspond, à savoir *OpenVPN Routé* (TUN) ou *Bridge* (TAP). Si vous n'avez pas envie de vous attarder dans les détails, choisissez le mode Routé sans vous poser de questions.

De base, le mode routeur est recommandé, à moins que vous ne soyez un utilisateur averti, auquel cas vous auriez besoin de faire transiter des données sur un autre protocole que l'IPv4/IPv6, mais le mode *bridge* est plus complexe à mettre en place. Il faut retenir que le *routing* est adapté à une utilisation normale, tandis que le *bridging* supporte tout type de protocole réseau. Chacun a ses inconvénients et ses avantages, c'est pourquoi les anglophones sont invités à lire [cette documentation officielle](https://community.openvpn.net/openvpn/wiki/BridgingAndRouting).

Pour commencer, configurez votre serveur VPN à partir de [l'interface *Freebox OS*](http://mafreebox.freebox.fr/#Fbx.os.app.settings.VpnServer). Par défaut, le port 16326 (routé) est sélectionné, en *bridge* c'est le port 1723. Toutefois, le port UDP 1124 est assigné officiellement depuis 2004 à *OpenVPN*. Vous pouvez utiliser n'importe quel autre port, tant qu'il n'est pas déjà occupé. Niveau sécurité, même s'il est réputé depuis sa création remontant aux années 1990, le mode de chiffrement *Blowfish* n'est pas recommandé (obsolète). Son successeur, *TwoFish*, n'est pas intégré au VPN de la Freebox. Privilégiez donc l'AES 256, algorithme certifié par la NSA (bien que cet argument soit risible depuis les leaks révélés par Edward Snowden). Appliquez les modifications et téléchargez votre configuration. Le fichier récupéré doit être de la forme config_openvpn_root-ou-bridge_nom-profil.ovpn.

![Freebox-VPN-configuration-bridge-OpenVPN](https://framabag.org/camo/138535b6bc954b8e5b1543d27403b188602b00ad/687474703a2f2f676c6f62616c2d6c6f632e6d6564696167656e2e66722f3039303238303030443030303633393630322e6a7067/)

Ensuite, installez *OpenVPN GUI* en suivant [ce guide](https://vpnfacile.net/tutorial-comment-installer-openvpn-gui-windows-seven.html) illustré étape par étape. Comme indiqué, copiez le fichier récupéré dans le répertoire C:Program FilesOpenVPNconfig. Ensuite, lancez OpenVPN GUI en tant qu'administrateur (obligatoire, sans quoi le logiciel sera inopérant). Dans la barre de notifications, faites un click droit sur l'icône du logiciel puis choisissez de vous connecter. Une boîte de dialogue vous demandera de vous authentifier. Saisissez alors votre couple d'identifiant *Freebox VPN*. Du texte (*log*) défile… vous devriez être connecté dans les secondes qui suivent.

![Freebox-VPN-config-OpenVPN-connexion](https://framabag.org/camo/6dcec9cb5bd8be4d4dde848e4fc4d0dffce4882a/687474703a2f2f676c6f62616c2d6c6f632e6d6564696167656e2e66722f66726565626f782d76706e2d636f6e6669672d6f70656e76706e2d636f6e6e6578696f6e5f3039303135313030443930303633393537322e6a7067/)![Freebox-VPN-config-OpenVPN-connexion-reussie](https://framabag.org/camo/dc4d7dfdf6ffccf4c29205606831541da745bab8/687474703a2f2f676c6f62616c2d6c6f632e6d6564696167656e2e66722f66726565626f782d76706e2d636f6e6669672d6f70656e76706e2d636f6e6e6578696f6e2d726575737369655f3039303135313030443930303633393538322e6a7067/)

Pour ce qui est d'Android, la solution est toute trouvée. Malheureusement, l'application officielle n'est pas assez performante, celle-ci nous ayant retourné une erreur lors de l'import du profil *Freebox*.

Qu'à cela ne tienne, installez [OpenVPN pour Android](https://play.google.com/store/apps/details?id=de.blinkt.openvpn&hl=fr), puis copiez votre profil (fichier \*.ovpn) vers la mémoire de votre terminal. Lancez ensuite l'appli, et comme expliqué tapez sur l'icône dossier. Sélectionnez le fichier de configuration. Un log apparaît, sensiblement identique à celui ci-dessus ; tapez sur l'une ou l'autre icône en bas de l'écran, si vous souhaitez effacer ou conserver cette trace afin de continuer. Revenu à l'accueil, tapez sur le nom du profil. Vous serez invité à rentrer une nouvelle fois vos identifiants… acceptez ensuite que l'application créer une connexion VPN. Au bout de quelques secondes, vous voilà connecté.

![OpenVPN-pour-Android-route-profil](https://framabag.org/camo/72eb838c8cbddada25659d6b085c3d03217a354c/687474703a2f2f676c6f62616c2d6c6f632e6d6564696167656e2e66722f3038303045313031393030303633393730322e706e67/)![OpenVPN-pour-Android-route-identifiants](https://framabag.org/camo/4ddcf05df6a942f24f3f25bb6129fe3d47318ae9/687474703a2f2f676c6f62616c2d6c6f632e6d6564696167656e2e66722f3038303045313031393030303633393639322e706e67/)![OpenVPN-pour-Android-route-connecte](https://framabag.org/camo/5891f0818e97e62a8b3b275295c6fb7ebcf39d0f/687474703a2f2f676c6f62616c2d6c6f632e6d6564696167656e2e66722f3038303045313031393030303633393638322e706e67/)[](http://www.gamergen.com/image/openvpn-pour-android-route-profil-639702-207022 "OpenVPN-pour-Android-route-profil")

Seul inconvénient : si vous avez essayé d'initialiser la séquence avec votre fichier de configuration bridge, l'application vous informera que le réseau virtuel TAP n'est pas pris en charge. Il faudra donc se rabattre sur le TUN (route) pour se connecter de manière sécurisée.

Cette manipulation marque la fin de notre tutoriel dédié au serveur VPN de la *Freebox*. Depuis cette nouvelle mise à jour *firmware* 2.1, celle-ci est également capable d'utiliser le serveur externe comme un client. Utile dans bien des cas, comme télécharger en toute discrétion de manière sécurisée. Pour l'instant, seul le gestionnaire de téléchargements peut se servir de cette source, mais si *Free* étend les accès VPN à d'autres applications, comme faire transiter tout le trafic derrière ce mécanisme, contourner les restrictions de certains services serait un jeu d'enfant.
