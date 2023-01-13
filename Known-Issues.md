## How can one call bound functions 
- build with --binding option
- insert missing bound functions with string, etc...
- insert missing JS functions into adaptedImport{env: HERE} 

## General issues
- Function without binding like simple `add` can be called in WASM
- Functions with binding (passing String values, objects, etc.) cause ReferenceError: Cannot access 'memory' before initialization  