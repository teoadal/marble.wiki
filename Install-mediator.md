#### From current assembly

```cs
services.AddMediator(mediator => mediator.RegisterPartsFromExecutingAssembly())
```

#### From assemblies

```cs
services.AddMediator(typeof(Class1).Assembly, typeof(Class2).Assembly)
```

#### Register concrete parts

```cs
services.AddMediator(typeof(PreProcessor), typeof(Handler))
```

#### Other installation options

```cs
services.AddMediator(mediator => mediator
     .RegisterNotification<MyNotification>() // register pipeline if parts already registered in ServiceCollection
     .RegisterRequest<MyRequest>() // register pipeline if parts already registered
     .RegisterParts(partTypes) // register mediator parts from array of types
     .RegisterParts(partAssemblies) // register mediator parts from array of assemblies
     .AsSingleton()); // define lifetime if required (default - scoped)
```