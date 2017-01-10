Welcome to the haxevx wiki!

Guides for:

### Vue:

https://github.com/Glidias/haxevx/wiki/Vue---HaxeVX-Draft-version-guide

### Vuex:

.....

### Overview of features:

- Automatic mixing-in of typed Props and Data (classes/typedefs) fields into your Vue instances with full type-safety during development. eg. `class MyComponent extends VComponent<DataTypeDef, PropTypeDef>`. Unlike regular VueJS, mixed-in fields in HaxeVx can be accessed locally on the Vue instance with full strict-typing.

- Unlike Typescript decorators, all HaxeVx metadata (if any), in components, are compile-time metadata only used to facilitate the generated code. There is no further iteration processing done at runtime beyond calling a single automatically-called macro-generated function that initializes all pre-compiled component options to Vue already.

- Fully strict typed access on `$data` reference as well.

- Comprehensive Vue-specific compile time type/reference/convention checking is involved in the macro compile process (eg. ensuring any watcher field links are spelled-correctly to an existing computed/data/prop field in the Vue instance, ensuring your Vue component prop fields are non-public, etc.). 

- Vuex: A library/scheme in Haxe that provides fully type-safe commit/dispatch payloads and reduced boilerplate in linking up your actions/mutations/getters.