---
name: emscripten-wrapper-functions
description: >-
 Creates C++ wrapper functions to handle complex signatures and unsupported types when binding with Embind. Use when functions take raw pointers, use out parameters, or require type translation (e.g., `char*` to `std::string`).
---

# Crafting Wrapper Functions

Gotchas and best practices for handling complex function signatures and unsupported types in Embind.


## Triggers
*   User encounters Embind errors when binding functions with raw pointers as arguments.
*   User needs to support out parameters (if a function returns void but fills a pointer argument with data).
*   User needs to handle types that Embind doesn't automatically convert (like char*, int*, float* or double*).

## Rationale
Embind does not support raw pointers like `int*` or `float*` as function arguments out-of-the-box because it cannot manage their lifecycle. Wrapper functions bridge the gap by accepting high-level C++ objects (or references) and translating them to the raw pointers expected by the underlying C/C++ API.

## Dependencies
* [IMPORTANT] Requires reading `emscripten-wasm-buffers` skill to handle unsupported types (int*, float*, double*, a Struct*).

## Instructions
1.  **Create the Wrapper Function**: Do not modify original function. Write a C++ function that acts as a bridge.
   ```cpp
   // Original functions
   void compute_data(int* out_data, char* input_str);
   char* return_some_data(int index);

   // Wrappers
   void ComputeDataWrapper(WasmBuffer<int>& buffer, const std::string& input) {
    compute_data(reinterpret_cast<int*>(buffer.GetPointer()), const_cast<char*>(input.c_str()));
   }
   std::string ReturnSomeDataWrapper(int index) {
    char* result = return_some_data(index);
    return std::string(result);
   }
   ```

2.  **Handle Struct Pointers**: If the function expects a struct pointer, create a wrapper that takes a reference to your class wrapper (see `binding-wrapped-classes`).
   ```cpp
   // Original
   void process_struct(MyStruct* s);

   // Wrapper
   void ProcessStructWrapper(MyStructWrapper& w) {
    process_struct(w.get());
   }
   ```

3.  **Bind the Wrapper**: Always bind the wrapper function instead of the original function to ensure JS gets a usable API.
   ```cpp
   emscripten::function("computeData", &ComputeDataWrapper);
   ```

## Mandatory Pattern for Out Parameters
- Original: void func(Type* out_param)
- Correct wrapper: void Wrapper(WasmBuffer<Type>& out_param)
- JS calls: func(buffer) // buffer is pre-allocated by JS
- WRONG: std::vector<Type> Wrapper() - this changes the signature!

## Rules & Guardrails
- **NEVER:** Modify the original function signature to accommodate Embind limitations.
- **NEVER:** Create WasmBuffer parameters in the wrapper function, as this should be sent from JS. The wrapper should only handle the translation to raw pointers.
- **ALWAYS:** Try to keep the wrapper signature as close to the original as possible, only changing types that are necessary for JS compatibility.
- **ALWAYS:** Create a separate wrapper to preserve the integrity of the underlying API and maintain clear separation of concerns.
- **ALWAYS:** Bind the original function if its signature is already compatible with Embind type conversion.
