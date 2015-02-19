Requirements
------------

You need [Node.js](http://nodejs.org/download/) and [MongoDB](http://www.mongodb.org/downloads) installed and running.

We use [Grunt](http://gruntjs.com/) as our task runner. Get the CLI (command line interface).

```bash
$ npm install grunt-cli -g
```

Installation
------------

```bash
$ git clone git@github.com/konforti/people.git
$ cd people
$ npm install
$ bower install
$ mv ./config.example.js ./config.js #set credentials
$ grunt
```
You need a few records in the database to start using the user system.
Run these commands on mongo.  __Obviously you should use your email address.__

Initial Setup
------------
```bash
$ mongo
> use people; #your mongo db name
> db.roles.insert({ _id: 'root', name: 'Root' });
> db.users.save({ username: 'admin', isActive: 'yes', email: 'admin@email.com', roles: ['root'] });
```

* Checkout: [http://localhost:3000](http://localhost:3000)
* Reset your password to set a password (be sure the email you entered is right)

People.js
------------
Set people.js on your website clien side.
* Load the people.js script, add the script tag just before the body close tag.
* Include a div element with 'people-dash' ID, where you want the register/login/user-block to appear.
* You can load the people.css file for basic styling to the block.

It can be look something like this:
```html
<!DOCTYPE html>
<html>
<head>
  <link rel="stylesheet" type="text/css" href="http://localhost/people/embed/people.css">
</head>
<body>
  <div id='ppl-login'></div>
  <div id='ppl-user'></div>
  <div id='ppl-profile'></div>
  <script>
    var options = { // Defaults.
    url: 'http://localhost:3000',
    loginID: 'ppl-login',
    profileID: 'ppl-profile',
    userBlockID: 'ppl-user'
  }
  
  var people = new People(options);
  people.userBlock();
  people.loginBlock({form: 'register'}); // forms: login(default), register, forgot, reset
  people.userProfile();
  </script>
  <script src="http://localhost:3000/embed/people.js"></script>
</body>
</html>
```