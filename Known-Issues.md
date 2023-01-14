## Call bound functions 
1. build with --binding option
2. insert missing bound functions with string, etc...
3. insert missing JS functions into adaptedImport{env: HERE} 

## General issues
- Function without binding like simple `add` can be called in WASM
- Functions with binding (passing String values, objects, etc.) cause ReferenceError: Cannot access 'memory' before initialization  