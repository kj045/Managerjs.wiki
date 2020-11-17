# Manager.require,Manager.extends,Manager.define

This modules above are the three main modules that are used in Manager,

## usage

```javascript
   Manager.require("./utils.js");
   Manager.require("./scripts.js");

  function sayHello(){
    alert("Hello World!");
  }

  Manager.extends(sayHello,"sayHello");

  Manager.sayHello();
```