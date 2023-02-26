## Call bound functions 
1. build with --binding option
2. insert missing bound functions with string, etc...
3. insert missing JS functions into adaptedImport{env: HERE} 

## General limitations
- Function without binding like simple `add` can be called in WASM
- Calling JS Functions with binding (passing String values, objects, etc.) in WASM causes `ReferenceError: Cannot access 'memory' before initialization`
- If one uses --binding option (for passing String/Object), JS glue code will be generated automatically. Therefore, the glue code may also be replaced for instantiation of WASM not only `.wasm` files (depends on changes in WASM). Therefore, updating/replacing WASM maybe costly, especially, for wireless updates.
- Calling single JS-package methods from WASM is difficult, since passing object and managing scope of instances between JS and WASM are complicated.

## Compatibility between AssemblyScript and Rust
Both language AS and Rust can be compiled into WASM. However, there are the following problems that makes replacement of Wasm binaries complicated. 
- Generated JavaScript gluecodes by compilers are different. (For example, AS compiler generates only one file for this code, but `wasm-pack` for Rust creates multiple files.)
- AssemblyScript does not require original JavaScript code but Rust needs source code due to error by `wasm-bindgen`. AS allows for importing JS functions just with names. (Maybe, disabling this alert possible?)

The current way of using rust instead of AssemblyScript is in the following:
1. Add `Cargo.toml`, `Cargo.lock`, and source codes to the source project that uses AssemblyScript.
2. Implement in Rust with wasm-bindgen macro and adjust file passes.
3. Execute `wasm-pack build --target web` and create WASM.
4. Modify main code of NodeJS project (usually named `index.js`).   