Status: **Not started**

# Design Doc: HaxeVx mixins for VueJS

A design doc on how to go about supporting VueJS mixins specifically for HaxeVx, while keeping full compile time type-safety and developmental typehinting! Also supports a native runtime JS version (but without the compile-time type-safety or developmental type-hinting), for JS-users that don't use Haxe!

Basic outline
---------------------------

Assuming that no runtime custom merge strategies are being used, (ie. stick to VueJS conventions), then full type hinting will actually be possible through the macros (though it might be a good option to allow them to set `false` on the mixin directive to disable typehinting field generation and go fully dynamic. A proposed possible format is to apply compile-time `@:mixin` metadata to your V(x)Component class implementation as follows, supplying a plain object definition for the 1st parameter:

Mock example (**NOTE:** this mock is an illegal mixin example despite having correct syntax. See next section on **"What kind of mixins are supported?"** which imposes certain type-safety/coherancy rules regarding mix-ins ) :

	@:mixin({
         // direct mixins via infering of field type
		_: PaginationOf.gotoNextPageMethod,	
		_: PaginationOf.gotoPrevPageMethod,
		_: AnotherClass.someFieldGetter,
		"customMethodFieldName": AnotherClass.gotoNextPageMethod,

         //  mixin vuejs context specifics
		data: PaginationOf,  
		computed: [PaginationOf.someField, PaginationOf.someField2, AnotherClass2],	
		methods: {	
			_: PaginationOf.someMethod,
			_: PaginationOf.someMethod2,
			"customPropertyName": SomeClass.someMethodName
		},  
		props: [PropsSetA, PropSetB.field1, PropSetC.field2, PropSetD]
	})

You can automatically mixin an entire class' data, computed, methods, props, etc. by simply stating out the class definition without any adjoining property access on the given class for a given `computed/methods/data` key. (like in `data` as shown in example). 

For mixing-in of `data` however, if the class requires manual instantation due to specific constructor parameters, you can instantiate them via the new keyword instead of simply stating out the plain class definition (otherwise, an attempt to auto-instantatiate without supplying any constructor parameters will be done). Besides direct instantation (especially for typedefs), you can use a static function factory method call with a return data type signature, and pass in any constant parameters (if required) into the static function call that can be resolved at macro time.  For untyped anonymous data objects, some form of infering of field types via macro may still be possible....given the field values.

Non literal keys on objects (ie. those not enclosed in quotes) represent the standard keys for Vue component options that can be mixed in accordingly such as `computed`, `data`, `props`, etc..

If there is a given property access, then the macro will only attempt to fish out that field only from that given class. Thus, you can do partials in this manner. If mixing-in through an object instead of an array, using the `_` as a key will use the original field name, but using a literal `"customFieldName"` will use a custom field name for that given partial reference. 

Typehinting is available via possible generation of plain `var fieldName(default, default/never):Type` fields on your local V(x)Component class implementation, since  you will fishing out actual fields from actual classes or typedefs, etc.  (but without needing their Expr implementations), just their type signature and field name. Do note that for method to be mixed in,, the class may need to incorporate a IBuildlisted marker interface to allow macro recording of function build field argument signatures, as I can't seem to find a way to easily and remotely retrieve function arguments otherwise.

As per convention, if the existing V(x)Component  class implementation already has such a field, it will not attempt to mixin those fields. Some warnings will be shown if a particular field explicitly requested in mixins is already declared in the V(x)Component class.

Another possible flag option for the mixin directive could allow Haxe to internally assert at compile time:  no duplication of fields across all attempted mixins regardless, or could auto-namespace them for you to avoid naming conflicts.

Since it's compile-time metadata, you can just use multiple `@:mixin` metadata directives to mixin multiple object definitions accordingly. Each `@:mixin` directive (in the respective order) represents an individual mixin entry in the native VueJS `mixins` array.


What kind of mixins are supported?
---------------------------------------
There are some further rules regarding mixins that limits what you can/cannot mix into into your HaxeVx  component classes to ensure type-safety and coherancy. The HaxeVx compile-time macro will ensure these rules are followed. Below are the following kinds of mixins that are supported.

### Pure data/props only mixin

Entire/curated set of data/props (ie. all or individual fields of them derived from class/typedef instances) can be imported in, without overwriting any currently used/mixed-in data/props fields (by ignoring those conflicting fields and not importing them).  This works similar to VueJS conventions.

Note that individual property fields that start with an underscore `_` will not be mixed in using this method ( as Vue cannot proxy in those properties into the native Vue instance).

If you are referencing this mixin through a class, any derived methods/getters/setters within such classes are ignored and will no longer be allowed to be imported in. To do so, you must mix in the entire class as described below the next approach.

### Entire class mixin

All derived props, data, computed and methods found within the class must be included in fully (whether public or private). Partials are not allowed as potential dependencies between the class fields within a single class instance, demands all fields to be included in to ensure logical safety. If the class contains any instance-based fields that with an `_` underscore character,  it cannot be mixed in using this method since Vue cannot proxy in fields starting with underscore. Alternatively, use class `data` module mixins for such a case.

### Class mixin as `data` module

You can mix-in an entire class as a data module instance whose entire set of public fields can optionally be accessible through `_vmData.moduleName...` (in HaxeVx) or `this.moduleName....` which is also compatible with string-based templates, where `moduleName` refers to a custom module data field name you wish to use to access the underlying data. Alternatively,   you can leave out `moduleName` as blank  and the module will be treated as a "root" module mixin, with all it's class instance fields mixed into the root `_vmData`/`this.$data` definition itself so you can access those public properties directly through the vue data without accessing it through a module name. However, take note that the entire set of class instance field names (both private and public) found within the entire set of mixed-in classes cannot conflict. If they do, you have to namespace a particular module with a custom module name, in order to avoid such field name conflicts. It's possible for multiple modules to share the same module namespace, so long as their field names do not conflict. 

Using this method, local V(x)Component methods and computed getters/setters will be auto-generated to proxy into the underlying data reference's public fields, ignoring private fields ( by default), unless stated otherwise.. Also, properties whose names start with `_` underscore, whether public/private, will never be included in the local accessible `this` mix, as Vue cannot proxy properties starting with `_` underscore ( actually, this can be circumvented via explicitly defining that underscored  field to be mix-in). Additionally, such properties (so long as it is public) can still be remotely accessed through the module's data namespace field ( if any), or through the `inline var _vmData(get, never):{anon macro generated}` helper access field for strict-type accessing vue data formed due to mixed-ins at root level.

With modules, you can mixin partials of it (ie. not the entire class) instead of having to mixin everything into the `this` local context.

You can mixin multiple modules of the same class with different namespaces to uniquely identify them. Any mixed-in local generated V(x)Component methods and computed getters/setters into the `this` context, will have to be namespaced prefixed as well for such a case.

On a technical note, if multiple classes being mixed in share the same namespace, then the macro must also generate a new native JS instance dynamically behind the scenes that merges their prototype fields into a single instance context, besides also calling their factory-initialization/constructor methods in the correct order for that given mixin instance. Additionally, on HaxeVx's end, anonymous typedefs will have to be macro-generated for each namespaced field that also happens to be shared by multiple classes ,through the root `vmData:{anon macro-generated typedef}` accessor.

### Static class field mixins

You can mixin any full/partial set of static class fields (static class methods/getters/setters, and even static properties) as either methods or computed getters/setters into your local Vue instance. HaxeVx will generate local functions/getters/setters to proxy into the actual Static class reference to perform such static (read/write) operations  within the static class context. Since the context is static, such values (being set or retrieved) will be shared among all other components globally. Take note, however, that that any static values retrieved from such mixins will NOT be reactive. HaxeVx will ensure any static-generated computed getters to non-inlined static values, will automatically have their `lazy` flag set to `lazy:false`, to avoid the case of static values from being frozen permanently due to referencing non-reactive static data via a computed property. However, setting a static value will NOT trigger a re-render on a Component refering to such static properties unless you had somehow invoked a re-render of that component through other means. Also remember that computed properties linking to inlined static variables will NEVER refresh themselves especially since the computed properties will remain `lazy` for such inlined cases, even if the component re-renders. Generally, it's best to use static class field mixins solely for unchanging data or stateless operations.

### Mixing in V(x)Component classes

Mixing in a HaxeVx Component class is similar to mixing in an entire class itself. Any `@:mixin` directives within the V(x)Component class being mixed in are ignored. Instead, what is considered for mixing in are: the primary explicitly defined `D` and `P` type parameters for the mixed-in class, and the accompanying methods that exist in the V(x)Component class being mixed-in. If there is a given store type `S` for a VxComponent being mixed-in, you also must have include a matching `S` data type locally as well (thus requiring you to also use a VxComponent class for mixing in..). So, VxComponent can mix in  both VxComponent (of matching/compatible `S` type) and VComponent, but a VComponent can never mix-in a VxComponent.
_______
### Auto-Generated mixin anonymous typedef method/property helpers

When new prop fields or data fields are generated as a result of mixins, the  following public static helper methods will appear to make it easy to self-declare such properties with strict typing.

	public static inline function declareProps(props:{macro-generated anon typedef for props}) {
	   return props;
	}
	public static inline function declareData(data:{macro-generated anon typedef for data}) {
	   return data;
	}

In fact, this could be included in all V(x)Conponent class implemtations by default, except that the returned data type might/might not be anonymous, depending on the presence of mixins.

And also for strictly typed mixed-in data access:

	inline var _vmData(get, never):{/*macro-generated anon typedef for data*/}
	function get__vmData():{/*macro-generated anon typedef for data*/} {
		return untyped __js__("this.$data");
	}


Pure JS/None-Haxe version of HaxeVx style mixins?
----------------------------------------
An equilavent runtime-based Pure JS (non-Haxe-dependant) mixin utility adopting the above convention/rules can also be done, allowing one to compose mixins with the above approaches, but instead of compile-time macros, infer the nature of JS objects through runtime reflection of property field names and descriptors. The JS mixin utility will structure the mixins in VueJS format, checking for conflicting field names and such, providing any errors/warnings at runtime accordingly. 

With a runtime utility as such, it allows one to use/code platform-agnostic stuff entirely in plain JS, Typescript, or Haxe without having to explicitly target VueJS platform or write code that has to be tested on VueJS platform only. The result? Better/testable standalone portable code without an explicit dependency on VueJS.