---
title: "Les algorithmes de tri et de recherche "
url: "http://info4you13.blogspot.fr/2012/11/les-algorithmes-de-tri-et-de-recherche.html"
domain: "info4you13.blogspot.fr"
created_at: "2017-05-23T02:18:56+0200"
updated_at: "2017-05-23T02:18:56+0200"
language: ""
reading_time: 11
wallabag_id: 664816
status: unread
tags: []
---

# Les algorithmes de tri et de recherche 

Source : [info4you13.blogspot.fr](http://info4you13.blogspot.fr/2012/11/les-algorithmes-de-tri-et-de-recherche.html)

[![icone_pdf.gif](https://framabag.org/camo/272dc6a828e8635d090f0a8a0433386dc36d6116/687474703a2f2f332e62702e626c6f6773706f742e636f6d2f2d487a346d365059356e6a732f554c76486c6a47477763492f4141414141414141414b4d2f36317238346877324e39592f73313630302f69636f6e655f7064662e676966/)](http://adf.ly/FOtEQ)

## Introduction

Le traitement des données pose le problème de leur classement (tri). C'est pour cela que différentes méthodes de tris ont été développées.  
Un algorithme de tri sert à donner un ensemble d'éléments. Il facilite l'accès à l'information et la recherche d'un élément dans une quantité très grande d'information.  
Vu l'importance de l'opération de tri, plusieurs algorithmes performants ont été proposés. Les différents algorithmes présentent des performances différentes, en terme de temps d'exécution et en terme d'espace mémoire requis pour leur exécution.  
Une utilisation courante de l'informatique est la recherche parmi des données présentant des caractéristiques communes, d'éléments satisfaisant certains critères. En général, le critère de recherche porte sur la valeur d'une clé. Par exemple, chercher le numéro de téléphone (tel) d'une personne dans un ensemble de personnes (une personne = nom + adresse + tel).  
Nous allons voir dans ce chapitre les principaux algorithmes de tri et de recherche de données  

## Les algorithmes de tri

### Tri par échange

Le tri par échange est un algorithme de tri peu performant à cause de sa lenteur d'exécution. C'est pourtant l'un des plus étudiés car c'est l'un des plus simples à comprendre.  
Le principe de cet algorithme consiste à prendre chaque élément d'un tableau et le comparer à tous ses suivants, lorsque l'ordre n'est pas respecté les deux éléments sont permutés.  
**  
** **Algorithme de tri par échange**  
Algorithme Tri_echange  
Variables i, j, N, echange : entier  
          T : Tableau \[1..N\] d'entiers  
Début  
      Pour i Allant de 1 à N-1 Faire  
            Pour j Allant de i+1 à N Faire  
                  Si T\[i\] \> T\[j\] Alors  
                       echange ← T\[i\]  
                       T\[i\] ← T\[j\]  
                       T\[j\] ← echange  
                  FinSi  
           FinPour  
     FinPour  
Fin  
**Description**  
Le tableau suivant montre le fonctionnement de cet algorithme

[![tri_par_echange-1.gif](https://framabag.org/camo/e8802da8b18cc756c196020c67d637b5d10b7230/687474703a2f2f322e62702e626c6f6773706f742e636f6d2f2d51574b5172304d6e504c492f554a6b38527830724a2d492f414141414141414141484d2f4c4e372d7168574d384f342f73313630302f7472695f7061725f656368616e67652d312e676966/)](https://framabag.org/camo/e8802da8b18cc756c196020c67d637b5d10b7230/687474703a2f2f322e62702e626c6f6773706f742e636f6d2f2d51574b5172304d6e504c492f554a6b38527830724a2d492f414141414141414141484d2f4c4e372d7168574d384f342f73313630302f7472695f7061725f656368616e67652d312e676966/)

La première ligne indique la position initiale des éléments du tableau avant le démarrage de l'algorithme.  
Dans la première ligne de la première itération, l'algorithme compare le premier élément du tableau T (nombre 7) avec le deuxième (nombre 4). Les éléments comparés sont notés en gris. Dans ce cas, un échange est effectué entre ces deux éléments. On procède de la même façon (c'est à dire le premier élément avec les autres) jusqu'à la fin de la première itération.  
Lorsque l'on termine de parcourir le tableau la première fois (première boucle), on est sûr d'avoir placé le premier élément à la bonne place. On parcourt donc de nouveau le tableau pour placer le second élément, le troisième jusqu'au dernier.  

### Tri à Bulle (Bubble Sort)

Le principe de l'algorithme tri à Bulle (Bubble Sort) consiste ) à comparer successivement les éléments adjacents, et les permuter si le premier élément est supérieur au second. L'opération est relancée jusqu'à ce qu'il n'y a plus de permutation possible (tous les nombres sont triés).  
**Algorithme de tri à bulle**  
Algorithme Tri_Bulle  
Variables i, N, echange : entier  
          permut : booléen  
          T : Tableau\|N\] d'entiers  
Début  
       Répeter  
               permut ← faux  
               Pour i Allant de 1 à N-1 Faire  
                    Si T\[i\] \> T\[i+1\] alors  
                         //Permuter les deux éléments  
                         echange ← T\[i\]  
                         T\[i\] ← T\[i+1\]  
                         T\[i+1\] ← echange  
                         permut ← vrai  
                    FinSi  
                FinPour  
      Jusqu'à permut = faux  
Fin  
**Description**  
L'algorithme contient deux boucles imbriquées. La boucle interne (la boucle ***Pour***) permet de comparer les éléments adjacents du tableau puis les échanger s'ils sont désordonnés. La boucle externe, quant à elle, entraîne la boucle interne à se répéter jusqu'à ce qu'il n'a plus aucune permutation à effectuer (variable permut = ***Faux***). Les éléments les plus grands remontent ainsi, peu à peu vers les dernières place, ce qui explique la dénomination de tri à bulle.  
Le tableau suivant montre le fonctionnement de cet algorithme.

[![tri_bulle-1.gif](https://framabag.org/camo/e37c119ee54ac7b22e6c5d12bbea22cb08da76b7/687474703a2f2f342e62702e626c6f6773706f742e636f6d2f2d45376459646a37487345382f554a6c486c5645524f4d492f41414141414141414148632f44303662394639337254592f73313630302f7472695f62756c6c652d312e676966/)](https://framabag.org/camo/e37c119ee54ac7b22e6c5d12bbea22cb08da76b7/687474703a2f2f342e62702e626c6f6773706f742e636f6d2f2d45376459646a37487345382f554a6c486c5645524f4d492f41414141414141414148632f44303662394639337254592f73313630302f7472695f62756c6c652d312e676966/)

La première ligne indique la position initiale des éléments du tableau T avant le démarrage de l'algorithme. Chaque ligne indique le contenu du tableau T après chaque itération de la boucle.  
**Algorithme de tri à bulle amélioré**  
Algorithme Tri_bull_améloiré  
Variables i, x, N, echange : entier  
          Permut : booléen  
          T : Tableau\[N\] d'entiers  
Début  
       x ← N  
       Répéter  
       x ← x-1  
       permut ← faux  
       Pour i Allant de 1 à x faire  
               Si T\[i\] \> T\[i+1\] Alors  
                   //Permuter les deux éléments  
                   echange ← T\[i\]  
                   T\[i\] ← T\[i+1\]  
                   T\[i+1\] ← echange  
                   permut ← vrai  
                   x ← i  
                FinSi  
        FinPour  
      Jusqu'à permut = faux  
Fin  
Cet algorithme consiste à réduire à chaque fois l'intervalle de tri. C'est à dire qu'au début on parcourt tout le tableau, on déplace l'élément le plus grand vers la droite. Après le premier passage, le plus grand élément est assuré d'être à la fin du tableau, après le seconde passage, le deuxième plus grand élément est en position, et ainsi de suite. C'est pourquoi la limite supérieure dans la boucle interne doit être diminué avec chaque passage.

**Remarque** :  
Le principe du tri à bulles bidirectionnel est de parcourir la liste à trier dans un sens puis dans l'autre donc en alternant le sens de passage à chaque tour. Cette technique augmente légèrement la rapidité de l'algorithme.  

### Tri par insertion

Le tri par insertion est l'un des plus naturels : c'est le tri qu'on utilise intuitivement lorsqu'on souhaite trier une liste d'objets manuellement, par exemple des dossiers, des cartes à jouer etc. On prend un dossier et on le met à sa place parmi les dossiers déjà triés. Puis on recommence avec le dossier suivant.  
Le principe de cet algorithme est de considérer que le tableau est divisé en deux parties de tailles variables; une dans laquelle les données sont triées et l'autre contenant les données à trier. Au début de l'algorithme la partie non triée contient les autres éléments (le reste du tableau).  
on prend un à un les éléments de la partie non triée du tableau et on l’insère au bon endroit dans la partie triée du tableau en déplaçant tous les éléments qui le précède. Dés que l'élément à insérer est plus grand qu'un des éléments de la partie triée du tableau, il n'y a plus de déplacement, et l'élément est inséré dans la case laissé vacante par les éléments qui ont été déplacé.

**Algorithme de tri par insertion**  
Algorithme Tri_insertion  
Variables i, j, N, echange : entier  
          T : Tableau\[N\] de entiers  
Début  
        Pour i Allant de 2 à N faire  
            echange  ← T\[i\]  
            j ← i - 1  
            TantQue (j \>= 1 et echange \< T\[j\]) Faire  
                  T\[j + 1\] ← T\[j\]  
                   j ← j -1  
            FinTantQue  
            T\[j+1\] ← echange  
         FinPour  
Fin  
**Description**  
Le tableau suivant montre le fonctionnement de cet algorithme.

[![tri_rapide-1.gif](https://framabag.org/camo/78313e15d46dfda4a004ccae8792f92a11574c20/687474703a2f2f332e62702e626c6f6773706f742e636f6d2f2d6f54554172434344444c552f554a6d52303131796779492f41414141414141414148732f7956627550453677642d512f73313630302f7472695f7261706964652d312e676966/)](https://framabag.org/camo/78313e15d46dfda4a004ccae8792f92a11574c20/687474703a2f2f332e62702e626c6f6773706f742e636f6d2f2d6f54554172434344444c552f554a6d52303131796779492f41414141414141414148732f7956627550453677642d512f73313630302f7472695f7261706964652d312e676966/)

Chaque ligne indique le contenu du tableau T après chaque itération de la boucle ***Pour***, et la valeur conservée par la variable ***echange***.  
La première ligne indique la position initiale des éléments du tableau T avant le démarrage de l'algorithme. La partie triée (note en gris) contient une case, les cases restants ne sont pas triées (partie non triée).  
Dans le première itération (i = 2), le nombre 4 a été inséré au début du tableau. Cela nécessite le déplacement du nombre qui le précède (7). On procède de la même façon jusqu'à la fin du tableau.  
Cet algorithme est utile lorsque l'ensemble des éléments n'est pas disponible immédiatement. Imaginons par exemple une application interactive où l’utilisateur fournit un élément à la fois et doit maintenir un ensemble trié de ces éléments.  

### Tri rapide

Le tri rapide (en anglais QuickSort) est une méthode de tri inventée par C. Hoare basée sur la méthode conception "diviser pour régner". Il n'est pas le plus rapide dans tous les cas, mais il a la particularité d'être relativement rapide dans la plupart des situations.  
Le principe de cet algorithme consiste à choisir un élément T\[i\] du tableau, appelé ***Pivot*** qui va servir à partitionner ce tableau en deux parties. Toutes les valeurs d'une partie seront inférieurs eu ***Pivot***, les autres supérieurs. Ensuite, de façon ***récursive***, l'algorithme va recommencer le tri dans les deux sous tableaux ainsi obtenus.  
Le schéma suivant illustre le principe du tri rapide. Nous choisissons ici comme Pivot l'élément du tableau dont l'indice est le plus petit.

[![tri_rapide-2.gif](https://framabag.org/camo/11d3fe13f3ff79919ff86187ca5c30148fd69766/687474703a2f2f342e62702e626c6f6773706f742e636f6d2f2d57446f634554355f2d6d672f554a6d577947776b4238492f41414141414141414149412f755a454a466563343077382f733332302f7472695f7261706964652d322e676966/)](http://4.bp.blogspot.com/-WDocET5_-mg/UJmWyGwkB8I/AAAAAAAAAIA/uZEJFec40w8/s1600/tri_rapide-2.gif)

**Algorithme de tri rapide**  
Algorithme TriRapide  
Variables T : Tableau \[N\] de entiers  
  
//Fonction Partition (voir la description ci-dessous)  
Fonction Partition (T : tableau d'entiers, D: entier, F : entier) : entier  
Variables Inf, Sup, Pivot, echange : entier  
Début  
       Inf ← D + 1  
       Sup ← F  
       Pivot ← T\[D\]  
       TantQue Inf \<= Sup Faire  
             //parcourt le tableau de gauche à droite jusqu'à rencontrer  
             //un élément supérieur au pivot  
             TantQue T\[Inf\] \<= Pivot et Inf \<= F Faire  
                    Inf ← Inf + 1  
             FinTantQue  
             //parcourt le tableau de droite à gauche jusqu'à rencontrer  
             //un élément inférieur au pivot  
             TantQue T\[Sup\] \> Pivot et Sup \> D Faire  
                    Sup ← Sup - 1  
             FinTantQue  
             // Permuter ces deux éléments  
             Si Inf \< Sup Alors  
                   echange ← T\[Inf\]  
                   T\[Inf\] ← T\[Sup\]  
                   T\[Sup\] ← echange  
                   Inf ← Inf + 1  
                   Sup ← Sup -1  
             FinSi  
       FinTantQue  
       echange ← T\[D\]  
       T\[D\] ← T\[Sup\]  
       T\[Sup\] ← echange  
       retourne (Sup)  
FinFonction  
  
//Procédure Tri  
Procédure Tri(T : tableau d'entiers, D : entier, F : entier)  
Variable Pos : entier  
Début  
        Si D \< F Alors  
                Pos ← Partition(T, D, F)  
                //trie le sous tableau à gauche  
                Tri(T, D, Pos - 1)  
                //Trie le sous tableau à droite  
                Tri(T, Pos + 1, F)  
        FinSi  
FinProc  
  
//Algorithme principal (partie principale)  
Début  
        //Appel de la procédure  
        Tri(T, 1, N)  
Fin  
**Description**  
L'algorithme ci-dessus contient une fonction et une procédure qui prennent en entrée un tableau d'entiers et deux entiers qui sont des bornes entre lesquelles il faut trier les valeurs. L'exécution de cet algorithme commence par l'exécution de l'algorithme principal qui fait appelle à la procédure ***Tri***. La fonction ***Partition*** sert à partitionner le tableau en deux parties et à mettre le ***Pivot*** à sa place définitif. Elle retourne en résultat la position finale du ***Pivot***. Le tableau ci-dessous montre une étape de partitionnement du tableau.  

[![tri_rapide-3.gif](https://framabag.org/camo/8fa719f074a33f3cd4c89b4f9d3402460ec59471/687474703a2f2f312e62702e626c6f6773706f742e636f6d2f2d45754b646441766a334e6f2f554a6d6758465971376d492f41414141414141414149512f4167544a4450586d58726f2f73313630302f7472695f7261706964652d332e676966/)](https://framabag.org/camo/8fa719f074a33f3cd4c89b4f9d3402460ec59471/687474703a2f2f312e62702e626c6f6773706f742e636f6d2f2d45754b646441766a334e6f2f554a6d6758465971376d492f41414141414141414149512f4167544a4450586d58726f2f73313630302f7472695f7261706964652d332e676966/)

Chaque ligne représente une itération de la boucle ***TantQue*** du partitionnement du tableau. Dans cette boucle les indices ***inf*** et ***sup*** sont respectivement incrémentés et décrémentés tant qu'ils sont inférieurs (supérieurs) au ***Pivot***. Ensuite la boucle effectue un échange entre deux éléments du tableau. Les cellules en gris représentent le ***Pivot*** et les valeurs en gras sont celles qui vont être permutées.  
La procédure ***Tri*** est constituée de l'appel à la fonction ***Partition*** et de l'appel récursif à la procédure de tri dans les deux portions du tableau.  
Le tableau ci-dessous illustre le fonctionnement de cet algorithme.

[![tri_rapide-4.gif](https://framabag.org/camo/24e209288a58561cb21c48e2827eddc66d49d034/687474703a2f2f332e62702e626c6f6773706f742e636f6d2f2d6147344a2d4f4f4c4678492f554a6d6b31337247365f492f41414141414141414149672f5562516132756a613745672f73313630302f7472695f7261706964652d342e676966/)](https://framabag.org/camo/24e209288a58561cb21c48e2827eddc66d49d034/687474703a2f2f332e62702e626c6f6773706f742e636f6d2f2d6147344a2d4f4f4c4678492f554a6d6b31337247365f492f41414141414141414149672f5562516132756a613745672f73313630302f7472695f7261706964652d342e676966/)

## Les algorithme de recherche

### Recherche séquentielle

Le principe de l'algorithme de recherche séquentielle consiste à parcourir un tableau d'éléments dans l'ordre de ses indices jusqu'à ce qu'un élément recherché soit trouvé ou bien que la fin du tableau soit atteinte et le rang (indice) de l'élément est alors retourné.

**Algorithme de recherche séquentielle.**  
Fonction RechSéq(T : Tableau d'entiers, N : entier, ValRech : entier) : entier  
Variable i : entier  
Début  
         Pour i Allant de 1 à N Faire  
                 Si T\[i\] = ValRech Alors  
                      Retourner i  
                 FinSi  
        FinPour  
       Retourner -1  
FinFonction  
**Description**  
L'algorithme ci-dessus est une fonction qui prend en entrée, un tableau T d'entiers non triés de N éléments et un entier ***ValRech*** qui est la valeur recherché.  
La boucle ***Pour*** consiste à parcourir le tableau en comparant la valeur recherchée avec chaque élément du tableau.  
Si la valeur est trouvée, l'instruction ***Retourner i*** interrompt la fonction. Dans ce cas la fonction renvoie la valeur de ***i***, c'est à dire l'indice de l'élément recherché.  
Lorsque la valeur recherchée n'est pas trouvée dans le tableau, la fonction renvoie ***-1***.  

### Recherche dichotomique

L'algorithme de recherche dichotomique est un algorithme efficace et rapide pour la recherche d'un élément dans un tableau trié.  
Le principe de cet algorithme consiste à diviser le tableau en deux parties et à comparer la valeur recherchée avec l'élément situé au milieu du tableau (l'élément médian).  
Si la valeur recherchée correspond à l'élément médian, alors l'algorithme s'arrête et renvoie l'indice de cet élément. Sinon l'algorithme va répéter la recherche uniquement dans la partie qui peut contenir la valeur recherchée.

**Algorithme de recherche dichotomique**  
Fonction RechDich( T: tableau d'entiers, N : entier, ValRech : entier) : entier  
Variables D, F, M : entier  
D ← 1  
F ← N  
Début  
            TantQue D \<= F Faire  
                //Ent : c'est la fonction partie entière  
                M ← Ent ((D + F) / 2)  
                Si T\[M\] = ValRech Alors  
                      Retourner M  
                Sinon  
                    Si T\[M\] \< ValRech Alors  
                          D ← M + 1  
                          Si T\[D\] = ValRech Alors  
                                Retourner D  
                          FinSi  
                     Sinon  
                          F ← M - 1  
                          Si T\[F\] = ValRech Alors  
                                Retourner F  
                          FinSi  
                     FinSi  
                 FinSi  
           FinTantQue  
Retourner -1  
FinFonction

**Description** :  
L'algorithme ci-dessus est une fonction qui prend en entrée, un tableau T d'entiers trié, la taille de ce tableau N et un entier ***ValRech*** qui est la valeur recherchée.  
Les variables D et F correspondent aux indices respectivement début et fin de l'intervalle de recherche dans le tableau. M c'est l'indice médian de l'intervalle de recherche.  
Le tableau ci-dessous montre le fonctionnement de cet algorithme. La valeur recherchée est 35.

[![recherche_dichotomique-1.gif](https://framabag.org/camo/f2d6e9d675c89726f1bcb469f0b0487017d4ccb7/687474703a2f2f312e62702e626c6f6773706f742e636f6d2f2d6a42694346354f636f56512f554a6d752d4251305763492f41414141414141414149302f62654f6b77624157466d672f733634302f7265636865726368655f646963686f746f6d697175652d312e676966/)](http://1.bp.blogspot.com/-jBiCF5OcoVQ/UJmu-BQ0WcI/AAAAAAAAAI0/beOkwbAWFmg/s1600/recherche_dichotomique-1.gif)

Chaque ligne indique l'intervalle de recherche dans le tableaux à chaque itération de la boucle ***TantQue***. La cellule grise représente l'élément médian de l'intervalle de recherche.  
La première ligne indique la position initiale avant le démarrage de l'algorithme. Dans la ligne suivante, l'algorithme compare le nombre 15 qu'est l'élément médian à la valeur 35 (15 \< 35). Dans ce cas l'algorithme continue la recherche entre les indices M +1 et F.  
Lors de l'itération suivante la valeur recherchée a été trouvée, la fonction s'interrompt et renvoie l'indice de cet élément.  
Cette fonction dispose de quatre sorties possibles : trois à l'intérieur de la boucle, si la valeur est trouvée et une à la fin si elle n'est pas trouvée. Par convention la valeur -1 est retournée si la valeur n'est pas trouvée.

**Remarque** :  
Pour utiliser la recherche dichotomique, il faut tout d'abord trier le tableau en utilisant l'un des algorithmes de tri.

------------------------------------------------------------------------

Télécharger le cours :

[![iconePDF.gif](https://framabag.org/camo/e6c205e9a7538584b91b01839fd307f13a661805/687474703a2f2f332e62702e626c6f6773706f742e636f6d2f2d5f4f714a795f753664456f2f554c76486b2d74362d70492f4141414141414141414b452f625030444a7372665079492f73313630302f69636f6e655044462e676966/)](http://adf.ly/FOtEQ)

  

[![AbonnezVousUp.png](https://framabag.org/camo/ec41b0675a40e95abac7a085f9af7f62c259b04b/687474703a2f2f342e62702e626c6f6773706f742e636f6d2f2d2d583766536969553066302f5549377774353578766e492f41414141414141414144632f583332676c4c7571656b4d2f73313630302f41626f6e6e657a566f757355702e706e67/)](http://eepurl.com/q9s0X)

Pour vous envoyer ce cours sur votre boite
