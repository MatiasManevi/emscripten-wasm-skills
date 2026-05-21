---
name: emscripten-build-architecture
description: >-
 Best practices for writing CMakeLists.txt configurations targeting Emscripten WebAssembly cross-compilations. Formats decoupled static libraries, whole-archive link wrapping, and Embind modularize link properties.
---

# Emscripten CMake Build Architecture

## Triggers
Apply this skill when:
- Authoring or refactoring `CMakeLists.txt` build pipelines targeting Emscripten and WebAssembly compilation.
- Decoupling native C++ intermediate static libraries from Embind web executable bundles.
- Setting Emscripten linker attributes, exception handling flags, and whole-archive linking attributes.

---

## 1. Separation of Targets
- **Intermediate Static Library:** Compile the underlying C++ business logic as an independent static library to decouple native execution from Embind logic.
- **Binding Execution Bundle:** Compile the proxy binding code as a distinct WebAssembly executable and link the preceding static library using `target_link_libraries`. If the core library uses dynamic registration or plugins, wrap it with `-Wl,--whole-archive` to prevent dead-stripping.

## 2. Required Link & Compile Flags
Always set the following target properties and compile options explicitly:
- **`-fexceptions`**: Essential for both compile and link phases so C++ exceptions and thrown errors propagate properly to Javascript `try/catch` blocks.
- **`--bind`**: Enables Embind support.
- **`-gsource-map`**: Generates a source map artifact allowing browser developer tools to map the WASM execution back to the original C++ source files for debugging.
- **`-s MODULARIZE=1`**: Ensures the module returns an explicit factory loader function instead of polluting the global namespace.
- **`-s EXPORT_ES6=1`**: Outputs the final bundle as a modern ES6 module, allowing for import statements in modern JS runtimes.
- **`-s EXPORT_NAME=<module_name>`**: Specifies the name of the exported module.
- **`--emit-tsd <filename>.d.ts`**: Automatically generates TypeScript definition files for Embind bindings, ensuring type safety in frontend consumers.
- **`-s ALLOW_MEMORY_GROWTH=1`**: Permits the linear heap buffer to expand dynamically as memory requirements scale.

## 3. Output Artifact and Path Management
- Set `CMAKE_RUNTIME_OUTPUT_DIRECTORY` explicitly to your application or distribution folder.
- Provide a distinct target name but enforce the final WebAssembly bundle name via `OUTPUT_NAME` in `set_target_properties`.

## Rules & Guardrails
- **NEVER:** Miss out on setting any of the critical compile or link flags, as this will lead to runtime errors, uncatchable exceptions, or missing debug information.
