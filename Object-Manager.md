# Manager.OBJM

This Module is a module that helps to make global Objects and properties like databases, OBJM is a constructor module so we can init it once and reuse it.

```javascript
   var Objm = Manager.OBJM("name"),
       $scope = Objm.Objs;

   $scope.name = "John";
   $scope.age = "25";

  Objm.set("hello","Hello World Managerjs!");

  console.log($scope);
```