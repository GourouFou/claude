---
title: "Executer un script sur Raspberry depuis n'importe où"
url: "http://arduino103.blogspot.fr/2013/02/executer-un-script-sur-raspberry-depuis.html"
domain: "arduino103.blogspot.fr"
created_at: "2017-05-23T02:18:25+0200"
updated_at: "2017-05-23T02:18:25+0200"
language: ""
reading_time: 0
wallabag_id: 664590
status: unread
tags: []
---

# Executer un script sur Raspberry depuis n'importe où

Source : [arduino103.blogspot.fr](http://arduino103.blogspot.fr/2013/02/executer-un-script-sur-raspberry-depuis.html)

J'ai un script que j'utilise de temps à autre pour transférer une image vers une carte SD.  
Pour ne pas devoir à chaque fois utiliser le ./burn-occidentalis.sh dans la ligne de commande, j'ai fais le nécessaire pour pouvoir l'invoquer facilement de n'importe répertoire dans une session terminal.

La solution est simple, il suffit de mettre un lien symbolique dans le répertoire /usr/bin à l'aide de la commande ln (qui crée des liens symboliques).

Dans mon cas, burn-occidentalis.sh se trouve dans /home/dodo/pios/

créer le lien symbolique est aussi simple que

cd /usr/bin

sudo ln -s /hom/dodo/pios/burn-occidentalis.sh burn-occidentalis
