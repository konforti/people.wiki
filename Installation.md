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
$ git clone git@github.com/konforti/people
$ cd people
$ npm install
$ mv ./config.example.js ./config.js #set credentials
$ npm start
```
You need a few records in the database to start using the user system.
Run these commands on mongo.  __Obviously you should use your email address.__

Initial Setup
------------
Goto: [http://localhost:3000/install](http://localhost:3000/install)