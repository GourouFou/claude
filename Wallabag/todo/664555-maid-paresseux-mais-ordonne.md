---
title: "Maid – Paresseux mais ordonné ! «"
url: "http://korben.info/maid-ruby-script.html?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+KorbensBlog-UpgradeYourMind+%28Korben%27s+Blog+-+Upgrade+Your+Mind%29"
domain: "korben.info"
created_at: "2017-05-23T02:18:25+0200"
updated_at: "2017-05-23T02:18:25+0200"
language: ""
reading_time: 1
wallabag_id: 664555
status: unread
tags: []
---

# Maid – Paresseux mais ordonné ! «

Source : [korben.info](http://korben.info/maid-ruby-script.html?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+KorbensBlog-UpgradeYourMind+%28Korben%27s+Blog+-+Upgrade+Your+Mind%29)

## Maid – Paresseux mais ordonné !

![Maid – Paresseux mais ordonné !](https://framabag.org/camo/cf174a1f1735818899ab204ccbf90fd675d70622/687474703a2f2f6b6f7262656e2e696e666f2f77702d636f6e74656e742f75706c6f6164732f323031322f30382f77616c6c70617065722d323134373138322e6a7067/ "Maid – Paresseux mais ordonné !")

**[Maid](https://github.com/benjaminoakes/maid)** est un petit soft développé en Ruby, donc qui fonctionne sur tous les OS et qui permet quelque chose de formidable : Automatiser le tri et le classement de vos fichiers (par exemple ceux que vous téléchargez) un peu comme ce que vous faites avec vos règles d'emails.

Maid nécessite de s'intéresser un peu à son "langage" de script mais une fois que vous avez mis les doigts dedans, vous allez pouvoir customiser très finement le rangement, la suppression, et le renommage de tout la bazar que vous avez sur votre [disque dur](http://www.amazon.fr/s/ref=as_li_ss_tl?_encoding=UTF8&camp=1642&creative=19458&field-keywords=disque%20dur&linkCode=ur2&rh=i%3Aaps%2Ck%3Adisque%20dur&tag=amazon03abc-21&url=search-alias%3Daps).

Voici un exemple de script qui vérifie  s'il y a des PDF dans votre dossier Downloads et qui les déplace vers le répertoire "Books"

> Maid.rules do
>
> rule 'downloaded PDF books' do
>
> dir('~/Downloads/\*.pdf').each do \|path\|
>
> move(path, '~/Books')
>
> end
>
> end
>
> end

Maid est très inspiré de l'outil payant [Hazel](http://www.noodlesoft.com/hazel.php) dispo uniquement sous OSX. Maid quant à lui propose de filtrer les fichiers ou d'effectuer les actions en fonction de l'adresse de téléchargement d'origine du fichier, de son extension, de son nom, de sa date de création ou de dernier accès, de la durée d'un fichier audio, de l'espace disque occupé dans un répertoire...etc. Maid permet ensuite de déplacer, supprimer, zipper ou renommer les fichiers.

Bref, que du bonheur si vous aimez un peu scripter. Ensuite, vous aurez le choix entre automatiser le lancement de ces scripts (genre une fois par jour...etc.) ou de les lancer à la main.

[Le code est ici](https://github.com/benjaminoakes/maid#readme) et la [documentation est là](http://rubydoc.info/gems/maid/0.1.0/Maid/Tools).

[Photo](http://wallbase.cc/wallpaper/2147182)

  

**Rejoignez les 55541 korbenautes**  
et réveillez le bidouilleur qui est en vous

[abonnez-vous](http://korben.info/maid-ruby-script.html?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed:+KorbensBlog-UpgradeYourMind+%28Korben%27s+Blog+-+Upgrade+Your+Mind%29#) [en savoir plus](http://korben.info/inscription?from=ensavoirplusabonnement-pagearticle)

"Vous aimez bidouiller ?" [Oui j'adore l'informatique et la technologie](http://korben.info/inscription?from=questionreponse-pagearticle)

**Suivez Korben** Un jour ça vous sauvera la vie.. Ou celle d'un(e) ami(e)
