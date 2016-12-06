#API references  
Here you find all you need for writing plugins  
###General Structure
The apps backend does most of the processing in javascript and uses php only to fetch information from the server and checking credentials.

In development the javascript is sorted in multiple themed files and gets compiled together in the final version. All php functions are sorted in one file that connects, logins, selects a server, and then decides with a switch what function to execute.

###Calling PHP

All function specific javascript function use `call_php()` to access php functions. `call_php()` accepts a max of 6 variables:  

    call_php (callback, action, var1, var2, var3, var4)  

*  callback: used to send data back to calling function. **Needs to be defined but can be empty**
*  action: defines what php function is executed. Same as the function names of [ts3admin.class](http://ts3admin.info/manual/classts3admin.html)  **Needed**
*  var1-4: pass on data to the php function. these are always assigned in sequence as defined in the [ts3admin.class docs](http://ts3admin.info/manual/classts3admin.html)  

The calling javascript function needs to look as following to function correctly:  

    function <name> () {
      // Your pre call processing
      // Fetch data out of forms etc.
      call_php(function (out) {
               /* Your Processing of the returned data */
             }, '/* Funktion you want to call */', /* Your var1-4 */)
    }

