The Delphi version of Autofixture differes greatly from the .net version once you start looking at the internal architecture. This means that while the interface looks a lot like that of the .net autofixture, there is a lot of differences once you need to do more than what can be accomplished by the [Autofixture Cheat Sheet](https://github.com/Hykke/Delphi-Autofixture/wiki/Delphi-Autofixture-Cheat-Sheet). This means if you want to do more advanced customization, you should not assume you can simply take you knowledge from .Net and apply to the delphi version. Instead read this page, and all should be clear.

# IValueGenerator
The IValueGenerator is one of the most central building blocks of Autofixture customizations. This is the delphi equivalent of ISpecimenBuilder from .Net, but has a much more simple interface. 

When you create a new TAutoFixture object you will by default get two IValueGenerator implementations added: One TValueGenerator and on TIdGenerator.
The TValueGenerator is responsible for the generation of random values for all properties, while the Id generator will ensure that all columns ending with "Id" will get unique values. 

There are several ways to override this default functionality, the easy way to do it is described in the Cheat sheet (see the link above), but it's also possible to create your own IValueGenerator, and inject this into AutoFixture. 

To give you an idea about what can be accomplished, start by reading [this page from Mark Seemann's blog](https://blog.ploeh.dk/2010/10/19/Convention-basedCustomizationswithAutoFixture/) about the .net version of AutoFixture. The same functionality as found on this page can be implemented in Delphi in the following way:

Start by creating a class that implements the IValutGenerator interface, to do that you must import
