There are quite a few differences between the .Net Autofixture, and the Delphi version. This page explains the differences
# Summary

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