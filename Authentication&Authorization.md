Whenever user (students/any affiliated Northeastern University) sign up, there is a need to encrypt the user's password. Otherwise, hackers can find password and get access to the profile. Here is the steps you need to follow and write the code in your user model to be used for http routings afterward:
* Install the bcrypt package. bcrypt is a password hashing function.
* Use the built in function "pre" in mongoose to encrypt the user's password before save it in database.
* Create the custom function to compare the password that you entered and the password in the database. In this project, the function is called comparePassword.


  <img width="518" alt="image6" src="https://user-images.githubusercontent.com/32236552/38894805-24558d2a-4243-11e8-9063-b711b73a0c28.png">

* Export your model to be able to import in http route file (account.js).
* Import encryption token library in route file (account.js) for signing up, logging in and register the user, to encrypt users informaion and transmit it between different parties in json format. The library that do this is jsonwebtoken or jwt. This is the safe url to represent the information between two parties.     

* Anytime the user wants to signup, jwt will encrypt users object in the token so the frontend can use the encrypted token information and split the information.

* Create the custom middleware by the name of check-JWT.js to check if the token created in signup http route is valid or not. You can see the snapshot of this middleware as [12] (for more information about jwt please check the [official documentation](https://github.com/auth0/node-jsonwebtoken)):

  <img width="673" alt="image7" src="https://user-images.githubusercontent.com/32236552/38896488-b0e5411e-4247-11e8-9668-ca8564f2f8ff.png">

* For further routing (login, updating profile, posting ....) the check-JWT middleware is used for checking the validity of user first. 






