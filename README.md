# Emscripten WebAssembly Engineering Skills

A centralized collection of architectural blueprints, guardrails, and structured system prompts for engineering robust, type-safe, and high-performance WebAssembly (Wasm) modules using Emscripten and Embind to create WASM modules out of complex C++ APIs.

## Intent & Core Philosophy

The skills in this repository serve as developer guardrails (and system context for AI-assisted engineering) to eliminate common footguns when compiling C++ code for JavaScript/TypeScript environments.

The underlying engineering philosophy rests on three pillars:
1. **Separation of Concerns:** Never pollute core C++ business logic with Emscripten/Embind binding adapters.
2. **Type Safety:** Eradicate the JavaScript `any` type by enforcing strict TypeScript generation from C++ constructs.
3. **Performance First:** Prioritize zero-copy memory patterns over expensive heap serialization across the Wasm boundary.

---

## Skill Directory

| Skill Name | Core Objective | Primary Triggers |
| :--- | :--- | :--- |
| **`emscripten-binding-layout`** | Standardizes file layout and forces a strict, predictable ordering of Embind registrations to prevent layout fragmentation. | Writing/refactoring `EMSCRIPTEN_BINDINGS` blocks and mapping namespaces. |
| **`emscripten-build-architecture`** | Establishes a rigid, decoupled CMake pipeline that isolates native code from binding executables while enforcing mandatory runtime flags. | Authoring `CMakeLists.txt` for Emscripten cross-compilation targets. |
| **`emscripten-typing`** | Eliminates generic `any` types in generated `.d.ts` definitions by enforcing explicit TypeScript type mapping for `emscripten::val`. | Binding dynamic JavaScript structures that require explicit frontend interfaces. |
| **`emscripten-wasm-buffers`** | Blueprints a zero-copy `WasmBuffer<T>` wrapper to eliminate heap-to-heap copying and handle raw pointers efficiently. | Handling out-parameters, large array buffers, or complex primitive pointers. |
| **`emscripten-wrapped-classes`** | Wraps heavy C++ structs in lean proxy classes to allow lazy mutations, bypassing the massive copy overhead of `value_object`. | Exposing large, multi-field C++ structs or managing raw internal pointer lifecycles. |
| **`emscripten-wrapper-functions`** | Crafts isolated C++ bridge functions to adapt complex, unsupported C signatures into clean, Embind-compatible entry points. | Binding APIs with `char*`, out-parameters, or naked struct pointers without changing core code. |

---

## Architectural Breakdown

### Build & Structure
The layout and build skills ensure your build outputs are modern ES6 modules with complete source maps, modular factory loading, and dynamic memory expansion. It forces clear encapsulation, separating native logic from browser-facing bindings.

### Memory & Performance
Rather than copying arrays and structs across the memory boundary—which tanks performance—these rules dictate the use of lazy-getters, pointer abstraction wrappers, and zero-copy typed arrays via explicit buffer allocations managed directly by JavaScript.

### Type Safety
WebAssembly doesn't have to mean writing un-typed JavaScript. By using specialized macro hooks, these skills force Emscripten's `--emit-tsd` compiler asset to generate precise, production-ready TypeScript typings (e.g., transforming a vague `emscripten::val` into a strict `"number[]"` or `"string|null"` union).

---

## How To Use This Repo

### For LLM Context Injection
These documents are formatted specifically as system-level skills. Paste them into your custom instructions, cursor rules (`.cursorrules`), or context windows when prompting an LLM to generate or refactor Emscripten-based WebAssembly code.

### For Engineering Teams
Treat these skills as an architectural living standard for code reviews. When reviewing Pull Requests involving cross-compilation interfaces, use these documents to verify compliance with memory management and type-safety baselines.
