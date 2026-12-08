---
title: "[TUTO] Mettre en place un serveur VPN sur un RASPBERRY PI"
url: "http://bidouiller.fr/2013/03/01/tuto-mettre-en-place-un-serveur-vpn-sur-un-raspberry-pi/"
domain: "bidouiller.fr"
created_at: "2017-05-23T02:17:57+0200"
updated_at: "2017-05-23T02:17:57+0200"
language: ""
reading_time: 1
wallabag_id: 664441
status: unread
tags: []
---

# [TUTO] Mettre en place un serveur VPN sur un RASPBERRY PI

Source : [bidouiller.fr](http://bidouiller.fr/2013/03/01/tuto-mettre-en-place-un-serveur-vpn-sur-un-raspberry-pi/)

Commencez par tester le noyau avec cette commande :

sudo modprobe ppp-compress-18

[![](https://images-blogger-opensocial.googleusercontent.com/gadgets/proxy?url=http%3A%2F%2F2.bp.blogspot.com%2F-oZhySLMNK0Q%2FUPvMtIaAIGI%2FAAAAAAAAAI8%2Fatmb7wzcecg%2Fs1600%2F15.png&container=blogger&gadget=a&rewriteMime=image%2F*)](http://2.bp.blogspot.com/-oZhySLMNK0Q/UPvMtIaAIGI/AAAAAAAAAI8/atmb7wzcecg/s1600/15.png)

si vous n’avez aucun message après cette commande c’est que tout est OK

tapez maintenant cette commande pour installer le paquet PPTPD:

sudo apt-get install pptpd

[![](https://images-blogger-opensocial.googleusercontent.com/gadgets/proxy?url=http%3A%2F%2F1.bp.blogspot.com%2F-PzVBvw_AY94%2FUPvMtW9FtzI%2FAAAAAAAAAJE%2Fvy89SddwFaY%2Fs1600%2F16.png&container=blogger&gadget=a&rewriteMime=image%2F*)](http://1.bp.blogspot.com/-PzVBvw_AY94/UPvMtW9FtzI/AAAAAAAAAJE/vy89SddwFaY/s1600/16.png)

faites « Y » pour valider l’installation.

éditez ensuite le ficher pptpd.conf avec la commande :

sudo nano /etc/pptpd.conf

[![](https://images-blogger-opensocial.googleusercontent.com/gadgets/proxy?url=http%3A%2F%2F2.bp.blogspot.com%2F-x75uCphmS3A%2FUPvODAJaoTI%2FAAAAAAAAAJU%2Fe3yklcn8Mmc%2Fs1600%2F17.png&container=blogger&gadget=a&rewriteMime=image%2F*)](http://2.bp.blogspot.com/-x75uCphmS3A/UPvODAJaoTI/AAAAAAAAAJU/e3yklcn8Mmc/s1600/17.png)

descendez au bas du fichier avec les flèches directionnelles et collez ça :

localip 192.168.0.1

remoteip 192.168.0.60-70

localip correspond à l’adresse IP de votre RASPBERRY PI (pour moi il s’agit de l’adresse 192.168.0.24)

remoteip correspond a la plage d’adresse que vous donnerez aux périphériques qui se connecteront par le VPN (dans mon cas j’ai défini une plage d’adresses de 192.168.0.60 à 192.168.0.70)

Éditez maintenant le fichier pptpd-options avec cette commande :

sudo nano /etc/ppp/pptpd-options

[![](https://images-blogger-opensocial.googleusercontent.com/gadgets/proxy?url=http%3A%2F%2F4.bp.blogspot.com%2F-6hdk955hwaY%2FUPvPxGIM4mI%2FAAAAAAAAAJk%2FJLkW11eyUvQ%2Fs1600%2F18.png&container=blogger&gadget=a&rewriteMime=image%2F*)](http://4.bp.blogspot.com/-6hdk955hwaY/UPvPxGIM4mI/AAAAAAAAAJk/JLkW11eyUvQ/s1600/18.png)

descendez au bas du fichier et collez ceci :

ms-dns 192.168.1.1

nobsdcomp

noipx

mtu 1490

mru 1490

éditez le fichier chap-secrets avec ceci :

sudo nano /etc/ppp/chap-secrets

ajoutez une ligne comme celle-ci :

username\[TAB\]\*\[TAB\]password\[TAB\]\*

(tab correspond à la touche TABULATION)

Redémarrez le service pptpd avec :

sudo service pptpd restart

[![](https://images-blogger-opensocial.googleusercontent.com/gadgets/proxy?url=http%3A%2F%2F4.bp.blogspot.com%2F-3IJBfAzOk9A%2FUPvZYGedg_I%2FAAAAAAAAAJ0%2Fnmznc7uB8Kg%2Fs1600%2F19.png&container=blogger&gadget=a&rewriteMime=image%2F*)](http://4.bp.blogspot.com/-3IJBfAzOk9A/UPvZYGedg_I/AAAAAAAAAJ0/nmznc7uB8Kg/s1600/19.png)

ouvrir le fichier syctl.conf avec la commande :

sudo nano /etc/sysctl.conf

[![](https://images-blogger-opensocial.googleusercontent.com/gadgets/proxy?url=http%3A%2F%2F4.bp.blogspot.com%2F-haHWvn5glLs%2FUPvZw3ol6EI%2FAAAAAAAAAJ8%2FioreQf-xGIs%2Fs1600%2F20.png&container=blogger&gadget=a&rewriteMime=image%2F*)](http://4.bp.blogspot.com/-haHWvn5glLs/UPvZw3ol6EI/AAAAAAAAAJ8/ioreQf-xGIs/s1600/20.png)

collez cette ligne en fin de fichier :

net.ipv4.ip_forward=1

sauvegardez puis quittez l’éditeur avec la combinaison CTRL+X puis appuyez sur Y pour confirmer la modification et enfin ENTRÉE pour finaliser la modification.

exécuter la commande :

sudo sysctl -p

[![](https://images-blogger-opensocial.googleusercontent.com/gadgets/proxy?url=http%3A%2F%2F1.bp.blogspot.com%2F-w3RWDkS5nYk%2FUPva4RbN1oI%2FAAAAAAAAAKM%2FDsTBdDFUDEA%2Fs1600%2F21.png&container=blogger&gadget=a&rewriteMime=image%2F*)](http://1.bp.blogspot.com/-w3RWDkS5nYk/UPva4RbN1oI/AAAAAAAAAKM/DsTBdDFUDEA/s1600/21.png)

cette commande permet d’appliquer les changements.

Maintenant vous devez rediriger sur votre BOX opérateur le port 1723 en TCP sur le port 1723 de votre RASPBERRY PI.

il ne vous reste plus qu’à configurer votre téléphone:

menu réglages

[![](https://images-blogger-opensocial.googleusercontent.com/gadgets/proxy?url=http%3A%2F%2F1.bp.blogspot.com%2F-G0T1tqRqp-w%2FUPvdJpqQqlI%2FAAAAAAAAAKc%2Fr8ubOHHmorU%2Fs1600%2F22.png&container=blogger&gadget=a&rewriteMime=image%2F*)](http://1.bp.blogspot.com/-G0T1tqRqp-w/UPvdJpqQqlI/AAAAAAAAAKc/r8ubOHHmorU/s1600/22.png)

cliquez sur général

Cliquez sur VPN

[![](https://images-blogger-opensocial.googleusercontent.com/gadgets/proxy?url=http%3A%2F%2F4.bp.blogspot.com%2F-NnUyjqco8fg%2FUPvdJ-agI3I%2FAAAAAAAAAKk%2FjWB3Fv84p60%2Fs1600%2F23.png&container=blogger&gadget=a&rewriteMime=image%2F*)](http://4.bp.blogspot.com/-NnUyjqco8fg/UPvdJ-agI3I/AAAAAAAAAKk/jWB3Fv84p60/s1600/23.png)

ajoutez une configuration VPN…

[![](https://images-blogger-opensocial.googleusercontent.com/gadgets/proxy?url=http%3A%2F%2F3.bp.blogspot.com%2F-eg_uWlBLMCw%2FUPvdKK1C5uI%2FAAAAAAAAAKg%2FG8hjaC-rrqU%2Fs1600%2F24.png&container=blogger&gadget=a&rewriteMime=image%2F*)](http://3.bp.blogspot.com/-eg_uWlBLMCw/UPvdKK1C5uI/AAAAAAAAAKg/G8hjaC-rrqU/s1600/24.png)

Configuration de la connection

[![](https://images-blogger-opensocial.googleusercontent.com/gadgets/proxy?url=http%3A%2F%2F4.bp.blogspot.com%2F-FegdJrTNK7M%2FUPvdK4y1pRI%2FAAAAAAAAAKs%2FVdnbBWHKv-w%2Fs1600%2F25.png&container=blogger&gadget=a&rewriteMime=image%2F*)](http://4.bp.blogspot.com/-FegdJrTNK7M/UPvdK4y1pRI/AAAAAAAAAKs/VdnbBWHKv-w/s1600/25.png)

cliquez sur PPTP

Entrez une description

L’adresse IP publique de votre BOX (pour la connaitre allez sur ce site <http://www.monip.org/> votre login dans Compte

et le mot de passe.

et voilà votre serveur VPN est normalement opérationnel !

### Vous avez aimé cet article ? Alors partagez-le avec vos amis en cliquant sur les boutons ci-dessous :
