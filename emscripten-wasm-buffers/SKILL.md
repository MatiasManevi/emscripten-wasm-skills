---
name: emscripten-wasm-buffers
description: >-
 Architectural blueprint for a zero-copy WasmBuffer<T> template to bridge large
 arrays between C++ and JS using Embind.
---

# Managing WASM Buffers

## Triggers
*   User needs to support function with out parameters.
*   User needs to handle types that Embind doesn't automatically convert (like char*, int*, float* or double*).
*   User needs to optimize performance by eliminating heap-to-heap copying.
*   User encounters Embind errors when binding functions with raw pointers as arguments.

## Rationale
These are intended to be used as "out parameters" where JS allocates and passes a buffer to C++ for filling, or for returning large arrays from C++ to JS without copying.

## Implementation Blueprint

### 1. Class Structure: `WasmBuffer<T>`
Implement a template class `WasmBuffer<T>` with the following internal logic:
* **Storage**: A private `std::vector<std::byte> bytes_` member to hold raw data.
* **Primary Default Constructor**: Public, accepts `int element_count`, calls `Resize`.
* **Factory Method**: `static WasmBuffer<T> FromArray(const emscripten::val& array)`.
   * **Conversion**: This method must use the utility function `convertJSArrayToNumberVector<T>(array)` to create a temporary C++ vector.
   * **Initialization**: Resize `bytes_` to match the temporary vector's byte-size and `memcpy` the data into the internal storage.
* **Memory Management (`Resize`)**:
   * Calculate size as `element_count * sizeof(T)`.
   * To release memory when count is 0, use the `std::vector::swap` trick with an empty vector to force deallocation. Do not bind.

### 2. Accessors & View Logic
* **GetPointer()**: Return `uintptr_t` of the `bytes_.data()`. This is used for passing raw addresses to C-style functions. Do not bind.
* **GetElementCount()**: Return `bytes_.size() / sizeof(T)`. Bind.
* **GetView()**: Return an `emscripten::val` containing a `typed_memory_view`. Bind.
   * **Crucial**: You must `reinterpret_cast<const T*>(bytes_.data())` within the view constructor so Embind maps the byte-stream to the correct TypedArray type (e.g., `Float32Array`).
* **Zero()**: Provide a utility to `memset` the buffer to zero. Do not bind.

## MANDATORY: Always use when
- Function has out parameter (e.g., void foo(int* out))
- Function fills a pointer you provide

## DO NOT
- Return a vector instead of using WasmBuffer out parameter
- Change the function signature
