## String Interpolation

```csharp
$"string text {value}"
```

## ViewBag
ViewBag is used for passing data from the controller into the View.

Set the ViewBag in the controller using:
```
ViewBag.Name = value;
```
Call the ViewBag in the View using:
```
@ViewBag.Name
```
