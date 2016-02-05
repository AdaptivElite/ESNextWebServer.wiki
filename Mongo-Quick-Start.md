ESNextWebServer comes with mongodb support preinstalled via the mongodb npm module https://www.npmjs.com/package/mongodb. To prepare your project for these steps you can follow the Quick Setup guide in the readme.

-1. Edit the Service.es.js file that resides in you module (hello from scaffolding) as shown below. 

        let mongodb = require('mongodb').MongoClient;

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
        }

-2. Examine the mongodb.connect function, You may need to change the ip address:port/dbname for your mongo configuration.: 

        mongodb.connect("mongodb://127.0.0.1:27017/dogdb", (err, db) => {

-3. In your root/module/Hosts/Modules/module/Models folder create a Mongo folder, and inside that folder create a yourModel.es.js, in this example we will use Dog.es.js. Your folder hierarchy, with the files that will be modified in these steps highlighted should look similar to this:

![hierarchy 1](http://www.corbinbrooks.com/ref/ESNextWebServer/hierarchy.PNG)

-4. Edit your model (Dog.es.js) with the following code:

        export class Dog extends wsinclude( "base/model/MongoEntity" ){

          get _collection() {
            return "dog";
          }
        }

-5. You are now ready to work with your Mongo model using Find, Count, FindOne, Insert, Remove, Drop, and Update commands. For example, edit your controller at root/module/Hosts/Modules/module/Controllers/yourController (ie HelloWorld.es.js):

        export class HelloWorld extends wsinclude( "base/ControllerBase" ){

          async InitControl( content, helper ) {
            //Code that effects every action in the controller goes here//
          }

          async HelloAction( content, helper ){
            await this.module.GetModel( "dog" ).Insert( {name : "scruffy", age : 2 } );
          }

        }

When you run your application and visit this controllers route you should have successfully inserted a record in your mongodb collection.