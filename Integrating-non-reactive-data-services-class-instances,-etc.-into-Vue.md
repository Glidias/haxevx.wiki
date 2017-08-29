One of the key issues with Vue in general (whether in plain JS or Haxevx), particularly when working with object-oriented codebases that aren't plain objects, is for Vue to modify whatever `Data()` you have passed in in order to make it reactive via additional JS getters/setters hookups and automatically detect what properties had changed . Thus, Vue generally encourages seperating any other non-reactive code instances (that you don't want "dirtied") outside of it's vue (view) model itself. 

However, there is a known way to store such data within the Vue data model without making it reactive, (though since it's aren't reactive, there's not so much point in doing so...), so, whether you really need to do so or not, is very much a question you need to answer for yourself. Vue generally reccomends storing such data/service models OUTSIDE of the view/model model itself through other means outside of Vue, like MVVM pattern instead.

One approach i've been using so far (sort of like singleton/local services or lazily instatiated stuff..) is to resort to a public computed property that will lazily instantiate/look-up something and store it in a nested private reference on the vue instance context if not yet found. For singletons/globals, you can simply return the value directly via a global service locator or DI-reference-container or something....

    override function Data():D {  
        return {
              // .... my stuff
             _private: {   // locally stored private services
 
            }
         }
     }
 
    // ie. in plain JS...  computed: { someService: ... }
    @:computed function get_someService():SomeService {  
       // note: _vData is refering to "this.$data" in plain JS.
        return ( _vData._private.someService!= null ?  _vData._private.someService:  ( _vData._private.someService= new SomeService() )  ) ;
    }

    @:computed function get_globalService():GlobalService {  
        return GlobalService.getInstance();
    }

Remember that if you do use underscored properties (ie. like in this example), such underscored properties can only be accessed through the `this.$data` reference in Vue, and not through plain `this.` (ie. the Vue instance itself). Having an underscored property will *still* make that property reactive, though (from what i remembered). Whether underscored or not, the key is to initialize the private field on the Vue data object only latter on,
 (such as during Created() lifecycle hook),  so that Vue will not reactively detect such fields at all during initialization.   

However, if these non-reactive properties are referenced by the template at the start, it might be a problem, unless you block off rendering with a custom `v-if` imperative flag, and only start the render latter on when those private references need to be initialized first,  to avoid null referencing.  Thus, using lazily instantatied computed storage/retrieval seems like a good way to avoid such complications. (Albeit, lazy instantiation/instantation-on-demand also has it's inherant disadvantages).

With `computed`, you get the caching of those returned values. Do be warned that such fields are obviously non-reactive, though, so don't expect Vue to detect changes on such lazily instantiated _private fields if such values do change. Howeer, you can easily pass such computed properties into components in order to inject the necessary prop dependencies into those components.

One way to handle this, is to use a watcher to watch for a reactive property like (eg. `currentServiceId`) in order to dynamically instantiate service lookups on demand or switch between them (again, wathcer isn't necessary if you are retrieving services through other means outside of the Vue itself..). There can be Vue computed property like `currentService` to retrieve the service accordingly through the reactive `currentServiceId` property. ( Take note that the properties *within* each service will still remain non-reactive.

    override function Data():D {  
        return {
              // .... my stuff
              currentServiceId: "",
             _private: {   // locally stored private services
                 serviceLookup: { 
                     // to be lazily instantaited dynamically
                     // namedService1: ....
                     // anotherNamedService: ....
                  }
            }
            currentGlobalServiceId: ""  // global reactive case
         }
     }

    @:computed function get_currentService():IService {
        // better to use Reflect.field(_vData._private.serviceLookup, this.currentServiceId)
        return untyped _vData._private.serviceLookup[this.currentServiceId];
    }

    @:watch function watch_currentServiceId(newValue:String, oldValue:String):Void {
        //  set up any services on demand on 'serviceLookup' and any nested services within services, etc., teardown any old services if needed
    }

    // global reactive case

    @:computed function get_currentGlobalService():IService {
        return MyServiceLocator.get(this.globalServiceId);
    }

