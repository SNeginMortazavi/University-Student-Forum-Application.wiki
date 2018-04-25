Algolia is a hosted full-text, numerical, and faceted search engine capable of delivering realtime results from the first keystroke. Algolia’s powerful API lets users quickly and seamlessly implement search within websites and mobile applications. This module syncs your documents from mongoose to Algolia for you. By plugging into Mongoose, Algolia will automatically synchronize your new/changed/removed documents. For more information about Algolia, please refer to the [Algolia Blog](https://blog.algolia.com/how-algolia-tackled-the-relevance-problem-of-search-engines/) [13]

<img width="1231" alt="image10" src="https://user-images.githubusercontent.com/32236552/38902351-05025496-4255-11e8-879b-b7956d335775.png">

Here is the steps to follow to create, login and connect Algolia to your backend:
* Create account on [Algolia](https://www.algolia.com)
* Login to your account -> indices -> create new index (The name of this project index is web_development_project_student_forum)
* For any collection that you want to search through, create specific index.
* Now add Algolia plugin to any collection that you want to search through (here our goal is to search through courses and student sales)
  * install Mongoose plugin to automatically sync documents to Algolia by npm install --save mongoose-algolia
  * add the [plugin function](https://www.npmjs.com/package/mongoose-algolia), it will get the list of all attributes that we need to add from Algolia framework [9]

    <img width="648" alt="image11" src="https://user-images.githubusercontent.com/32236552/38903312-12e5ba0e-4259-11e8-9575-ee6ff184d1d3.png">

Here is the snapshot of Algolia for searching through course collection:
 

   <img width="1276" alt="image15" src="https://user-images.githubusercontent.com/32236552/38904369-dced038e-425e-11e8-885c-ded7ae82d22e.png">

Here is the snapshot of Algolia for searching through student-sale collection:

   <img width="1268" alt="image16" src="https://user-images.githubusercontent.com/32236552/38905173-b90dc11a-4263-11e8-966f-8770751abb2a.png">

  * You can specify which attribute of your schema you want to search by.
  * create http route to search in indices (in this project we have two routes: sale-sale.js and course-sale.js). You need to install algoliaSearch dependency and import it in your route file. 
  * create algoliaSearch Object and index to let algolia where to search in database

  <img width="512" alt="image13" src="https://user-images.githubusercontent.com/32236552/38904052-ec5d6716-425c-11e8-807a-39b82867f2a9.png">
  * Write the get method and use req.query to search for specific query.
  * Now go to terminal and run node server.js:

  <img width="717" alt="image12" src="https://user-images.githubusercontent.com/32236552/38903847-c24082ca-425b-11e8-906c-fd30c90dafbb.png">