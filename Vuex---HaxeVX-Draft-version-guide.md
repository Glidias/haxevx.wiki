# Vuex - HaxeVX User Manual

This manual assumes you are already familiar with Vuex https://vuex.vuejs.org/en/ , and only covers the differences of using HaxeVx for Vuex, compared to using regular Javascript for Vuex.

## Defining your Vuex Store `VxStore<S>`

`VxStore` is a Haxe class-based version of  your `Vuex.Store` store definition (ie. the `storeOptions` to be used in `Vuex.Store(storeOptions)` ). It consist of autobuild macros to reflect the necessary store properties to `Vuex.Store` constructor, given the necessary compile-time metadata-annotated class fields and field-naming conventions as described below.

### Defining Mutations `IMutation<S,RS>`

### Defining Actions `IAction<S,RS>`

### Defining Getters `IStoreGetters<S>`/`IGetters<S,RS>`

### Defining Modules `IModule<S,RS>`

## Launching your Vuex Store and Vue  `VxBoot`

## HaxeVx-only features 

### Namespace prefix `_` referencing
You can use `IPrefixedState` interface as a helper interface to generate a proper type signature for type-hinting the underscore `_` field under a given store/module state.
