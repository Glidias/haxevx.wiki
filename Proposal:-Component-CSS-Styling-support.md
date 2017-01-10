### Supporting Vue component CSS styleing

When using a "Full build" flag, the HaxeVx buildComponent() compile-time macro will also generate a single css/scss file consisting of all built components with their css stylings combined, ensuring that all default root class component .className selectors have unique suffix namespacings appended.

     .component-a-x22arawru822 { 
       border:1px solid blue;
     }

and any Template() root class string references or Render() syntxax references will somehow "magically" have the namespaces appended to the root component class identifier at compile-time.

____

//  Optionally, if using scss or some form of supported styling language format that supports variable namings, it will also add additional variables that can be referenced by end-user. This may exist in ANOTHER FIle that is specifically .scss format or something..

    $vue-component-a:'.component-a-x22arawru822';
    $vue-component-x:'.component-x-awru2h4728a';

__________

The generated Haxe css/scss file(s) will be located somewhere where it'll end up being listed in your own web build pipeline (whatever pipeline you're using, if any).

// In your own SCSS, reference the component variable and perform your own custom skinning if needed

    #{$vue-component-a} {
       border:1px solid red;
    }

Note that, without SCSS however (or some means of referencing variables), custom skinning may be hard, or may require manual copying+pasting of "ugly"" vue component ids. However, i can't imagine anyone not using something other than vanilla CSS in production contexts. 

Nevertheless, something integrated into Haxe (to transpile ANY given designated style syntax format to plain CSS, would be great to have). Also, this would be necessary in the event you are creating/porting over multiple component classes, particularly from 3rd parties, with different style formats).