# Importing properties and static functions

By importing a Type like [System.Math](https://docs.microsoft.com/en-us/dotnet/api/system.math?view=netframework-4.7.2) you get access to all of the properties and static functions

## Public property
```csharp
var _instance = new ComputeInstance();
_instance.Builder.Imports.AddType(typeof(Math));

const string key = "math_property";

_instance.AddExpression(key, "E"); // E is Math.E property
var result = _instance.GetResult(key);
Assert.AreEqual(Math.E, result); // e = 2.71828182845905

```
## Static function call
```csharp
const string key = math_sqrt;
_instance.AddExpression(key, "Sqrt(16)"); //Sqrt is Math.Sqrt(double d)
var result = _instance.GetResult(key);

Assert.AreEqual(4, result);
```