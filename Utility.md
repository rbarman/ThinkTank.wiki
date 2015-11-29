Utility functions 

* Utility functions are found in `utility/` and help automate the debugging and testing process

* Make sure there is a `utility/config.js` file that contains all Parse API keys 

**1. clear.js [args]**

Takes command line argument to remove all Objects of a certain Parse class.    
      
      node clear.js Debate

Removes all Debate Objects in Parse.
      
      node clear.js All

Removes all Objects in Parse.


**2. createUser.js [args]**

Takes command line argument to create simple users with passwords

       node createUser.js a

Creates a user with username 'a@a.com' and password 'a'