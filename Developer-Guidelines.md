# Language Flavor

ES2016 flavored for React development with export syntax extensions is used in NFF packages. In Babel terms, this is:

    {
      "presets": ["es2016", "react"],
      "plugins": ["babel-plugin-syntax-export-extensions"]
    }
 
# Imports and Exports

ES6 Modules are used for module definitions.

`export default` is used only when a module has a single meaningful thing to export (e.g. a Class); otherwise named exports are used.

## Within a package
* importing is done using relative paths, directly referring to the module in question.

## Public API of a package
The only visible (i.e. import-able) parts of a package are its exports from the package's main module. It is not allowed to import a module from another NFF package using a direct file reference. i.e.

    import {ui} from 'girders-elements'; // ok
    import ui from 'girders-elements/ui'; // not ok
    import X from './elements/x'; // ok, within girders elements

# Versioning Scheme

We use [semantic versioning 2.0](https://github.com/netceteragroup/girders-elements/wiki/Developer-Guidelines). 