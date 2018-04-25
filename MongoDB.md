* MongoDB cloud database on [mlab website](https://mlab.com/welcome/)
    * But why mlab? It is trusted, loved widely deployed framework.
      mLab is the leading Database-as-a-Service for MongoDB, powering over half a million deployments worldwide[1].

      <img width="956" alt="image1" src="https://user-images.githubusercontent.com/32236552/38887491-d7a3699e-422d-11e8-8057-5608e18cf71f.png">
    * What does Database-as-a-Service for MongoDB really mean?[1]

      <img width="1019" alt="image2" src="https://user-images.githubusercontent.com/32236552/38887902-ebcbb254-422e-11e8-8521-ae13942da7b8.png">
    * It has capability of setting up MongoDB on AWS, Azure, or Google (In this project we chose AWS)[1].

    * Create a Database, Use the cloud datacenter of your choice (here AWS)
      * create new database (in this project the name of database is: cs5610webapplication)
      * create user for your database with name and password. Your username and password should not be similar to login username and password, otherwise you cannot connect to database.
      * once your database is ready, it will give you the url. You need to plug a code into your app with your username and password as:

      `mongodb://<dbuser>:<dbpassword>@ds243049.mlab.com:43049/cs5610webapplication`
      * as a clean programming style, you can create a config.js file and store your database information with a given url at above and port number, and import this file inside your server.js.
      * connect your server.js to MongoDB url as:
      
        <img width="441" alt="image3" src="https://user-images.githubusercontent.com/32236552/38890514-810f7db2-4236-11e8-827e-124a5a1ebc64.png">
      * now open your terminal and run node server.js. You will see: 

        <img width="367" alt="image4" src="https://user-images.githubusercontent.com/32236552/38890931-ba6fd1dc-4237-11e8-8c97-e5b27cce2a71.png">

      * now any collection you create in your backend database, it will be shown on your mlab cloud MongoDB database. In this project, we have 5 collections as follow:

        <img width="1158" alt="image5" src="https://user-images.githubusercontent.com/32236552/38891290-c39d8d0c-4238-11e8-8644-b31d1719ea01.png">

      * any changes you make in your database (POST, PUT, DELETE), you can check those on your mlab database (realtime)