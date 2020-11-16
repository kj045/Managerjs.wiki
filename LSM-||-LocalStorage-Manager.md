# Manager.LSM

This module is yet the simplest Module yet, also it has it's own modules/properties for initiations, This module also is a constructor so we will need to use the "new" statement.
```javascript
   var lsm = new Manager.LSM("name"); //Constructor init

   lsm.set("hloMsg","Hello World Manager.js!");
   console.log(lsm.get("hloMsg"));

   lsm.set("object",{
     name: "John",
     Age: 28,
     jobs: [
       "policeman",
       "driver",
     ],
   });
   console.log("name: " + lsm.get("object","name")); // getting property
   console.log("age: " + lsm.get("object","age"));
   console.log("Job: " + lsm.get("object","jobs",0)); // getting property's property
```