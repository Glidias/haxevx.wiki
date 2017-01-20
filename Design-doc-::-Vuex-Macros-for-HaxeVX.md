Design doc: How Vuex store/modules macro-generation work?
-----------------------------------------------

HaxeVx for Vuex :: Interfaces that generate types and validates classes  by macro:

For functions with arguments enclosed with {}, type signatures should be manually left out in function arguments, so that macro will inject in specific types manually (typing it out manually is possible but will be checked against expected types, anyway)

However, due to the dynamic and flexible nature of Vuex applications, not everything can (or should be)  typed-checked at compile time, especially if you include modules into a Vuex store, or modules within moduless.

In those cases: RTTI (Run-time type information) scaffolding has to be done. These are recursively scanned type-checks made during app-initialization/module registration to ensure the types you defined in Haxe are correctly assumed within the current runtime application context. Because RTTI will bloat your code and add additional runtime processes (module tree scanning) during initialization of Vuex store/modules, such type-checkings will only be done if you compile HaxeVx with -D vue_rtti flag turned on. This is done mainly during a test-run of app only, and not meant to be deployed in actual production.


Within `IModule<S>/VModule<S>`
-----------------------------------------
Used for getters within modules or store getters classes.

`S`: The local state type

Within the class, your context-specific getters are declared as static functions to retrieve given value from state parameter.


    //   max 2 parameters only for root store getters
     public static function Get_something(state:{macro-checked against S}, getters:???) {
       
    }  	

    //   max 3 parameters by default for regular modules, it's assumed getters is refering to the root $store.getters
    public static function Get_somethingsWhileRefering(state:{macro-checked against S}, getters:???, rootState:??) {
       
    }  	

    // but valid to have all 4 parameters if VModule/IModule class for module is explcitly marked as @:namespaced
    public static function Get_somethingNamespaced(state:{macro-checked against S}, getters:{macro-generated anon typedef}, rootState:??, rootGetters:??) {
       
    }   	

Type-limitation Caveats:

In various cases, 2nd, 3rd and 4th parameters... getters, rootState and rootGetters cannot be explicitly type-checked to anything else at compile-time, due to the way modules are dynamically initialized in Vuex. (rootState and rootGetters appear to be impossible to detect at compile-time, for obvious reasons...). Use RTTI scafolding instead to be able to check that your assumed types are wired correctly.

However for 2nd parameter getters, if IModule/VModule local class context has `@:namespaced` metadata (a recent Vuex feature with namespaced modules...), type-completion can still be done by macro as the module will always be registered as a native Vuex namespaced module, so the Getter type fields can be dynamically derived based on the current local module class context itself. However, this will only work for getter functions declared within the IModule/VModule class itself. 

Modules classes with `@:namespaced` metadata can include external `@:getter` class-based fields to add additional getter methods (HaxeVX only feature..), but the matching getter fields will not be found in 2nd function parameter of "getters" (ie. no type-hinting, due to field name string naming convention (illegal var characters) that won't play nice with the Haxe compiler. Note that this limitation might change in the future, but for now, it is what is.).

If you annotate your IModule/VModule class with `@:root`, the class is deemed ONLY to be allowed to be used under a given VxStore as a set of pure getter functions only (for `$store.getters`), and will not work as a Vuex module!
All other metadata like `@:namespaced`, `@:module`, `@:mutator` `@:getter`, `@:action` are disallowed and no longer applicable. Your getter functions can only accept 2 parameters at the most, but the 2nd parameter will always be typed to `this` class (ie. the current local class context).



Within `IMutator<S>` classes
---------------------------

    public function setSomething(state:{macro-checked against S}, ?>payload??) {
       
    }  	


Within `IAction<S>` classes
---------------------------

- `IVxContext` is the base interface with the basic store `commit` and `dispatch` functions.
- `IVxContext1 extends IVxContext` supports additional `S` type parameter for current context state.
- `IVxContext2 extends IVxContext1` supports additional `G` type parameter for current context getters (if `@:namespaced`) or it'll refer to the root store getters (if not `@:namespaced`).
- `IVxContext3 extends IVxContext2` supports additional `RS` type parameter for root state.
- `IVxContext4 extends IVxContext3` supports additional `RG` type parameter for root getters. Only allowed in  `@:namespaced` modules.

examples:

    public static function doSomethingVerySimple(context:IVxContext, ?>payload:???) {}  	

    public static function doSomethingReferCurState(context:IVxContext3<S>, ?>payload:???) { }  	

    public static function doSomethingComplex(context:IVxContext3<S,G,RS>, ?>payload:???) {}  	

    // IVxContext4 is considered a valid declaration type if the IAction class is marked as @:namespaced.
    public function doSomethingNamespaced(context:IVxContext4<S,G,RS,RG>, ?>payload:???) { }   


Type-limitation Caveats:

`G`, `RS`, and `RG` cannot be explicitly typed-checked to anything at compile-time. Use RTTI scaffolding to validate you are coding against the correctly assumed types.

As of now, I don't intend to have the compiler check whether you made an expression that sets something on a `context.state` or `context.rootState`. 
(Only Vuex in runtime dev mode will be able to detect this if you accidentally mutated the state while running an action handler, ie. you should commit mutations instead).
Technically, it may be possible (but RATHER hard) for the compiler AST macro to detect if you "accidentally" set something on `context.state=`/`context.rootState=`, espcially if you do so through other var declarations so the expression can't be detected explicitly? Anyone up for such a challenge?