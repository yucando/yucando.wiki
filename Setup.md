# Software Setup

If you are not accustomed to working with the MEAN ([MongoDB](https://www.mongodb.org), [Express](http://expressjs.com), [Angular](https://angularjs.org), [Node](https://nodejs.org/en/)), then you will want to look into what each of those technologies are. A brief summary:

 - Mongo is a [NoSQL](https://en.wikipedia.org/wiki/NoSQL) database (Mongo is short for Hu<b>mongo</b>us). Data and query parameters are to and from the database in JSON. This project uses a library called Mongoose for validation.
 - Express.js is a web framework for Node.js. This project uses it for establishing the API endpoints and for hosting [Socket.io] for chat.
 - Angular.js is a [MVC](https://en.wikipedia.org/wiki/Model–view–controller) framework that helps the user interact with the website. 
 - Node.js is a JavaScript runtime.

In summary, [yucando.it] in a <i>lot</i> of JavaScript. This has the advantage of not having to do a lot of data type conversions. The little bit that is not javascript is html, but it is very difficult to program without html. We use [bootstrap](http://getbootstrap.com) in order to do the front-end templating.

## Installation

Note, the following setup has been written for OSX. If you are operating under Windows, please submit your setup here.

### Mongo

[Instructions to install MongoDB on Mac OSX Yosemite](http://www.mongodbspain.com/en/2014/11/06/install-mongodb-on-mac-os-x-yosemite/)

I use [Robomongo](http://robomongo.org) to directly access the Mongo database.

### Node.js

This seems to be a [fine tutorial](http://coolestguidesontheplanet.com/installing-node-js-on-osx-10-10-yosemite/) for installing node-js on OSX Yosemite.

### Angular.js

Angular should be included in the index.html file, and should not require any additional installation.

### Express.js

Express should be included already in the node modules.

## Running

Start the mongo daemon:

`mongod`

Then start a forever daemon that updates whenever you make changes. Execute this from the application root

`forever -w server.js`

After that, you should be able to access the development environment at `localhost:8080`