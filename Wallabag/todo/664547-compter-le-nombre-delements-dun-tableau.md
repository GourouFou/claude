---
title: "Compter le nombre d'éléments d'un tableau"
url: "http://www.idreammicro.com/post/items-in-array"
domain: "www.idreammicro.com"
created_at: "2017-05-23T02:18:25+0200"
updated_at: "2017-05-23T02:18:25+0200"
language: ""
reading_time: 1
wallabag_id: 664547
status: unread
tags: []
---

# Compter le nombre d'éléments d'un tableau

Source : [www.idreammicro.com](http://www.idreammicro.com/post/items-in-array)

``` brush:
/**************************************************************************//**
 * \def     ITEMS_IN_ARRAY
 * \brief   Get number of items in array.
 ******************************************************************************/
#define ITEMS_IN_ARRAY(array)   (sizeof(array) / sizeof(*array))
```

En programmation, la nécessité de compter le nombre d'éléments que contient un tableau est récurrente. Certains langages tels que le Java ou le C# l'indiquent via des fonctions ou des propriétés, mais pas le C.

Cet article propose un moyen simple d'y parvenir, en l'occurrence une macro prenant en paramètre le tableau à mesurer.

## Principe

La méthode retenue repose essentiellement sur l'utilisation de l'opérateur [*sizeof*](http://en.wikipedia.org/wiki/Sizeof).

Pour déterminer le nombre d'éléments d'un tableau, il faut :

- déterminer la taille du tableau ;
- déterminer la taille d'un élément ;
- diviser la taille du tableau par la taille d'un élément.

On détermine la taille du tableau :

``` brush:
sizeof(array)
```

On détermine la taille d'un élément :

``` brush:
sizeof(*array)
```

On peut donc faire le rapport et écrire la macro *ITEMS_IN_ARRAY* :

``` brush:
/**************************************************************************//**
 * \def     ITEMS_IN_ARRAY
 * \brief   Get number of items in array.
 ******************************************************************************/
#define ITEMS_IN_ARRAY(array)   (sizeof(array) / sizeof(*array))
```

## Mise en œuvre

La macro *ITEMS_IN_ARRAY* est simple d'utilisation. Il suffit de lui passer en paramètre le tableau dont on souhaite connaître le nombre d'éléments qu'il contient :

``` brush:
#include <stdint.h>
#include <stdio.h>

/**************************************************************************//**
 * \def     ITEMS_IN_ARRAY
 * \brief   Get number of items in array.
 ******************************************************************************/
#define ITEMS_IN_ARRAY(array)   (sizeof(array) / sizeof(*array))

static char array[] = { 'H', 'e', 'l', 'l', 'o', ' ', 'w', 'o', 'r', 'l', 'd', '!' };

int main(void)
{
    for (int i = 0; i 
```

## Conclusion

Cette macro est à conserver précieusement dans un fichier d'entête. On la retrouvera à de nombreuses reprises dans les développements [iDreamMicro](http://www.idreammicro.com).

Elle est d'ailleurs d'ores et déjà disponible sur le dépôt [idreammicro-avr](http://idreammicro.com/websvn/wsvn/idreammicro-avr/trunk/libraries/useful/miscellaneous.h).

**Enfin, il est important de souligner que cette macro ne fonctionne qu'avec un tableau, un pointeur n'offrant pas la visibilité nécessaire.**
