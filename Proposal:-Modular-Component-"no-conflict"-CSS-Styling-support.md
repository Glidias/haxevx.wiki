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

The generated Haxe css/scss file(s) will be located somewhere in the file system where it'll end up running through a gulp pipe process that will perform the prefixing of class names.

The library to use alongside with this would be:

https://github.com/Glidias/gulp-v-namespace/

https://github.com/Glidias/v-namespace/

Of course, this would require an accompanying configuration file to define namespaces (if you need to) for a given suite of modular component classes.

## Namespace generation spec. 

Define an object with key/value pairs for configuring your class/package namespaces for components (and their quick-variable reference naming conventions..). This would likely be stored in a seperate JSON file. It will influence whether the compiled components classes will be using namespaces, and will generate a reference variable list of all the generated namespaces for end-users.

Key:

- _`ClassName`_ or `*` or `**`: Applies namespace to a class/given set of classes. Listed in order of priority, earlier ones (being more specific) taking precedence over the subsequent ones (eg. `ClassName` has highest priority).
- _`package.*`_: Only involves current classes under package (immediate children of package).
- _`package.**`_: Recursively involves all classes under package. (children and descendents of package) 
- _`package`_: To set a namespace for given package (passively assigned).

Value:
- `^` Uses the available (passively assigned) namespace starting from current package (if current key is a Class) or starting from parent package (if current key is a Package) and searching for nearest available parent package that has such a namespace.
- `${hash}` - Token to generate a numeric (or may include letters) hash to give a "random" id. For namespacing conventions, (ie. no numbers allowed for first character), if hash token is applied in front, it'll prepend a `v` character beforehand to avoid the chance of numbers appearing as first charcter in namespace. The hash is generated from the full package path.
- `${className}` - Token to generate class name as snakecase-lowercase-letters.

### Example config

	// Defines namespace generation config
	{	
		"haxevx":"vx-",
		"haxevx.components.**: "^",		// will equate to "vx-"
		"haxevx.examples": "vxe-"		
		"haxevx.examples.path.BSpec": "^",		// will equate to "vxe-"
		"haxevx.components.proxy.SpecificClass": "${className}-${hash}-",
		"haxevx.components.proxy": "contenter${hash}-"
		"haxevx.components.proxy.AnotherClass": "^"  // will equate to "contenter${hash}-"
	}
	
Conventions:

Certain characters like `-` are disallowed as first character.

### Generated Results

Will be another set of key value pairs in JSON format for variable reference assignments to each generated namespace.

	/*
	  namespace variables results
	*/
	{
		"v-shortestClassOrPackageName-auto-generated": "resultingNamespaceGeneratedForClass"
	}

If a class/package key has a unique namespace defined for himself in the config (ie. not applied with `^`, `*` or `**`), it will use it's class/package name as the basis for the newly auto-generated key reference variable. However, you could adjust the config to define your own custom variable key instead (as an Object-based `{key??:, value:??}` value)

	// Defines namespace generation config
	{	
		"haxevx": {key:"hvx", value:"vx-" } ,
		"haxevx.components.**: "^",		// will equate to { "hvx": "vx-" } in output
	}
	
For the variable key, Only the `${className}` token is usable. `${hash}` cannot be used (for obvious reasons, since the variable key is meant to be "meaningful").