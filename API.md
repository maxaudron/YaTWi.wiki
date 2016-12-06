#API references  
Here you find all you need for writing plugins  
###General Structure
The apps backend does most of the processing in javascript and uses php only to fetch information from the server and checking credentials.

In development the javascript is sorted in multiple themed files and gets compiled together in the final version. All php functions are sorted in one file that connects, logins, selects a server, and then decides with a switch what function to execute.

All function specific javascript function use `call_php()` to access php functions. `call_php()` accepts a max of 6 variables:  

    call_php (callback, action, var1, var2, var3, var4)  

*  callback: used to send data back to calling function. **Needs to be defined but can be empty**
*  action: defines what php function is executed. **Needed**
*  var1-4: pass on data to the php function. these are always assigned in sequence as defined in the [ts3admin.class docs](http://ts3admin.info/manual/classts3admin.html)  



