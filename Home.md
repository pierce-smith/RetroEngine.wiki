# RetroEngine Wiki: Master Index & System Architecture
**Core engine architecture, dual native RHI, zero-allocation ECS, and the Janino scripting DSL.**  Welcome to the official technical documentation for RetroEngine. Whether you are building engine subsystems, authoring shaders, or modding gameplay logic, this wiki connects every line of code back to the central engine contract.

--------------------------------------------------------------------------------

## Design Philosophy & Project Pillars

Modern AAA game engines have evolved into monolithic, multi-gigabyte black boxes. While they offer photorealistic rendering pipelines and endless feature stacks, they often impose massive runtime overhead, unpredictable garbage collection stutter, and steep barriers to total-conversion modding. 

RetroEngine takes the opposite approach. Built from the ground up under modern Java 25, RetroEngine revives the technological aesthetic of 6th-generation console gaming (PS2, Xbox, GameCube) while incorporating modern graphics abstractions (Vulkan 1.3 and Metal 3) and disciplined systems engineering. The entire ecosystem is guided by five core pillars:

### 1. The Engine as a Strict Contract
RetroEngine draws a sharp line between low-level engine infrastructure and high-level gameplay logic. The engine owns hardware abstraction, window management, Vulkan/Metal command buffer submission, fixed 60 Hz physics step integration, and spatial hierarchy transforms. The game developer and modder own scene composition, gameplay state, and entity scripts. Neither side leaks abstractions into the other.

### 2. The In-Engine Editor Parity Principle
Unlike editors built on external, heavy GUI toolkits (such as Qt or WPF) that run outside the main viewport, RetroEngine's editor workspace renders directly inside the engine loop using the same ECS and RHI backends. What you see in the viewport during editing uses the exact same shader pipelines, uniform layouts, and mesh batching code as the packaged standalone runtime.

### 3. Native Moddability as a Core Primitive
Modding is not an afterthought or an external SDK added post-launch. Through a priority-stacked Virtual File System (VFS), non-destructive `.rpatch` scene deltas, and in-memory Janino script compilation, every game built on RetroEngine is inherently moddable by default. Modders can override raw textures, inject custom component types, and alter entity behavior without ever touching or decompiling core game binaries.

### 4. The No-Garbage JVM Performance Paradigm
Java is often criticized for unpredictable Garbage Collection pauses in real-time games. RetroEngine proves that GC stutter is an architectural choice, not an inevitability of the JVM. By enforcing a strict zero-allocation rule across all hot paths—statically sizing component arrays, reusing scratch vectors, and eliminating heap allocations inside `onUpdate` and `onPhysicsUpdate`—the engine maintains sub-millisecond frame stability on JDK 25 without triggering GC collection cycles during active simulation.

### 5. High-Velocity In-Memory Scripting
Iterative speed defines developer velocity. Instead of relying on slow C++ compilation steps or lightweight but foreign scripting bridges, RetroEngine uses Janino to compile pure Java scripts directly into JVM bytecode in memory. Script changes hot-reload instantaneously during Play mode, providing the speed of an interpreted language with the execution speed and type safety of compiled Java.

--------------------------------------------------------------------------------

## 1. Documentation Volumes & Master Index

The architecture of RetroEngine is documented across six primary technical volumes and two specialized guides. If you are new to the codebase, start with **Volume 1** for core loop fundamentals and **Volume 6** for scripting logic.

