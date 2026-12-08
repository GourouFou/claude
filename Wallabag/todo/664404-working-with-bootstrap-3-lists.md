---
title: "Working with Bootstrap 3 Lists"
url: "http://www.tutorialrepublic.com/twitter-bootstrap-tutorial/bootstrap-lists.php"
domain: "www.tutorialrepublic.com"
created_at: "2017-05-23T02:17:52+0200"
updated_at: "2017-05-23T02:17:52+0200"
language: ""
reading_time: 2
wallabag_id: 664404
status: unread
tags: []
---

# Working with Bootstrap 3 Lists

Source : [www.tutorialrepublic.com](http://www.tutorialrepublic.com/twitter-bootstrap-tutorial/bootstrap-lists.php)

[](http://www.tutorialrepublic.com/twitter-bootstrap-tutorial/bootstrap-tables.php "Go to Previous Page") [](http://www.tutorialrepublic.com/twitter-bootstrap-tutorial/bootstrap-list-groups.php "Go to Next Page")

In this tutorial you will learn how to style HTML lists with Bootstrap.

## Creating Lists With Bootstrap

You can define the three different types of lists:

- **Unordered lists** — A list of items in which the order does not explicitly matter. The list items in unordered lists are marked with bullets.
- **Ordered lists** — A list of items in which the order does explicitly matter. The list items in ordered lists are marked with numbers.
- **Definition list** — A list of terms with their associated descriptions.

See the tutorial on [HTML Lists](http://www.tutorialrepublic.com/html-tutorial/html-lists.php), to learn more about different lists types.

------------------------------------------------------------------------

## Unstyled Ordered and Unordered Lists

Sometimes you might need to remove the default styling form the list items. You can do this by simply applying the class `.list-unstyled` to the respective `<ul>` or `<ol>` elements.

— The output of the above example will look something like this:

[![Bootstrap Unstyled List](https://framabag.org/camo/f149833daee7d2eeba83984816b18605b630bc84/687474703a2f2f7777772e7475746f7269616c72657075626c69632e636f6d2f6c69622f696d616765732f626f6f7473747261702f747769747465722d626f6f7473747261702d756e7374796c65642d6c6973742e706e67/)](http://www.tutorialrepublic.com/codelab.php?topic=bootstrap&file=unstyled-list)

**Note:**The `.list-unstyled` class removes the default [`list-style`](http://www.tutorialrepublic.com/css-reference/css-list-style-property.php) and left [`padding`](http://www.tutorialrepublic.com/css-reference/css-padding-property.php) only from the list items which are immediate children of the `<ul>` or `<ol>` element.

------------------------------------------------------------------------

## Placing Ordered and Unordered List Items Inline

If you want to create a horizontal menu using ordered or unordered list you need to place all list items in a single line i.e. side by side. You can do this by simply applying the Bootstrap's class `.list-inline` to the respective `<ul>` or `<ol>` elements. The `.list-inline` class also adds some left and right padding (`5px` by default) to the all list items.

- <ul class="list-inline">

-     <li>Home</li>

-     <li>Products</li>

-     <li>About Us</li>

-     <li>Contact</li>

- </ul>

— The output of the above example will look something like this:

[![Bootstrap Inline List](https://framabag.org/camo/7953b04508d78079519b5179492057ed461977a0/687474703a2f2f7777772e7475746f7269616c72657075626c69632e636f6d2f6c69622f696d616765732f626f6f7473747261702f747769747465722d626f6f7473747261702d696e6c696e652d6c6973742e6a7067/)](http://www.tutorialrepublic.com/codelab.php?topic=bootstrap&file=inline-list)

------------------------------------------------------------------------

## Creating Horizontal Definition Lists

The terms and descriptions in definition lists can also be placed side-by-side using the Bootstrap's class `.dl-horizontal`. The terms in horizontal definition lists will be truncated if is too long to fit in the left column (`160px` by default), however in narrower viewports they will change to the default stacked layout.

- <dl class="dl-horizontal">

-     <dt>User Agent</dt>

-     <dd>An HTML user agent is any device that interprets HTML documents.</dd>

-     <dt>Client-side Scripting</dt>

-     <dd>Client-side scripting generally refers to the category of computer programs on the web that are executed client-side i.e. by the user's web browser.</dd>

-     <dt>Document Tree</dt>

-     <dd>The tree of elements encoded in the source document.</dd>

- </dl>

— The output of the above example will look something like this:

[![Bootstrap Horizontal Definition List](https://framabag.org/camo/6088bed9957e38699e799494f39c742eb2dc22e1/687474703a2f2f7777772e7475746f7269616c72657075626c69632e636f6d2f6c69622f696d616765732f626f6f7473747261702f747769747465722d626f6f7473747261702d686f72697a6f6e74616c2d646566696e69746f696e2d6c6973742e706e67/)](http://www.tutorialrepublic.com/codelab.php?topic=bootstrap&file=horizontal-definitoin-list)

**Note:**The terms clipped in horizontal definition lists will be indicated by an ellipsis (…) using the [`text-overflow`](http://www.tutorialrepublic.com/css-reference/css-text-overflow-property.php) CSS property.

In the next chapter you will learn how to create even more flexible and complex list of elements using the [Bootstrap list group](http://www.tutorialrepublic.com/twitter-bootstrap-tutorial/bootstrap-list-groups.php) component.
