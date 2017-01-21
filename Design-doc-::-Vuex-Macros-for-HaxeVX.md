Design doc: How Vuex store/modules macro-generation work?
-----------------------------------------------
NOTE: This is a design doc of mocked-up/proposed features, and may not fully reflect the current state of Vuex in HaxeVx fully.

HaxeVx for Vuex :: Interfaces that generate types and validates classes  by macro:

In pseudo code examples, for functions with arguments enclosed with {}, type signatures should be manually left out in function arguments, so that macro will inject in specific types manually (typing it out manually is possible but will be checked against expected types, anyway)

However, due to the dynamic and flexible nature of Vuex applications, not everything can (or should be)  typed-checked at compile time, especially if you include modules into a Vuex store, or modules within modules.

In those cases: RTTI (Run-time type information) scaffolding has to be done. These are recursively scanned type-checks made during app-initialization/module registration to ensure the types you defined in Haxe are correctly assumed within the current runtime application context. Because RTTI will bloat your code and add additional runtime processes (module tree scanning) during initialization of Vuex store/modules, such type-checkings will only be done if you compile HaxeVx with `-D vue_rtti` flag turned on. This is done mainly during a test-run of app only, and not meant to be deployed in actual production.


Within `IModule<S,RS>/VModule<S,RS>`
-----------------------------------------
Note that `VModule` is simply a boilerplate class extension of `IModule` that can be optionally used or not.

- `S`: The local state type
- `RS`: The root state type

Within the `IModule`/`VModule` class, your context-specific getters are declared as static functions to retrieve given value from state parameter.

    var state:S;
    
    // min 1 parameter required for Getter functions.
    public static function Get_someValue(state:{macro-checked against S}) {
       
    }  	

     public static function Get_something(state:{macro-checked against S}, getters:{macro-generated anon typedef from RS}?) {
       
    }  	

    //   up to max 3 parameters by default for regular modules, 
    // it's assumed getters is refering to the root $store.getters
    public static function Get_somethingsWhileReferingToRoot(state:{macro-checked against S}, getters:{macro-generated anon typedef from RS}, rootState:{macro-checked against RS}) {
       
    }  	

    // but valid to have all 4 parameters if VModule/IModule class for module is explcitly marked as @:namespaced
    // due to vuex module @:namespaced setting, getters automatically refer to local module context.
    public static function Get_somethingNamespaced(state:{macro-checked against S}, getters:{macro-generated anon typedef of local getter fields}, rootState:{macro-checked against RS}, rootGetters:{macro-checked against RS})) {
       
    }   	

Such static functions can be public as well in order to be used in other contexts. Furthermore, you can also declare them as `inline`.

In cases where the module doesn't have a root state involved or is not applicable, you can mark it with a `NoneT` empty marker class. 

Within `IGetters<S, RS>` classes
--------------------------------

- `S`: The local state type
- `RS`: The root state type

The static Getter functions are defined in similar format to IModule/VModule. Only such functions can be declared and nothing else. (ie. no state:S. `@:mutator`, `@:action`, `@:module` fields, etc.)

Within `IMutator<S>` classes
------------------------------

    public function setSomething(state:{macro-checked against S}, ?>payload??) {
       
    }  	


Within `IAction<S, RS>` classes
---------------------------

- `IVxContext` is the base interface with the basic store `commit` and `dispatch` functions.
- `IVxContext1 extends IVxContext` supports additional `S` type parameter for current context state.
- `IVxContext2 extends IVxContext1` supports additional `G` type parameter for current context getters (if `@:namespaced`) or it'll refer to the root store getters (if not `@:namespaced`).
- `IVxContext3 extends IVxContext2` supports additional `RS` type parameter for root state.
- `IVxContext4 extends IVxContext3` supports additional `RG` type parameter for root getters. Only allowed in  `@:namespaced` modules.

examples:

    public function doSomethingVerySimple(context:IVxContext, ?>payload:???) {}  	

    public function doSomethingReferCurState(context:IVxContext1{<S>}, ?>payload:???) { }  	

    public function doSomethingComplex(context:IVxContext3{<S,G,RS>}, ?>payload:???) {}  	

    // IVxContext4 is considered a valid declaration type if
    // the IAction class is marked as @:namespaced.
    public function doSomethingNamespaced(context:IVxContext4{<S,G,RS,RG>}payload:???) { }   


An alternative to Vuex getters:

For `getters` `G`/`RG` types , an alternative approach for Haxe is to simply call ANY class's static Getter functions for Haxe and pass in the relavant state parameter.  In fact, doing so might  yield better performance (particular if the static functions are inlined) instead of relying on the  dynamic ES5 getter approach from Vuex getters. In fact, why do we really need dynamically registered Vuex-style getters anyway in a Haxe environment, when you already have static inlinable class functions?

_____________

# How macros reflect native object parameters to Vuex

IMutator/IAction
-----------------
Will generate internal :

	// to inject into obj definition of mutators/actions:{} respectively:
	public static function _setInto(obj:Dynamic, namespace:String){}

IModule/VModule
------------------
All getters are are defined as private static function format as below:

	static function Get_getterName(state:T):? {  return state.blabhlabh }

or

	@:get("getterName") static function someGetterOf(state:T):? {  return state.blabhlabh }

