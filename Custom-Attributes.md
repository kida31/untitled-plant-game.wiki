# Custom Attributes

List of own C# attributes.

```csharp
[SomeAttribute]
class Foo {
}
```

## Unstable

```csharp
[Unstable("This class has not been tested extensively")]
class MyFeature {

  [Unstable("Or may be subject to change")
  public Foo() {}

  [Unstable("This is often referred to as Experimental")]
  public Bar() {}
}
```