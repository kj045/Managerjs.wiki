# Manager.js 

<p align="center">
<img src="https://mngrjs.netlify.app/docs/favicon.png" width="150px" alt="Managerjs logo"/>
</p>

![Forks](https://img.shields.io/github/forks/NextSpot045/Managerjs.svg?style=social&label=Forks&maxAge=259200)
![Stars](https://img.shields.io/github/stars/NextSpot045/Managerjs.svg?style=social&label=Stars&maxAge=259200)
![Watchers](https://img.shields.io/github/watchers/NextSpot045/Managerjs.svg?style=social&label=Watchers&maxAge=259200)

A javascript library to manage Localstorage,Date,Cookies,Ajax/JQuery Ajax,Object Manager, 
it includes some of the amazing javasript apis i thought are usefull,

one of the main usefull apis is localstorage
```javascript
   new Manager.lsm("name")
```
the 2nd one is DateTime manager
```javascript
   var TimeManager = new Manager.TM(); // simplifying TimeManager
   console.log(TimeManager.time.fullyear);
```
The other one is the javascript manager though i didn't mention it before,
```javascript
   Manager.require("/path/to/script.js",{ // included/imported
      as: "name",
      extends: true,
   });
   function hello(){ 
      alert("Hello World!");
   }
   Manager.extends(hello,"hello"); // Manager.extends(function,"functionName");

   Manager.define("sayHello",["hello","LSM"],function(helloText){
     Manager.hello(); // we extended this before
     console.log(helloText);
   },{ //Required stuff
     caseIns: false, // case Insensitive
   });

   Manager.exec('sayHello',"hii"); // function then arguments
   
```
# [**Docs**](https://mngrjs.netlify.app/docs) 
Or
[**Demo**](https://mngrjs.netlify.app)




