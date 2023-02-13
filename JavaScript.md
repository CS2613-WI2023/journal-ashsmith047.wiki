# Syntax

**class:**

     class className{

*constructor(items){*

     this.items= items;

**getter**

    get getItems{

    return this.items

**setter**
 
    set setItems{
    
    this.items = items

**calling setter**

     horseOne.setItems= "ash";

**functions**

     functionName(){ 


**variables**

these are all with *let*

**calling constructor**

     let name = new className(items);


# Syntax Data Structures and Libraries: 
JavaScript has synchronous and asynchronous functions. Synchronous happens at that time and Asynchronous can make the function happen later. 

**Asynchronous:** 

These have special syntax for await and async 

await: waits for the promise duration to finish

aync: tells you the function is Asynchronous

promise: this creates a value after the Asynchronous function finishes. If not successful it returns an error.

     async function test(){

     let promise = new Promise((resolve) => {  
    
     setTimeout(() => resolve(name + " has a brand new haircut!"), duration)});
    
     let result = await promise; 
    
     console.log(result); 

     }

**npm axios**

Axios is a promise based HTTP client. This helps us to use API's. 

    install npm axios


# Supported Paradigms:
 
we can have functions ( Asynchronous and synchronous), classes and access the members

It is a multi-paradigm language. We can mix a lot of different paradigm inside the javascript code. We can use object oriented, procedural, and functional programming paradigms at the same time. 

Although JavaScript does have call called *object references* they do not support pointer/reference. They are passed by values. 

JavaScript is declarative.

JavaScript is dynamically typed language. They do all checks performed in a runtime only whne your program is running/executing. 

It does support multiple inheritance. An object can inherit from numerous other objects. As well it make functions and objects with polymorphism. 




# Under the Hood:
JavaScript can be both a scripting or programming language depending on what you use it for. JavaScript node is more of a programming language where as anything done with a web browser is done with a script. 

JavaScript with the browser does not have a compilation step it has an interpreter on the browser that reads each line interpretes it and then runs it. 

It automatically allocates memory when objects are created and frees them when we are done. You cannot directly access memory. You can access the memory of objects though. 

It is highly compatible with other programming languages. It is very popular for this reason. 
