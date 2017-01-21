Design doc: How Vuex store/modules macro-generation work?
-----------------------------------------------
NOTE: This is a design doc of mocked-up/proposed features, and may not fully reflect the current state of Vuex in HaxeVx fully.

HaxeVx for Vuex :: Interfaces that generate types and validates classes  by macro:

In pseudo code examples, for functions with arguments enclosed with {}, type signatures should be manually left out in function arguments, so that macro will inject in specific types manually (typing it out manually is possible but will be checked against expected types, anyway)

For class/interface type-parameters (those in capitalized letters) that are non-applicable in certain cases, you can mark them with a `NoneT` empty marker class, in order to prevent any form of direct access on those types.

Within `IModule<S,RS>/VModule<S,RS>`
-----------------------------------------
Note that `VModule` is simply a bare-bones boilerplate class that implements `IModule`.

- `S`: The local state type
- `RS`: The root state type

Within the `IModule`/`VModule` class, your context-specific getters are declared as static functions to retrieve given value from state parameter.

    var state:S;
    
    // min 1 parameter required for all Getter functions.
    public static function Get_someValue(state:{macro-checked against S}) {
       
    }  	

     public static function Get_something(state:{macro-checked against S}, getters:???) {
       
    }  	

    public static function Get_somethingsWhileReferingToRoot(state:{macro-checked against S}, getters:???, rootState:{macro-checked against RS}) {
       
    }  	

    // @:namespaced class style declarations below.

    // If VModule/IModule class for module is explcitly marked as @:namespaced,
    // due to enforced vuex module @:namespaced setting for this class, getters can automatically refer to local module context.
    public static function Get_somethingNamespaced(state:{macro-checked against S}, getters:{macro-generated anon typedef of localised getter fields}, rootState:{macro-checked against RS}, rootGetters:???)) {
       
    }   	


Such static functions can be public as well in order to be used in other contexts. Furthermore, you can also declare them as `inline`.

If you use the `@:namespaced` metadata on the given module class, Haxe will ALWAYS have such a module registered  with the vuex setting `namespaced:true`, always.  This might be severely limiting though, compared to letting "outside" external cases determine if the module ends up getting registered as namespaced or not.

To support dynamic modules injected at runtime, it'll also  have to inject a `@namespace` (without colon) metadata tag for the given class.

Type limitation caveats:

- The type for `getters` parameter in  modules that aren't forced `@:namespaced` (and respectively. `rootGetters` parameters in all circumstances) cannot be explicitly determined.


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
- `IVxContext4 extends IVxContext3` supports additional `RG` type parameter for root getters. 

examples:

    public function doSomethingVerySimple(context:IVxContext, ?>payload:???) {}  	

    public function doSomethingReferCurState(context:IVxContext1{<S>}, ?>payload:???) { }  	

    public function doSomethingComplex(context:IVxContext3{<S,G?,RS>}, ?>payload:???) {}  	

    
    public function doSomethingNamespaced(context:IVxContext4{<S,G,RS,RG?>>}payload:???) { }   


Type limitation caveats:

- The types for getters `G` parameter and  rootGetters `RG` parameters in all circumstances cannot be explicitly determined.

An alternative to Vuex getters:
------------------------------

For situations within  `G`/`RG` getters types which can't resolve their given types , an alternative approach  is to simply call ANY class's static Getter functions and pass in the relavant state parameter.  In fact, doing so might  yield better performance (particular if the static functions are inlined) instead of relying on the  dynamic ES5 getter approach from Vuex getters. In fact, why do we really need dynamically registered Vuex-style getters anyway in a Haxe environment, when you already have static inlinable class functions?

Also, this same practice can be adopted in regular Javascript by importing/refering to whatever handy getter functions you have in your code library to retrieve values from a given state.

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

Which will generate the following fields by macro:
	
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


	public inline function _InjNative(nativeStoreGetter:Dynamic, path:String) {
	  untyped this._stg = nativeStoreGetter;
          untyped this._ = path;
	}

Module Namespaced Actions/Mutators:
------------------------------------

Recorded namespace of module can be easily accessed from with underscore property of module, like `store.someModule.aModule.bModule._`, etc.

Namespace can be used as last parameter in macro-generated inline `(Action/Mutator reference)._commitStr(store, {?payload:?}, useNamespace:Bool=false, namespace:String=""})` function. This allows you to commit mutations or dispatch  actions with module namespaces in a strict typed manner elegantly. (eg. `(Action/Mutator reference)._commitStr(store, true, store.someModule.aModule.bModule._)`  ), and is good for specifically targeting mutations/actions that will definitely only affect a certain module. Also note that due to Haxe inlining, the `(Action/Mutator reference)` can also be null, it won't matter anyway as no instance function is actually called anyway.

## Post-Vuex.Store instantiation dependency injection. (only 2 things required..)

By default, the intention is to keep HaxeVx+Vuex runtime initialization to the minimum in production/deployment mode.

These are the only 2 processes required:

1. Once native Vuex.Store is created from `VxStore` definition instance, run through Module tree (if any modules are registered), and call their InjNative(nativeStore.getters, namespaceStackString).  This will inject the native store.getters reference as a  `this._stg` property and set their namespaces to match where they are located within the module tree. 
2. Also, inject modules from `VxStore` definition instance into native Vuex store instance, so module getter helper methods and  helper `_` namespace variables can be accessed from the native Vuex store itself.

Note that if you dynamically register a module, something like Step 1-2 would  happen as well to link those newly added modules up.

Debug/development mode (ie. non-production compile):
--------------------------
Of course, more runtime checks will be done in development mode:

- All mutators/action classes will be regsitered as singletons when initializing VxStore as well during _Init of VxStore and it's  modules recursively.
- Component requesting mutators/action classes via @:mutator/@:action metadata will attempt to request for singleton, and will show a warning if singleton not found in registry. 
