---
name: emscripten-wrapped-classes
description: >-
 Encapsulates C++ structs in wrapper classes before binding them with Embind. Use when exposing large C++ structs to JavaScript to avoid serialization overhead or manage raw pointers safely.
---

# Binding Wrapped Classes

Gotchas and best practices for exposing C++ structs to JavaScript via Embind by using wrapper classes instead of direct bindings.

## Triggers
*   User wants to bind a large C++ struct to JavaScript.
*   User wants to bind a C++ struct with complex field types to JavaScript.
*   User needs to manage the lifecycle of raw pointers within a struct safely.

## Dependencies
* [IMPORTANT] Requires reading `emscripten-wasm-buffers` skill to handle unsupported types.

## Rationale
Directly binding structs with `value_object` triggers a copy of all fields every time the object crosses the boundary. A wrapper class holds a pointer to the struct and exposes fields lazily via getters/setters, avoiding copies.

## Instructions
1.  **Define the Wrapper**: Create a C++ class that wraps the raw struct.
   ```cpp
   class MyWrapper {
   public:
    MyWrapper() : data_(new MyStruct()) {}
    ~MyWrapper() { delete data_; }

    // Expose fields via methods
    int GetValue() const { return data_->value; }
    void SetValue(int v) { data_->value = v; }

    MyStruct* get() { return data_; }
   private:
    MyStruct* data_;
   };
   ```

2.  **Bind the Wrapper**: Use `emscripten::class_` to bind the wrapper, not the struct.
   ```cpp
   emscripten::class_<MyWrapper>("MyWrapper")
    .constructor<>()
    .property("value", &MyWrapper::GetValue, &MyWrapper::SetValue);
   ```

3.  **Handle Lifecycles**: Ensure the wrapper manages the allocation and deletion of the C struct to prevent memory leaks or double-frees.

## Rules & Guardrails
- **NEVER:** Modify the original struct to accommodate Embind.
- **ALWAYS:** Create a separate wrapper to preserve the integrity of the underlying API and maintain clear separation of concerns.