| Volume / Guide | Core Subsystems | Primary Focus & Key Topics |
| ------ | ------ | ------ |
| **Volume 1: Core Architecture** | Engine Loop, ECS Kernel, Janino Runtime | Entry point (`Main`), `EngineContext`, fixed 60 FPS pacing, zero-allocation generational ECS arrays, and Virtual Threads for async I/O. |
| **Volume 2: Editor & Viewport** | DockSpace, ViewportCamera, GPU Picking | Engine-rendered UI batching, transactional `CommandStack` undo/redo, WASDQE flight navigation, and pixel-exact GPU color-ID picking. |
| **Volume 3: Graphics & RHI** | Dual RHI (Vulkan 1.3 / Metal 3), Shaders | Platform pipeline abstraction, bindless descriptors, argument buffers, 5-pass frame pipeline, and std140 16-byte layout alignment guards. |
| **Volume 4: Physics & Modding** | Fixed 60 Hz Solver, VFS, Scene Patches | Deterministic impulse solver, BVH tree, priority-stacked Virtual File System, non-destructive `.rpatch` deltas, and the `ModEventBus`. |
| **Volume 5: Deployment & QA** | Standalone Exporter, OS Logging, QA | `jlink`/`jpackage` bundle creation, platform-native log routing, manual QA pre-merge checklists, and 60-second benchmark capture protocols. |
| **Volume 6: Scripting & Framework** | SimpleEntityScript, Timers, Tweens, FSM | In-memory Janino compilation, `ComponentCache` accessors, pooled zero-allocation `ScriptTaskQueue`, `ScriptTweener`, `ScriptInput`, and `ScriptDebug`. |
| **Modding Guide** | `mod.json`, Creation Kit, Packages | Mod folder anatomy, custom component registration, scene delta patching, and building redistributable `.rmod` archives. |

--------------------------------------------------------------------------------

## 2. Core Architectural Invariants

Every subsystem in RetroEngine—whether in core C2-compiled Java or user-written Janino scripts—must observe four non-negotiable rules:

### 2.1 Zero Allocations in the Hot Path
Components hold state (`Transform`, `RigidBodyComponent`, `Light`); systems and scripts hold behavior. Systems iterate dense primitive arrays via simple index loops. Never allocate scratch objects (`new Vector3()`), lambda closures, or string concatenations inside `onUpdate`, `onPhysicsUpdate`, or rendering loops.

### 2.2 Main Thread Consumes, Virtual Threads Produce
Java 25 Virtual Threads (`Executors.newVirtualThreadPerTaskExecutor()`) are reserved strictly for blocking I/O off the frame thread: reading asset files, watching disk changes, and invoking `glslc` for shader compilation. Worker threads produce byte buffers and compiled SPIR-V; the main thread consumes them at explicit frame boundaries. No cross-thread writes into component arrays are permitted.

### 2.3 std140 16-Byte Guard Enforcement
Vulkan UBO layouts must respect std140 padding rules (e.g. `vec4` alignment). Layout guards execute in static initializers at class-load time (`VulkanGpuCache`, `MetalUniformStream`). A field offset mismatch or shader array size discrepancy triggers an immediate `ExceptionInInitializerError` on boot, failing loud before silent GPU corruption can occur.

### 2.4 Janino Class Isolation & Explicit Casts
Scripts compile in memory using Janino 3.1.12. Because each script class is loaded in its own isolated classloader, scripts cannot directly reference each other's class types. Use `ScriptEvents` for decoupled inter-script messaging. Furthermore, Janino erases generic return types and does not support lambdas or method references—use anonymous inner classes and explicit type casts.

--------------------------------------------------------------------------------

## 3. Quick-Start & Command Line Reference

### Command Line Flags
| Flag | Mode / Modifier | Description |
| ------ | ------ | ------ |
| *(none)* | Editor Mode | Launches full `EditorWorkspace` inside `EngineLoop`. |
| `--runtime` / `--game` | Standalone Game | Launches `RuntimeLoop` straight into the primary game scene. |
| `--headless` | Dedicated Server | Runs a windowless 60 Hz simulation loop with no GPU initialization. |
| `--vulkan` | Backend Override | Forces Vulkan 1.3 backend (uses MoltenVK on macOS). |
| `--mods` | Mod Loading | Enables mod discovery from `<Project>/Mods/`. |

### Gradle Developer Commands
```bash
./gradlew run              # Launch the editor in development mode
./gradlew cookAssets       # Cook raw meshes and textures into .rpack sidecars
./gradlew compileShaders   # Compile GLSL to SPIR-V (glslc) and Metal sources
./gradlew packageEditor    # Package self-contained editor distribution (.app / .exe)
```
