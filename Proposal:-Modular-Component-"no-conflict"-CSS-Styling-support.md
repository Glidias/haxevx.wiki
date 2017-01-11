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
           // my own component-specific grid-framework  style that won't conflict with vanilla Bootstrap, etc.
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

The generated Haxe css/scss file(s) will be located somewhere in the file system where it'll end up running through a gulp pipe process that will perform the following conversion:

CONVERSION: It'll replace all opening/closing instances of `@include v-namespace('...') {}`'s inner body in any SCSS/CSS file with prefixed CSS classNames instead.

The 2 utilities (which should come in useful) are:

- https://github.com/icodeforlove/balanced.js - Balanced.js (to find and replace `@v-namespace {}` blocks)
- https://www.npmjs.com/package/sass-class-prefix - SASS Class prefix (to find and replace all class names with their prefixed versions)

____

By using the above processes, end-users can also easily customize the Component skins within different parts of their site/app's CSS/SCSS. For example, in SCSS:

    #my-home-page {
       .splash-container {
           @include v-namespace($v-component-a) {
              .listitem {
                  background-color:#33141F;
              }
           }
       }
    }

To prevent real-time SCSS Intellisense from complaining of any errors (eg. like in Visual Studio), a stub @mixin v-namespace($prefix) { @content; }` can also be created beforehand as a placeholder to avoid error complains from your IDE during development.

Additionally, the conversion process should be smart enough to be able to name-space class declarations recursively via nested `@include`s.. For example:

    #my-home-page {
       .splash-container {
           @include v-namespace($v-component-a) {
              .listitem {
                  background-color:#33141F;
              }
              @include v-namespace($v-component-b) {
                  .listitem {
                      background-color:#aabbcc;
                  }
              }
              .listitem-k {
                 background-color:orange;
              }
           }
       }
    }

Resolution of prefix-addition replacements could occur recursively in a depth first manner for the stack (deepest entry first). Once prefixed, it should not be prefixed again.  Thus, only prefixing of classes should be only localised within each `v-namespace` block.

Working on the conversion is being drafted:

PIPE from Src:

1. Strip comments: https://www.npmjs.com/package/strip-comments
2. Conversion draft: https://jsfiddle.net/b3no3sko/10/

_______

Gulpless SCSS: (ie. pure SCSS compile solution)

ANother way without having to rely on `@include v-namespace` pipe replacements, is to simply do manual prefixing of all '.className' declarations under the given relavant nested component via the variable names (albeit, this will be prone to typos...., as you can see below):

	#my-home-page {
	  	.splash-container {
	       	$v_: $v-component-a;
	       	.#{$v_}listitem {
	           	background-color:#33141F;
	      	}
	           $v2_: $v-component-b;
	           .#{$v2_}listitem {
	               background-color:#aabbcc;
	           	}

	       	.#{$v_}listitem-k {
	          background-color:orange;
			}
		}
	}

Obviously, multiple namespace blocks hook to perform localized pre-processing within the SCSS file (before actually compiling SCSS) would be good. It would also allow for an easy way to extend SCSS functionalities with native Javascript by linking any content chunks within specific `@include` blocks to specific replacement operations (not that i'm aware of any compile-time AST macroing support for SCSS??).