---
title: "Réalisez un audit sécurité de votre système GNU/Linux facilement «"
url: "http://korben.info/faire-audit-linux.html?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+KorbensBlog-UpgradeYourMind+%28Korben%27s+Blog+-+Upgrade+Your+Mind%29&utm_content=Google+Reader"
domain: "korben.info"
created_at: "2017-05-23T02:18:07+0200"
updated_at: "2017-05-23T02:18:09+0200"
language: ""
reading_time: 1
wallabag_id: 664450
status: unread
tags: []
---

# Réalisez un audit sécurité de votre système GNU/Linux facilement «

Source : [korben.info](http://korben.info/faire-audit-linux.html?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+KorbensBlog-UpgradeYourMind+%28Korben%27s+Blog+-+Upgrade+Your+Mind%29&utm_content=Google+Reader)

Développé par la même personne derrière le scanner de malware [Rkhunter](http://www.rootkit.nl/projects/rootkit_hunter.html), **[Lynis](http://www.rootkit.nl/projects/lynis.html)** est un outil qui va vous permettre de réaliser un audit simple de votre machine sous GNU/Linux.

Pour installer Lynis (sous Ubuntu) :

> sudo apt-get install lynis

Pour lancer le scan :

> sudo lynis -c

[![lynis1](https://framabag.org/camo/1f334290575e9d9f874359a7e176d28ce8eb381c/687474703a2f2f6b6f7262656e2e696e666f2f77702d636f6e74656e742f75706c6f6164732f323031332f30342f6c796e6973312e706e67/)](https://framabag.org/camo/1f334290575e9d9f874359a7e176d28ce8eb381c/687474703a2f2f6b6f7262656e2e696e666f2f77702d636f6e74656e742f75706c6f6164732f323031332f30342f6c796e6973312e706e67/)

Ensuite, l'analyse se fera sur les utilitaires systèmes, le bootloader et les services, le kernel, la mémoire et les processus, tout ce qui est utilisateurs, groupes et authentification, les shells, le système de fichiers, le stockage, NFS, DNS, les ports et les packages, la config réseau, les imprimantes, les logiciels de messagerie, le firewall, le serveur web, la config SSH, SNMP, les bases de données, LDAP, PHP, Squid, les logs, les services non sécurisés, la crontab, les comptes, l'heure et la synchronisation temporelle, le [chiffrement](http://free.korben.info/index.php/Chiffrement_et_St%C3%A9ganographie), la virtualisation, les frameworks de sécurité présents, les softs de vérification d'intégrité des fichiers, les scanners de malware, les utilitaires systèmes, les répertoires home...etc.

Le scan se termine ensuite par une liste de suggestions plus ou moins longue de petites choses à améliorer pour rendre votre système plus sécurisé.

[![lynis2](https://framabag.org/camo/f6d19129045912a2aa9c71729d8f58a8375f46c3/687474703a2f2f6b6f7262656e2e696e666f2f77702d636f6e74656e742f75706c6f6164732f323031332f30342f6c796e697332312e706e67/)](https://framabag.org/camo/f6d19129045912a2aa9c71729d8f58a8375f46c3/687474703a2f2f6b6f7262656e2e696e666f2f77702d636f6e74656e742f75706c6f6164732f323031332f30342f6c796e697332312e706e67/)

Pour info, le rapport complet, une fois achevé se trouve ici : **/var/log/lynis.log**

Par exemple, pour visualiser uniquement les choses qui urgent (Warning), il suffit de faire un petit grep :

> sudo grep Warning /var/log/lynis.log

Et pour consulter uniquement les bons conseils de Lynis :

> sudo grep Suggestion /var/log/lynis.log

De quoi, déjà, faire un bon petit tour d'horizon sur les faiblesses de votre système et ne rien laisser grand ouvert qu'un méchant hacker pourrait exploiter.

[Source](http://www.ubuntugeek.com/lynis-security-and-system-auditing-tool.html)
