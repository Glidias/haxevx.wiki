### Supporting modular "no-conflict" Vue component CSS styling

When using a "Full build" flag, the HaxeVx buildComponent() compile-time macro will also generate a single css/scss file consisting of all built components with their css stylings (if any, defined within their class metadata) combined. But in order to scope it in a full-proof manner that will absolutely have ZERO chance of conflicting with any other CSS className styles (that may not be namespaced), it'll ensure that all '.className(s)' within the component itself have their own unique prefix namespacings included in by wrapping the entire component css content with a special pre-processing bracket zone per component.

     @include v-namespace('someUniqueId24251-') {
       .component-a { 
         border:1px solid blue;
       }
       .component-a .listitem { 
         background-color:green;
       }
       .col-md-8 {
           
        }
     }

and any Template() root class string references or Render() syntax references will have the respective prefix namespace prepended to all .className(s)' within the component at compile-time, assuming some conventions are to be followed (this has to be worked out, hmm..).

Another variable reference file .scss will be generated. Within equivalent `v-json` comment blocks that may be referenced as well if needed (by Javascript engines).

    $v-component-a: 'someUniqueId24251-';

    /* v-json
       {
          "v-component-a": "someUniqueId24251-";
       }
    */
__________

The generated Haxe css/scss file(s) will be located somewhere in the file system where it'll end up running through a gulp pipe process that will perform the following conversion.

The library to use alongside with this would be:

https://github.com/Glidias/gulp-v-namespace/

https://github.com/Glidias/v-namespace/