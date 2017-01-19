Design doc: How Vuex store/modules macro-generation work?
-----------------------------------------------

What to construct:

Uses classe/interfaces: (`VxStore` ) + `IGetters` + `IModule` + `IMutator` + `IAction` 

to facilitate code build generation.

IMutator/IAction
-----------------
Will generate internal :

	public static function _setInto(obj:Dynamic, namespace:String) // to inject into obj definition of mutators:{}/actions:{} respectively.

IModule/IGetters
------------------
Getters are defined as private static function format as below:

	static function Get_getterName(state:T):? {  return state.blabhlabh }

They can be defined in IModule classes or IGetters classes.


// For VxStore getter class  (ie. none-namespaced getter definitions under root store ), use marker interface:
`IGetters<T>`  // which will generate Haxe `var getterName(default, never)` access. This will result in a literal direct`$store.getters.getterName` access at runtime.

           public var blahblah(default, never):?

// For modules under VxStore marked as `@:module`, use marker interface: `IModule<T>`

which will generate:

	var _:String; //  macro-generated field for namespace prefix reference of module.

Haxe getter fields with  get_ function call prop that performs namespaced getter request.

	function get_blahblah():? {  
	   return untyped this._stg[_+"blahblah"]; // "_stg is injected as store.getters, once nativeStore is created for "store".
	}
	public var blahblah(get, never):?

When you call `store.someModule.path.blahblah`, this will call method $store.someModule.path.get_blahblah() at runtime. All namespacing is done behind the scenes already.


All IModule/VxStore
 ---------
 
Internal initialization/injection functions will be generated for the following:

	// For IModule, namespace `ns` will be availble. For root VxStore, function is similar, but without the `ns` consideration (can treat is as empty string ""):
	public function _Init(ns:String,  nsMutators:Bool, nsActions:Bool ) {
	   _ = ns;

		var d;
		var cls:Dynamic = ThisClass;
		var clsP:Dynamic = cls.prototype;

		  
	   // if got getters,  set up parameters over def with given namespace to static getter functions
		d = {}; untyped this.getters = d;

		untyped d[ns+"getterField"] = cls.Get_getterField;  // getters will be by default namespaced
		// register globally to GetterCache or something?

		 //  If there are getter module classes that are mixed in with @:getter metadata (such classes must implement IModule), their getters will be included in as well (NOTE: only their getters), but with their module class-namespace added 

	to ns. They will register globally to Getter Cache, and will be injected with the appropiate "_" value via manual setting `getterModuleBuildFieldName._ = `, and "_stg"  value later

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
		ClassOfMutator._setInto(d, ns); // to namespace or not namespace mutators? Default not namespaced unless got @:namespaced metadata on function build-field, or `nsMutators` is set to true (will be the case if module field is from 

	parent is marked as  `@:namespaced` ).  If left empty parameter, will be treated as "all" mutators + actions will be namespaced, otherwise can specify a string of "mutators" or "actions" to target 1 case specifically. eg. `@:namespaced

	("mutators")`. 
	   // ...

		 // if got actions, set up parameters over def with given namespace 
		d = {}; untyped this.actions = d;
		ClassOfAction._setInto(d, ns); // to namespace or not namespace action? Same as described above.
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


Post-Vuex.Store instantiation dependency injection. (only 2 things required..)

1. Once native Vuex.Store is created from Store definition instance, run through list of required getters instances and set up the getterInstances_InjNative(nativeStore.getters).  This will inject the native store.getters reference as a  `this._stg` property.
2. Also, inject modules from Store definition instance into Native store, so module getter helper  methods can be accessed from Native store itself.



Debug/development mode (ie. non-production compile):
--------------------------

- All mutators/action classes will be regsitered as singletons when initializing VxStore as well during _Init of VxStore and it's  modules recursively.
- Component requesting mutators/action classes via @:mutator/@:action metadata will attempt to request for singleton, and will show a warning if singleton not found in registry. 


Module Namespaced Actions/Mutators:
------------------------------------

Recorded namespace of module can be easily accessed from with underscore property of module, like `store.someModule.aModule.bModule._`, etc.

Namespace can be used as last parameter in macro-generated inline `(Action/Mutator instance)._commitStr(store, {?payload:?}, useNamespace:Bool=false, namespace:String=""})` function. This allows you to commit mutations or dispatch  actions with module namespaces in a strict typed manner elegantly. (eg. `(Action/Mutator instance)._commitStr(store, true, store.someModule.aModule.bModule._)`  ), and is good for specifically targeting mutations/actions that will definitely only affect a certain module.
