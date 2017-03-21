Currently in repository, there is some simple basic dynamic module registration/unregistration avaialble.

For pathed (array-based) implicit (in-between) dynamic module registration, some changes must be done to codebase to allow dynamic auto-instantation of modules without having to supply an explicit module instance reference.


These are:

With `@:manual` metadata on `@:module`, will always add matching @module metadata to the class field which always contains runtime class name identifier or factory method reference (if provided in @:module) to help auto-provide an instance of the given module class in the event no explicit module instance is provided during registration of modules. An instance-based factory method call with explicit matching return data type is generated within the Store/Module class to facilitate the creation of such a module and provide  compile-time type checking within Haxe.

Can contain factory method reference to facilitate default method of instantiation of module.

Examples can be like:

`@:module( factoryMethodToExecute(323,232,232) )`, or `@:module( yetAnotherFactoryMethod() )`  

A instance based method on the store/module class will be generated that will return that given function call expression. Thus, type checking is available at compile time to determine the validity of the expression, even though the module is dynamically instantiated at runtime with their respective runtime metadata reference. 

Some common usage could be, it's possible to dynamically auto-instantiate a module based off the current store/module's state.

`@:module( yetAnotherFactoryMethod(state.spawnSettings.a, state.spawnSettings.b)  )`