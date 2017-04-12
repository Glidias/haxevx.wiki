If not using a JSX implementation, Vue string template linter is an alternative for strict-typed compile-time checking:
 
- Under attributes `v-=""` or `:=""`  replace any $$store with store, or $store with store
- ignore any $$blahblah cases
- establish "v-for" context variables (within range), and convert it to haxe statement binding.
- Check regular v-attribute bindings: `v-=""` or `:=""` conventions  , excluding v-for cases.
- Save bindings somewhere in class for strict-type-checking

find a place to dump these binding references for the sake of typechecking against compiler



Convert HTML to xhtml.??
Parse as XML.