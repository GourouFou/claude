---
title: "CRUD with PHP MVC, PDO, JSON and Twitter Bootstrap"
url: "http://foysalmamun.wordpress.com/2013/04/29/crud-with-php-mvc-pdo-json-and-twitter-bootstrap/"
domain: "foysalmamun.wordpress.com"
created_at: "2017-05-23T02:17:41+0200"
updated_at: "2017-05-23T02:17:41+0200"
language: ""
reading_time: 13
wallabag_id: 664346
status: unread
tags: []
---

# CRUD with PHP MVC, PDO, JSON and Twitter Bootstrap

Source : [foysalmamun.wordpress.com](http://foysalmamun.wordpress.com/2013/04/29/crud-with-php-mvc-pdo-json-and-twitter-bootstrap/)

We will create a CRUD application by using MVC design pattern,  PDO extension, Jquery and Twitter Bootstrap.  
We will use JSON as data-interchange format for HTTP request and response.

To learn about::  
MVC Design Pattern -\> [link1](http://www.w3programmers.com/introduction-to-php-design-patterns/ "MVC, PDO, JSON, Bootstrap"), [link2](http://www.w3programmers.com/crud-with-php-oop-and-mvc-design-pattern/ "MVC, PDO, JSON, Bootstrap")  
PDO -\> [link1](http://www.w3programmers.com/php-data-object-pdo-basic/ "MVC, PDO, JSON, Bootstrap"), [link2](http://www.w3programmers.com/crud-with-pdo-oop-php/ "MVC, PDO, JSON, Bootstrap")  
JSON -\> [link](http://www.w3programmers.com/introduction-to-json-with-php/ "MVC, PDO, JSON, Bootstrap")  
Twitter Bootstrap -\> [link](http://twitter.github.com/bootstrap/ "MVC, PDO, JSON, Bootstrap")

Before start coding you can take a look on the demo:: [Demo](http://json-crud.pagodabox.com/ "MVC, PDO, JSON, Bootstrap")

First of all we create a table and populate it, use below script::

``` brush:
CREATE TABLE IF NOT EXISTS `users` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `name` varchar(50) CHARACTER SET latin1 NOT NULL,
  `email` varchar(150) CHARACTER SET latin1 NOT NULL,
  `mobile` varchar(20) CHARACTER SET latin1 NOT NULL,
  `address` varchar(255) CHARACTER SET latin1 NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=MyISAM  DEFAULT CHARSET=utf8 AUTO_INCREMENT=56 ;

INSERT INTO `users` (`id`, `name`, `email`, `mobile`, `address`) VALUES
(1, 'Al-Amin Khan', 'al@min.com', '6546464', 'Dhaka,Bangladesh'),
(2, 'Sahed Bhuiyan', 's@hed.com', '987979', 'Khulna, Bangladesh'),
(3, 'Mamun', 'm@mun.com', '1234', 'Dhaka, Bangladesh'),
(9, 'foysal', 'foysal@yahoo.com', '1234556', 'Dhaka, Bangladesh.');
```

Directory Structure::  
We have only two parent directory “models” and “ui”. So create these two directory in your app location.  
Download Twitter Bootstrap from “[Bootstrap](http://twitter.github.com/bootstrap/ "MVC, PDO, JSON, Bootstrap")“. and put it just under “ui” directory.

Now we will create all our views related files. So create “index.php” in app directory and put below code::

``` brush:
<?php include("ui/header.htm"); ?>
<?php include("ui/nav.htm"); ?>
<div id="content"></div>
<?php include("ui/deleteconfirmmodal.htm"); ?>
<?php include("ui/footer.htm"); ?>
```

In this “index.php” file we included all our static content as files. We will load our dynamic content in “content” div.  
Next in “ui” directory create four new files “header.htm”, “footer.htm”, “nav.htm” and “deleteconfirmmodal.htm” which we already included in “index.php”. Now put content of each file from below::

header.htm

``` brush:
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
    <head>
                <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
                <title>JSON CRUD</title>
                <meta name="viewport" content="width=device-width, initial-scale=1.0">
                <!-- Bootstrap -->
                <link href="ui/css/bootstrap.min.css" rel="stylesheet" media="screen">
                <link href="ui/css/crud.css" rel="stylesheet" media="screen">
    </head>

    <body>
                <div class="container">

                        <div class="jumbotron">
                                <h1>JSON CRUD</h1>
                        </div>
```

footer.htm

``` brush:
        </div>

        <script src="http://code.jquery.com/jquery.js"></script>
        <script src="ui/js/bootstrap.min.js"></script>
        <script src="ui/js/custom.js"></script>
    </body>
</html>
```

You can see in footer we are including “jquery” from online, if you dont have internet at your working machine then collect the latest “jquery” and load it from your local in this footer section.

nav.htm

``` brush:
<div class="navbar">
    <div class="navbar-inner">    
        <ul class="nav">
            <li><a href="javascript:void(0);" id="user_list"><i class="icon-th icon-black"></i> Read</a></li>
            <li><a href="javascript:void(0);" id="create_user_form"><i class="icon-plus-sign icon-black"></i> Create</a></li>           
        </ul>
    </div>
</div>

<div id="indicator" style="display: none; text-align: center;" class="loading_img">
    <img src="ui/img/indicator.gif"/>
</div>
```

deleteconfirmmodal.htm

``` brush:
<div id="delete_confirm_modal" class="modal hide fade" tabindex="-1" role="dialog" aria-labelledby="myModalLabel" aria-hidden="true">
    <div class="modal-header">          
        <h3 id="myModalLabel">Delete User</h3>
    </div>
        
    <div class="modal-body">
        <p>Are you sure to delete this user?</p>
    </div>
    <div class="modal-footer">
        <input type="hidden" id="user_id" value="" />
        <button class="btn" data-dismiss="modal" aria-hidden="true">No</button>
        <button class="btn btn-primary delete">Yes</button>
    </div>
</div>
```

You will need one css file and one image, you will get it “ui -\> css -\> crud.css” and “ui -\> img -\> indicator.gif” from downloaded package of this example, and put this files in proper directory.

Create a controller “Controller.php” in app location. and put below code in it::

``` brush:
<?php
function __autoload($className){
    include_once('models/$className.php');
}

$users=new User('your_host','your_user','your_password','your_database');

if(!isset($_POST'action'])) {
    print json_encode(0);
    return;
}

switch($_POST['action']) {
}

exit();
```

Create “User.php” in “models” directory, this is our user model class. put below code in it::

``` brush:
<?php

class User {

    private $dbh;

    public function __construct($host,$user,$pass,$db)  {
        $this->dbh = new PDO("mysql:host=".$host.";dbname=".$db,$user,$pass);
    }
}
```

For our custom javascript create a “custom.js” file in “ui -\> js” directory. and put below code::

``` brush:
$(function() {
});
```

At this point if you access your this application you will get a page like below::  
[![MVC, PDO, JSON, Bootstrap](https://foysalmamun.files.wordpress.com/2013/03/first.png?w=300&h=75)](https://foysalmamun.files.wordpress.com/2013/03/first.png)

Now we will functionality one by one.  
First of all we will add “Read” functionality. On “Read” button click we will display all user list from database in our “content” div by Ajax call.

So add a line in “custom.js” file’s “\$(function()” block like below::

``` brush:
$(function() {
    $(document).on("click", "a#user_list", function(){ getUserList(this); });
});
```

Here we are adding a click listener on “user_list” link click.  
After that block add below functions “getUserList” and “renderUserList”::

``` brush:
function getUserList(element) {

    $('#indicator').show();

    $.post('controller.php',
        {
            action: 'get_users'
        },
        function(data, textStatus) {
            renderUserList(data);
            $('#indicator').hide();
        },
        "json"
    );
}

function renderUserList(jsonData) {

    var table = '<table width="600" cellpadding="5" class="table table-hover table-bordered"><thead><tr><th scope="col">Name</th><th scope="col">Email</th><th scope="col">Mobile</th><th scope="col">Address</th><th scope="col"></th></tr></thead><tbody>';

    $.each( jsonData, function( index, user){
        table += '<tr>';
        table += '<td class="edit" field="name" user_id="'+user.id+'">'+user.name+'</td>';
        table += '<td class="edit" field="email" user_id="'+user.id+'">'+user.email+'</td>';
        table += '<td class="edit" field="mobile" user_id="'+user.id+'">'+user.mobile+'</td>';
        table += '<td class="edit" field="address" user_id="'+user.id+'">'+user.address+'</td>';
        table += '<td><a href="javascript:void(0);" user_id="'+user.id+'" class="delete_confirm btn btn-danger"><i class="icon-remove icon-white"></i></a></td>';
        table += '</tr>';
    });

    table += '</tbody></table>';

    $('div#content').html(table);
}
```

By above function “getUserList” we are sending a “get_users” POST request to collect all users as JSON data and with these JSON data function “renderUserList” is rendering user list in a table.

Open “Controller.php” and add below “case” block in “switch” ::

``` brush:
case 'get_users':
    print $users->getUsers();
break;
```

Now we have to add “getUsers” mathod to “User” model class. so open “User.php” file and add this below method::

``` brush:
public function getUsers(){
    $sth = $this->dbh->prepare("SELECT * FROM users");
    $sth->execute();
    return json_encode($sth->fetchAll());
}
```

Now if you click on “Read” button you can see a nice table with all users like below without whole page load::  
[![MVC, PDO, JSON, Bootstrap](https://foysalmamun.files.wordpress.com/2013/03/read.png?w=300&h=92)](https://foysalmamun.files.wordpress.com/2013/03/read.png)

To create functionality, open “custom.js” and add two new listeners to get create user FORM and save this new user. so modify your “\$(function()” block like below::

``` brush:
$(function() {
    $(document).on("click", "a#user_list", function(){ getUserList(this); });
    $(document).on("click", "a#create_user_form", function(){ getCreateForm(this); });
    $(document).on("click", "button#add_user", function(){ addUser(this); });
});
```

After this “\$(function()” block add these two functions from below::

``` brush:
function addUser(element) {

    $('#indicator').show();

    var User = new Object();
    User.name = $('input#name').val();
    User.email = $('input#email').val();
    User.mobile = $('input#mobile').val();
    User.address = $('textarea#address').val();

    var userJson = JSON.stringify(User);

    $.post('controller.php',
        {
            action: 'add_user',
            user: userJson
        },
        function(data, textStatus) {
            getUserList(element);
            $('#indicator').hide();
        },
        "json"
    );
}

function getCreateForm(element) {
    var form = '<div class="input-prepend">';
        form += '<span class="add-on"><i class="icon-user icon-black"></i> Name</span>';
        form += '<input type="text" id="name" name="name" value="" class="input-xlarge" />';
        form += '</div><br/><br/>';

        form += '<div class="input-prepend">';
        form += '<span class="add-on"><i class="icon-envelope icon-black"></i> Email</span>';
        form += '<input type="text" id="email" name="email" value="" class="input-xlarge" >';
        form += '</div><br/><br/>';

        form += '<div class="input-prepend">';
        form += '<span class="add-on"><i class="icon-headphones icon-black"></i> Mobile</span>';
        form += '<input type="text" id="mobile" name="mobile" value="" class="input-xlarge" />';
        form += '</div><br/><br/>';

        form += <div class="input-prepend">';
        form += '<span class="add-on add-on-area "><i class="icon-home icon-black"></i> Address</span>';
        form += '<textarea row="5" id="address" name="address" class="input-xlarge"></textarea>';
        form += '</div><br/><br/>';

        form += '<div class="control-group">';
        form += '<div class="">';
        form += '<button type="button" id="add_user" class="btn btn-primary"><i class="icon-ok icon-white"></i> Add User</buttonv';
        form += '</div>';
        form += '</div>';

        $('div#content').html(form);
}
```

By function “getCreateForm” we are rendering a FORM for create new user. and function “addUser” send a “add_user” POST request with all given data in create FORM as JSON.

Open “Controller.php” and add below “case” block in “switch” ::

``` brush:
case 'add_user':
    $user = new stdClass;
    $user = json_decode($_POST['user']);
    print $users->add($user);
break;
```

Here we are decoding “user” POST variable and passing this to “add” method of “User” class.

Now we have to add “add” mathod to “User” model class. so open “User.php” file and add this below method::

``` brush:
public function add($user){
    $sth = $this->dbh->prepare("INSERT INTO users(name, email, mobile, address) VALUES (?, ?, ?, ?)");
    $sth->execute(array($user->name, $user->email, $user>mobile, $user->address));
    return json_encode($this->dbh->lastInsertId());
}
```

Clicking on “Create” button you will get a nice looking FORM like below::  
[![MVC, PDO, JSON, Bootstrap](https://foysalmamun.files.wordpress.com/2013/03/create1.png?w=300&h=122)](https://foysalmamun.files.wordpress.com/2013/03/create1.png)

Fill up this FORM and click “Add User” button, all data will save and without page load you can see the updated user list.

Hope you already see a “red” button on user list table, it is for delete user which is in current row. So now we want to delete recently added user. Let implement the “Delete” functionality.

Open “custom.js” file and add another new two listener to it, so your “\$(function()” block will look like below::

``` brush:
$(function() {
    $(document).on("click", "a#user_list", function(){ getUserList(this); });
    $(document).on("click", "a#create_user_form", function(){ getCreateForm(this); });
    $(document).on("click", "button#add_user", function(){ addUser(this); });
    $(document).on("click", "a.delete_confirm", function(){ deleteConfirmation(this); });
    $(document).on("click", "button.delete", function(){ deleteUser(this); });
});
```

After this “\$(function()” block add these two functions from below::

``` brush:
function deleteConfirmation(element) {
    $("#delete_confirm_modal").modal("show");
    $("#delete_confirm_modal input#user_id").val($(element).attr('user_id'));
}

function deleteUser(element) {

    var User = new Object();
    User.id = $("#delete_confirm_modal input#user_id").val();

    var userJson = JSON.stringify(User);

    $.post('controller.php',
    {
        action: 'delete_user',
        user: userJson
    },
    function(data, textStatus) {
        getUserList(element);
        $("#delete_confirm_modal").modal("hide");
    },
    "json"
    );
}
```

Function “deleteConfirmation” will display a confirmation modal which will ask about delete user. and function “deleteUser” will delete user with given user id.

Open “Controller.php” and add below “case” block in “switch” ::

``` brush:
case 'delete_user':
    $user = new stdClass;
    $user = json_decode($_POST['user']);
    print $users->delete($user);
break;
```

Here we are decoding “user” POST variable and passing this to “delete” method of “User” class.

Now we have to add “delete” mathod to “User” model class. so open “User.php” file and add this below method::

``` brush:
public function delete($user){
    $sth = $this->dbh->prepare("DELETE FROM users WHERE id=?");
    $sth->execute(array($user->id));
    return json_encode(1);
}
```

Clicking on any “Red Cross” button it will display a nice modal to get confirmation from you like below::  
[![MVC, PDO, JSON, Bootstrap](https://foysalmamun.files.wordpress.com/2013/03/delete.png?w=300&h=100)](https://foysalmamun.files.wordpress.com/2013/03/delete.png)

If you click on “No” button then modal will disappear and no server action but if you click on “Yes” button then the user will delete and you can see your updated user list.

And at last the special thing “Edition”, why special? because we will implement a inline edition now. we only use jquery but no any additional js plugin for this easy and simple and few code. So open your “custom.js” and update like below::

``` brush:
$(function() {
    $(document).on("click", "a#user_list", function(){ getUserList(this); });
    $(document).on("click", "a#create_user_form", function(){ getCreateForm(this); });
    $(document).on("click", "button#add_user", function(){ addUser(this); });
    $(document).on("click", "a.delete_confirm", function(){ deleteConfirmation(this); });
    $(document).on("click", "button.delete", function(){ deleteUser(this); });
    $(document).on("dblclick", "td.edit", function(){ makeEditable(this); });
    $(document).on("blur", "input#editbox", function(){ removeEditable(this) });
});
```

You can see we added new two listener, one on double click and another one on blur. so when we double click on any data, a editable input box will appear and after necessary change when we move the focus from this input field then it will disappear and return to as before.

So after this block now add two new functions from below::

``` brush:
function removeEditable(element) {

    $('#indicator').show();

    var User = new Object();
    User.id = $('.current').attr('user_id');
    User.field = $('.current').attr('field');
    User.newvalue = $(element).val();

    var userJson = JSON.stringify(User);

    $.post('controller.php',
    {
        action: 'update_field_data',
        user: userJson
    },
    function(data, textStatus) {
        $('td.current').html($(element).val());
        $('.current').removeClass('current');
        $('#indicator').hide();
    },
    "json"
    );
}

function makeEditable(element) {
    $(element).html('<input id="editbox" size="'+  $(element).text().length +'" type="text" value="'+ $(element).text() +'">');
    $('#editbox').focus();
    $(element).addClass('current');
}
```

Open “Controller.php” and add below “case” block in “switch” ::

``` brush:
case 'update_field_data':
    $user = new stdClass;
    $user = json_decode($_POST['user']);
    print $users->updateValue($user);
break;
```

Now we have to add “updateValue” mathod to “User” model class. so open “User.php” file and add this below method::

``` brush:
public function updateValue($user){
    $sth = $this->dbh->prepare("UPDATE users SET ". $user->field ."=? WHERE id=?");
    $sth->execute(array($user->newvalue, $user->id));
    return json_encode(1);
}
```

Here “updateValue” method updating data of given field.

Now if you double click on any data you will get a input field to edit this data like below::  
[![MVC, PDO, JSON, Bootstrap](https://foysalmamun.files.wordpress.com/2013/03/update.png?w=300&h=76)](https://foysalmamun.files.wordpress.com/2013/03/update.png)

After change when this field get lost the focus then the new data will save and it will become like before as non editable.

So those are all for this article. Thanks.

[Download Source](https://github.com/foysal-mamun/json-crud.git "MVC, PDO, JSON, Bootstrap")

23.764730 90.358066

[](https://wordpress.com/about-these-ads/)
