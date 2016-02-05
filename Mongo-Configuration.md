ESNextWebServer comes with mongodb support preinstalled via the mongodb npm module https://www.npmjs.com/package/mongodb. To prepare your project for these steps you can follow the Quick Setup guide in the readme.

1. Edit the Service.es.js file that resides in you module (hello from scaffolding) as shown below. 

    `let mongodb = require('mongodb').MongoClient;

    export class Service extends wsinclude( "base/ServiceBase" ){

    async _SetupService( ) {

    this.databases = {
          "Mongo" : {
            base : "MongoEntity",
            lib : this._coreLibrary,
            db : await this.ConnectMongo()
          } };

  }

      ConnectMongo() {
      return new Promise( ( resolve, reject ) => {
        mongodb.connect("mongodb://127.0.0.1:27017/dogdb", (err, db) => {
          if (err) {
            console.log("Mongo Database couldn't connect with error.");
            console.log(err);
            reject( err );
          }
          else {
            console.log("Mongo Database connected.");
            resolve( db );
          }

        } );
      } );
    }
}`

2. Examine the mongodb.connect function: 

`mongodb.connect("mongodb://127.0.0.1:27017/dogdb", (err, db) => {`

You may need to change the ip address:port/dbname for your mongo configuration.