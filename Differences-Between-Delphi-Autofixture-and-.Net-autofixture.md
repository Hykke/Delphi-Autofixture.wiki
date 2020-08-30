There are quite a few differences between the .Net Autofixture, and the Delphi version. This page explains the differences

## Create versus New
In .net the function "Create" is used to create anonymous objects or values. In Delphi there is a convention that the Create function is always a constructor for the object, so keeping the original Create function would not make sense for a Delphi developer or would easily lead to confusion.

This means that the following C# code, used to create an object instance:
```C#
Fixture fixture = new Fixture();
TMyObject testObj = fixture.Create<TMyObject>();
```

Would look like this in Delphi:
```delphi
var
  vFixture: TAutoFixture;
  testObj: TMyObject;
begin
  vFixture := TAutoFixture.Create;
  try
    testObj := vFixture.New<TMyObject>;
  finally
    FreeAndNil(vFixture)
  end;
end;
```

It should be obvious from this example, that the functionality of New and Create has switched places between .Net and Delphi.
It could be argued that a different name for the create function could be used, but I like the fact that you just have to remember that New and Create has switched places between the .Net and Delphi versions.

## Customization
In Autofixture you can use the "Build" function to define quick changes to default AutoFixture behaviour, and get a single object using these changed generation rules. However it's also possible to store these changes so you can generate many objects of the given type using these rules. to do this you would use the "Customize" function in the .net version, giving it a lambda expression providing the necessary customizations in the same way as you would normally use the build function. 

The delphi version of autofixture currently does not have a "Customize" function (work in progress though), instead you can use the "Configure" function. The configure function has exactly the same interface as Build (In fact behind the scenes it's the same object returned). The only difference is that Configure stores the generated configurations inside autofixture for later use, while the "Build" function only returns the object for one-time use.

## Exec instead of "Do"
Since "Do" is a reserved word in Delphi, the "Do" function is called "Exec" instead in Delphi.