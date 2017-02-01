# Vuex - HaxeVX User Manual

This manual assumes you are already familiar with Vuex https://vuex.vuejs.org/en/ , and only covers the differences of using HaxeVx for Vuex, compared to using regular Javascript for Vuex.

## Key type parameters legend:

- `S` - Local State
- `RS` - Root state

## Defining your Vuex Store `VxStore<S>`

`VxStore` is the base class you should use for  your `Vuex.Store` store definition (ie. the `storeOptions` to be used in `Vuex.Store(storeOptions)` ). 

To set it up, create a new class to extend `VxStore<S>`, and supply the `S` parameter to point to the given local state type for your given class (which should act as the root state for all modules and action contexts running under your current store).

For example:

	class AppStore extends VxStore<AppState>  
	{	
		
		// ..class definition goes here
		public function new() {
			//strict = true; 
		}
	}

`VxStore` consist of autobuild macros to reflect the necessary store properties to `Vuex.Store` constructor, given the necessary compile-time metadata-annotated class fields, autoBuild interfaces, and field-naming conventions as described below.

### Defining Mutations `IMutation<S,RS>`

### Defining Actions `IAction<S,RS>`

### Defining Getters `IStoreGetters<S>`/`IGetters<S,RS>`

### Defining Modules `IModule<S,RS>`

## Launching your Vuex Store and Vue  `VxBoot`

## HaxeVx-only features 

### Namespace prefix `_` referencing

The recommended best practice is to represent the namespace prefix field in the following readonly format:

`public var _(default, never):String;`

**For State Classes**
You can implement `IPrefixedState` interface as a helper interface to generate a proper type signature for type-hinting the underscore `_` field under a given store/module state (depends on your IDE's capabilities). 

**For State Typedefs**
Of course, the above would only apply to classes, since classes are only able to implement interfaces, but, for typedefs, you could  supply the underscore field manually as: `@:optional public var _(default, never):String;`


