## Call bound functions 
1. build with --binding option
2. insert missing bound functions with string, etc...
3. insert missing JS functions into adaptedImport{env: HERE} 

## General limitations
- Function without binding like simple `add` can be called in WASM
- Calling JS Functions with binding (passing String values, objects, etc.) in WASM causes `ReferenceError: Cannot access 'memory' before initialization`
- If one uses --binding option (for passing String/Object), JS glue code will be generated automatically. Therefore, the glue code may also be replaced for instantiation of WASM not only `.wasm` files (depends on changes in WASM). Therefore, updating/replacing WASM maybe costly, especially, for wireless updates.
- Calling single JS-package methods from WASM is difficult, since passing object and managing scope of instances between JS and WASM are complicated.