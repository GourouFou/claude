---
title: "C program to convert string to integer without using atoi function"
url: "http://www.programmingsimplified.com/c/source-code/c-program-convert-string-to-integer-without-using-atoi-function"
domain: "www.programmingsimplified.com"
created_at: "2017-05-23T02:17:52+0200"
updated_at: "2017-05-23T02:17:54+0200"
language: ""
reading_time: 1
wallabag_id: 664410
status: unread
tags: []
---

# C program to convert string to integer without using atoi function

Source : [www.programmingsimplified.com](http://www.programmingsimplified.com/c/source-code/c-program-convert-string-to-integer-without-using-atoi-function)

C program to convert string to integer: It is frequently required to convert a string to an integer in applications. String should consists of digits only and an optional '-' (minus) sign at beginning for integers. For string containing other characters we can stop conversion as soon as a non digit character is encountered but in our program we will handle ideal case when only valid characters are present in string. Library function atoi can be used to convert string to an integer but we will create our own function.

## C programming code

``` c
// C program to convert string to integer without using atoi function
#include <stdio.h>
 
int toString(char []);
 
int main()
{
  char a[100];
  int n;
 
  printf("Input a valid string to convert to integer\n");
  scanf("%s", a);
 
  n = toString(a);
 
  printf("String  = %s\nInteger = %d\n", a, n);
 
  return 0;
}
 
int toString(char a[]) {
  int c, sign, offset, n;
 
  if (a[0] == '-') {  // Handle negative integers
    sign = -1;
  }
 
  if (sign == -1) {  // Set starting position to convert
    offset = 1;
  }
  else {
    offset = 0;
  }
 
  n = 0;
 
  for (c = offset; a[c] != '\0'; c++) {
    n = n * 10 + a[c] - '0';
  }
 
  if (sign == -1) {
    n = -n;
  }
 
  return n;
}
```

Similarly you can convert string to long.

Output of program:  
![C program to convert string to integer](https://framabag.org/camo/afc8e47acbcd1a520510f5bf65012527f9deb3e0/687474703a2f2f7777772e70726f6772616d6d696e6773696d706c69666965642e636f6d2f696d616765732f632f737472696e672d746f2d696e74656765722d632d70726f6772616d/)
