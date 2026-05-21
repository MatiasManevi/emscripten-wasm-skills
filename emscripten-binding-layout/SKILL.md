---
name: emscripten-binding-layout
description: >-
 Style and layout guardrails for Embind module registration (EMSCRIPTEN_BINDINGS), namespace using-declarations, proxy private state fields, and strictly ordering Embind symbol registrations to prevent fragmentation.
---

# Emscripten Binding Macro Architecture & Layout

## Triggers
Apply this skill when:
- Writing or refactoring `EMSCRIPTEN_BINDINGS` sections.
- Establishing proxy using declarations or pre-declaring Embind value types.
- Organizing the registration order of constants, enums, classes, and vector bindings.

---

## 1. Namespace and Type Encapsulation
- Place proxy classes and binding instructions inside a context-driven namespace representing the bound module (e.g. `namespace customNamespace`).
- Up front, explicitly declare `using`-declarations for all Emscripten symbols in the namespace to keep proxy definitions highly concise:
 ```cpp
 namespace myModule {
 using emscripten::enum_;
 using emscripten::class_;
 using emscripten::function;
 using emscripten::constant;
 using emscripten::val;
 ```
- Pre-declare any required `EMSCRIPTEN_DECLARE_VAL_TYPE` or custom type adapters immediately below the using-declarations and prior to struct implementations.

## 2. Single `EMSCRIPTEN_BINDINGS` Section & Strict Order
- Registration must occur inside a **single**, centralized `EMSCRIPTEN_BINDINGS(module_name)` footer block near the end of the file. Do not fragment registration into multiple blocks.
- Organize the bindings strictly in the following top-to-bottom order (omitting any elements not present in the bindings):
 1. `constants`
 2. `enum_`
 3. `class_`
 4. `function`
 5. `register_type`
 6. `register_vector`
 7. `register_optional`

## Rules & Guardrails
- **ALWAYS:** Try to avoid unnecessary code comments in the bindings file. The structure and naming should be self-explanatory. Use comments only for non-obvious logic or rationale.
