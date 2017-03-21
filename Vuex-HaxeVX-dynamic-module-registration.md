Currently in repository, there is some simply dynamic module registration/unregistration.

For pathed (array-based) implicit (in-between) dynamic module registration, some changes must be done to codebase to allow dynamic auto-instantation of modules without having to supply an explicit reference.


These are:

With `@:manual` metadata on `@:module`, will always add matching @module metadata to the class field which always contains runtime class name identifier or factory method reference (if provided in @:module) to help auto-provide an instance of the given module class in the event no explicit module instance is provided during registration of modules. An instance-based factory method call with explicit matching return data type is generated within the Store/Module class to facilitate the creation of such a module and provide  compile-time type checking within Haxe.

Can contain factory method reference to facilitate default method of instantiation of module.

`@:module( factoryMethodToExecuteExpression(323,232,232) );`