`@:root` annotated IModule/VModule classes  will generate the following fields by macro:

	public var getterName(default, never):?

But if not annoated as `@:root` store getter class, it's assumed there'll be module namespacing involved. So, the following will be generated.

	
	function get_getterName():? {  
	   return untyped this._stg[_+"getterName"]; // "_stg is injected as store.getters, once nativeStore is created for "store".
	}
	public var getterName(get, never):?

together with:

	public var _(default,never):String; //  macro-generated field for namespace prefix reference of module.


The Haxe getter fields with  get_ function calls will perform namespaced getter request using `_` namespace reference and locally injected native Vuex `$store.getters`.
	
When you call `store.someModule.path.getterName`, this will call method `this.$store.someModule.path.get_getterName()` at runtime. All namespacing is done behind the scenes already.



All IModule/VModule/VxStore
-----------------
 
Internal initialization/injection functions will be generated for the following:

For IModule/VModule, namespace `ns` will be availble. For VxStore or IModule/VModule using `@:namespaced` class annotation to indicate using Vuex style of namespacing, function is similar, but without the `ns` consideration (can treat is as empty string "" when passed into various `_SetInto` methods or prepended into strings)..

	public function _Init(ns:String,  nsMutators:Bool, nsActions:Bool ) {
	   _ = ns;

          var useNS:String = gotLocalClassMetadata("@:namespaced") ? "" :  ns;

		var d;
		var cls:Dynamic = ThisClass;
		var clsP:Dynamic = cls.prototype;

		  
	   // if got getters,  set up parameters over def with given namespace to static getter functions
		d = {}; untyped this.getters = d; 
		
		untyped d[useNS+"getterField"] = cls.Get_getterField;  // getters will be by default namespaced
		// register globally to GetterCache or something?


		 // #may not occur if field has @:manual metadata included in
		  if (getterBuildFieldName == null) {
			  getterBuildFieldName = new ModuleInstnace();  // assumes no parameter in constructor.
		   }
		   // #end
		   if (getterBuildFieldName != null) {
			   // set it up as described above
		   }

	   // ...

		// if got mutators, set up parameters over def with given namespace 
		d = {}; untyped this.mutators = d; 
		ClassOfMutator._setInto(d, useNS); // to namespace or not namespace mutators? Depends on function parameters passed in from macro code

	   // ...

		 // if got actions, set up parameters over def with given namespace 
		d = {}; untyped this.actions = d;
		ClassOfAction._setInto(d, useNS); // to namespace or not namespace action? Same as described above.
	   // ...

		// if got modules, set up parameters over def with given namespace 
		d = {}; untyped this.modules = d;
		// will auto-instnatite module by default, unless marked with @:manual metadata on module field (which is a good way to prevent infinite recursion and mark module fields that might conditionally be null).
		   // #may not occur if field has @:manual metadata included in
		  if (moduleBuildFieldName == null) {
			  moduleBuildFieldName = new ModuleInstnace();  // assumes no parameter in constructor.
		   }
		   // #end

		  if (moduleBuildFieldName != null) {
			d.moduleBuildFieldName = moduleBuildFieldName; 
			moduleBuildFieldName._Init(ns+moduleBuildFieldName+"/", (true or false depending on metadata/params), (true or false depending on metadata/params) );  // warning, this is a recursive function call approach 
		 }
	   // ...
	}


	public inline function _InjNative(nativeStoreGetter:Dynamic) {
	  untyped this._stg = nativeStoreGetter;
	}

Module Namespaced Actions/Mutators:
------------------------------------

Recorded namespace of module can be easily accessed from with underscore property of module, like `store.someModule.aModule.bModule._`, etc.

Namespace can be used as last parameter in macro-generated inline `(Action/Mutator reference)._commitStr(store, {?payload:?}, useNamespace:Bool=false, namespace:String=""})` function. This allows you to commit mutations or dispatch  actions with module namespaces in a strict typed manner elegantly. (eg. `(Action/Mutator reference)._commitStr(store, true, store.someModule.aModule.bModule._)`  ), and is good for specifically targeting mutations/actions that will definitely only affect a certain module. Also note that due to Haxe inlining, the `(Action/Mutator reference)` can also be null, it won't matter anyway as no instance function is actually called anyway.

## Post-Vuex.Store instantiation dependency injection. (only 2 things required..)

By default, the intention is to keep HaxeVx+Vuex runtime initialization to the minimum in production/deployment mode.

These are the only 2 processes required:

1. Once native Vuex.Store is created from `VxStore` definition instance, run and clear through linear stack of required getters instances and set up the getterInstances_InjNative(nativeStore.getters).  This will inject the native store.getters reference as a  `this._stg` property. 
2. Also, inject modules from `VxStore` definition instance into native Vuex store instance, so module getter helper methods and  helper `_` namespace variables can be accessed from the native Vuex store itself.

Note that if you dynamically register a module, something like Step 1-2 would  happen as well to link those modules up.

Debug/development mode (ie. non-production compile):
--------------------------
Of course, more runtime checks will be done in development mode:

- All mutators/action classes will be regsitered as singletons when initializing VxStore as well during _Init of VxStore and it's  modules recursively.
- Component requesting mutators/action classes via @:mutator/@:action metadata will attempt to request for singleton, and will show a warning if singleton not found in registry. 
