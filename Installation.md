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