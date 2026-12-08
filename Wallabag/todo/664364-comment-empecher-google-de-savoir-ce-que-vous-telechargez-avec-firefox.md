---
title: "Comment empêcher Google de savoir ce que vous téléchargez avec Firefox ? «"
url: "http://korben.info/comment-empecher-google-savoir-ce-telechargez-firefox.html"
domain: "korben.info"
created_at: "2017-05-23T02:17:49+0200"
updated_at: "2017-05-23T02:17:49+0200"
language: ""
reading_time: 1
wallabag_id: 664364
status: unread
tags: []
---

# Comment empêcher Google de savoir ce que vous téléchargez avec Firefox ? «

Source : [korben.info](http://korben.info/comment-empecher-google-savoir-ce-telechargez-firefox.html)

*Edit : Mon article contenait des erreurs, je viens de le corriger.*

Depuis un moment, Mozilla propose une fonctionnalité de [filtre anti-malware](https://wiki.mozilla.org/Security/Features/Application_Reputation_Design_Doc). Cela veut dire qu'à chaque fois que vous téléchargez un fichier, celui-ci est analysé et vous êtes averti s'il s'agit d'un fichier vérolé. Pour effectuer cette vérification, Mozilla récupère auprès de ses partenaires (Dont [Google](http://www.amazon.fr/s/ref=sr_nr_n_0?fst=as%3Aoff&rh=n%3A301061%2Ck%3Agoogle&keywords=google&tag=amazon03abc-21&ie=UTF8&qid=1447084683&rnid=1703605031) fait partie) une liste de sites contenant des malwares et des sites de phishing. Une double vérification auprès de ces mêmes partenaires est faite lorsqu'un site contenant des véroles est détecté.

[Dans la prochaine version de Firefox,](https://support.mozilla.org/en-US/kb/how-does-phishing-and-malware-protection-work) (la numéro 32 qui sortira en septembre), la **version pour [Windows](http://www.amazon.fr/s/ref=nb_sb_noss_2?__mk_fr_FR=%C3%85M%C3%85%C5%BD%C3%95%C3%91&url=search-alias%3Daps&field-keywords=windows&tag=amazon03abc-21&rh=i%3Aaps%2Ck%3Awindows)** vérifiera la signature de chacun des logiciels que vous téléchargez. Si celui-ci est signé, Firefox comparera cette signature avec une liste d'éditeurs connus. Si ce n'est pas le cas, Firefox enverra des métadonnées concernant le téléchargement aux API du **filtre Safe Browsing de Google**. En gros, à chaque fois que vous [téléchargez](https://wiki.mozilla.org/Security/Features/Application_Reputation_Design_Doc#How_to_turn_off_this_feature) un truc non signé, Google le sait et connait votre IP, l'URL de téléchargement, le nom du fichier, son contenu...etc.

> When a binary file is downloaded, the user-agent extracts several pieces of metadata about the file, including:
>
> - The target URL from which the file was downloaded, its referrer URL and any URLs in the redirect chain.
> - The SHA-256 hash of the contents of the file.
> - Any certificate verification information obtained through the [Windows](http://korben.info/univers/windows) Authenticode APIs.
> - The length of the file in bytes.
> - The suggested filename for the download.

C'est pratique si vous n'êtes pas capable de distinguer un contenu légitime d'un autre qui le serait moins. Mais pour ceux qui veulent s'en passer, voici comment le désactiver.

Tout d'abord, pour désactiver simplement l'appel aux API de Google, il suffit de taper dans la barre d'URL

> about:config

Puis de rechercher l'option suivante :

> browser.safebrowsing.appRepURL

De double cliquer dessus et de supprimer l'URL de Google.

[![ff312](https://framabag.org/camo/0a8940534b503deaae1a1bbf13a7c90d8b34d0e8/687474703a2f2f6b6f7262656e2e696e666f2f77702d636f6e74656e742f75706c6f6164732f323031342f30372f66663331322d363530783239372e706e67/)](http://korben.info/wp-content/uploads/2014/07/ff312.png)

Autrement, vous pouvez aussi désactiver toute la fonctionnalité en vous rendant dans les préférences de Firefox, menu Sécurité et décochez la case "Bloquer les sites signalés comme étant des sites d'attaque"

[![ff2](https://framabag.org/camo/86b57f251f148a69285c1a7c15a9f2ad447352cd/687474703a2f2f6b6f7262656e2e696e666f2f77702d636f6e74656e742f75706c6f6164732f323031342f30372f636f6d6d656e742d656d7065636865722d676f6f676c652d7361766f69722d63652d74656c656368617267657a2d66697265666f782d363530783430382e706e67/)](http://korben.info/wp-content/uploads/2014/07/comment-empecher-google-savoir-ce-telechargez-firefox.png)

Et voilà ! Attention, désactiver ces options peut vous exposer à des dangers. Faites-le uniquement si vous savez ce que vous faites.

[Source](http://www.ghacks.net/2014/07/23/prevent-firefox-sending-download-information-google/)
