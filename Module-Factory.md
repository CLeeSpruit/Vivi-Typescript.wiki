In order for Vivi to create and run its services and components, they have to be registered in a module first. If you're familiar with Angular, the module factory is very similar to Angular's modules.

# Initializing
_Refer to the boilerplate [src/app/index.ts](https://github.com/CassandraSpruit/Vivi-Boilerplate/blob/master/src/app/index.ts) for an example._

A module is created by calling an new instance of [ModuleFactory](https://github.com/CassandraSpruit/Vivi/blob/master/src/factory/module-factory.ts) class.

```javascript
const vivi: ModuleFactory = new ModuleFactory({
    componentConstructors: [
        { constructor: ContainerComponent },
        {
            constructor: HiViviComponent,
            services: [HiViviService]
        }
    ],
    serviceConstructors: [{
        constructor: HiViviService,
        prereqArr: [
            ApplicationEventService
        ]
    }],
    rootComponent: ContainerComponent
});
```

# Parameters
## componentConstructors
Accepts an array of component constructors. 

Component constructors have two parameters: 
* constructor _(required)_ - accepts a class that extends the Component class.
* services - accepts an array of services that are used in the component constructor. Must be in the same order as the constructor.

## serviceConstructors
Accepts an array of service constructors. If a service requires another service, the required service must be declared **before** the service that needs it.

Service constructors have two parameters:
* constructor _(required)_ - accepts a class that extends the Service class
* prereqArr - accepts an array of services that are used in the service constructor. Must be in the same order as the constructor.

## rootComponent
Accepts a component to be loaded in when program initializes. 