---
name: emscripten-typing
description: >-
 Enforces strict TypeScript type declarations for Emscripten WASM bindings using `EMSCRIPTEN_DECLARE_VAL_TYPE` and `register_type`. Use when building C++ Emscripten bindings that will be consumed by a TypeScript application, to avoid `any` types in the generated `.d.ts` files.
---

# Enforcing Typings on emscripten::val

Gotchas and best practices for ensuring C++ Emscripten bindings expose rich, strict TypeScript types instead of rendering `emscripten::val` as `any`.

## Triggers
*   The C++ code uses `emscripten::val` for dynamic JS integration but wants to avoid `any` in the TS interfaces.
*   User is building Emscripten C++ bindings for WebAssembly.
*   The resulting WASM module will be used by a TypeScript application.
*   The project generates TS definitions using Emscripten's TS generation (`--emit-tsd` or `generate_ts_defs = "embind"`).

## Rationale
By default, `emscripten::val` represents any JavaScript value. In the generated TypeScript definitions (`.d.ts`), Emscripten maps `emscripten::val` to `any`. This destroys type safety.
By declaring a custom type inheriting from `emscripten::val` using `EMSCRIPTEN_DECLARE_VAL_TYPE` and registering it with `emscripten::register_type`, you can override the emitted type with a precise TypeScript type string (e.g., `"string|number"`, `"number[]"`, or `"string"`).

## Instructions
1.  **Declare the Custom Type**:
   At the top of your C++ bindings file (outside any function, typically in a namespace), use the `EMSCRIPTEN_DECLARE_VAL_TYPE` macro. This creates a type subclassing `emscripten::val`.
   ```cpp
   EMSCRIPTEN_DECLARE_VAL_TYPE(NumberArray);
   ```

2.  **Use the Custom Type in Signatures**:
   Instead of using `emscripten::val` and `const emscripten::val&` in your C++ wrapper functions or getter/setters, use the newly declared type.
   ```cpp
   // Before (maps to "any" in TS):
   void ProcessInput(const emscripten::val& val);

   // After (maps to "number|string" in TS):
   void ProcessInput(const NumberArray& val);
   ```

3.  **Register the TS Typedef**:
   Inside your `EMSCRIPTEN_BINDINGS` block, map your custom C++ type to a specific TypeScript type signature using `emscripten::register_type`.
   ```cpp
   EMSCRIPTEN_BINDINGS(my_bindings) {
    // Register the types to improve TS defs:
    emscripten::register_type<NumberArray>("number[]");
   }
   ```

## Rules & Guardrails
- **SOME VALID TYPES:**
 - Primitive unions: `"string|null"`, `"string|number"`, `"boolean|string"`, etc.
 - Arrays: `"number[]"`, `"string[]"`, etc.
 - Unions: `"string|number"`, etc.
