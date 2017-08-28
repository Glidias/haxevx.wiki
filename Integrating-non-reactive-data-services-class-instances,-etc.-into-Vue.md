One approach i've been using so far (sort of like singleton/local services or lazily instatiated stuff..) is to resort to a public computed property that will lazily instantiate/look-up something and store it in a nested private reference on the vue instance context if not yet found. For singletons/globals, you can simply return the value directly via a global service locator or DI-reference-container or something....

    override public function Data():T {  
        return {
              // .... my stuff
             _private: {   // locally stored private services
 
            }
         }
     }
 
    @:computed function get_someService():SomeService {  // ie. in plain JS...  computed: { someService: ... }
       // note: _vData is refering to "this.$data" in plain JS.
        return ( _vData._private.someService!= null ?  _vData._private.someService:  ( _vData._private.someService= new SomeService() )  ) ;
    }

    @:computed function get_globalService():GlobalService {  
        return GlobalService.getInstance();
    }

Remember that underscored properties can only be accessed by through the `this.$data` reference in Vue, and not through `this`. Having an underscored property will *still* make that property reactive (from what i remembered,). The key is to initialize the private field on the Vue data object only latter on,
 (such as during Created() lifecycle hook),  so that Vue will not reactively detect such fields at all during initialization.   

However, if these references are referenced by the template at the start, it might be a problem, unless you block off rendering with `v-if` until latter on since those private references need to be initialized first before the template renders.  Thus, using lazily instantatied computed storage/retrieval seems like a good way to avoid such complications, and, you get the caching with computed getter to some service. Do be warned that such fields are obviously non-reactive, though, so don't expect Vue to detect changes on such lazily instantiated _private fields.

One way is to use a watcher for `currentServiceId` in order to dynamically instantiate service lookups on demand. Then, there can be computed property like `currentService` to retrieve the service accordingly.

    override public function Data():T {  
        return {
              // .... my stuff
              currentServiceId: ""
             _private: {   // locally stored private services
                 serviceLookup: { 
                     // to be lazily instantaited dynamically
                     // namedService1: ....
                     // anotherNamedService: ....
                  }
            }
         }
     }

    @:computed function get_currentService():CoreService {
        return untyped currentServiceId[this.currentServiceId];
    }

    @:watch function watch_currentServiceId(newValue:String, oldValue:String):Void {
        //  set up any services on demand, teardown any old services if needed
    }