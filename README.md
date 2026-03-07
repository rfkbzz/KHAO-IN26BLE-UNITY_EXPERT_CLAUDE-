# KHAO — Unity 6 Expert Claude Code Skill

An elite Claude Code skill (slash command) that turns Claude into a complete Unity 6 expert, powered by the **Khao** sub-agent for live documentation research. Covers **2D, 3D, VR/AR/XR, VFX, Shaders, Networking, Editor tools, Performance** — everything in the official Unity 6 documentation.

**No API key. No extra tools. No cost.** Works with your existing Claude Code subscription.

---

## What it knows

| Domain | Coverage |
|--------|----------|
| **Game Mathematics** | Linear Algebra, Vectors, Matrices, Quaternions, Euler Angles, Affine Transforms, Bezier/Catmull-Rom/Hermite curves, Projection (Perspective/Ortho), Unity.Mathematics |
| **Game Physics** | Broad Phase (SAP, DBVT/BVH), Narrow Phase (SAT, GJK, EPA), AABB/OBB, Convex/Concave, CCD, Dynamics (Forces, Joints, Buoyancy), 2D & 3D |
| **Computer Graphics** | Rendering Equation, Rasterization pipeline, Ray Tracing, Texture/Normal/Parallax mapping, Color spaces, Tonemapping, ACES |
| **Lighting & Shadows** | Shadow Maps, Cascaded Shadow Maps, Point/Cube shadows, GI (APV, Baked), Stencil shadows, all light types |
| **Visibility & Occlusion** | Frustum Culling, GPU Occlusion Culling (Unity 6), Occlusion Culling baked, Fog, Clipping |
| **Graphics APIs** | DirectX 11/12, Metal, Vulkan, OpenGL ES, WebGL/WebGPU, HLSL→SPIR-V→GLSL pipeline |
| **Core Engine** | GameObjects, Components, Prefabs, Lifecycle, ScriptableObjects, Object Pooling |
| **C# Scripting** | Coroutines, async/await, Events, Delegates, Singletons, Jobs/Burst |
| **2D** | Tilemap, Sprites, Physics2D, Rigidbody2D.Slide, 2D Lighting (URP), Pixel Art |
| **3D** | Mesh, ProBuilder, Terrain, LOD, Physics3D, NavMesh, AI Navigation |
| **Rendering** | URP 17, HDRP, Render Graph, GPU Resident Drawer, Post-Processing, APV |
| **Shaders** | Shader Graph, HLSL/ShaderLab, Compute Shaders, URP custom passes |
| **VFX** | VFX Graph (GPU), Particle System (CPU) |
| **Animation** | Animator, Blend Trees, Timeline, Cinemachine v3, IK/Rigging |
| **Audio** | AudioSource, AudioMixer, 3D Spatial, Audio Random Container |
| **UI** | UGUI, UI Toolkit (UXML/USS), TextMeshPro, Runtime Data Binding |
| **Input** | New Input System, InputAction, Keyboard/Mouse/Gamepad |
| **Networking** | NGO 2.x, Distributed Authority, Relay, Lobby, Matchmaker |
| **XR / VR / AR** | XR Toolkit, AR Foundation, OpenXR, Meta Quest, visionOS, Hand Tracking |
| **Game AI** | State Machine, Behavior Tree, Decision Tree, Fuzzy Logic, Markov System, GOAP, A*, Minimax, Alpha-Beta, MCTS |
| **Machine Learning** | Unity ML-Agents (PPO/SAC/MA-POCA), Unity Sentis (ONNX inference), Reinforcement Learning, Neural Networks |
| **Advanced Rendering** | PBR (Cook-Torrance BRDF, Metallic/Roughness, Microsurface, Fresnel), Real-time Ray Tracing (HDRP DXR) |
| **Performance** | Profiler, Batching, STP Upscaling, Addressables, Jobs/Burst, Memory |
| **Editor Tools** | Custom Editors, PropertyDrawers, EditorWindow, AssetDatabase, Build Profiles |
| **Unity 6 Exclusive** | GPU Resident Drawer, Render Graph, Sentis, Distributed Authority, Tile Palette Overlay |
| **Platforms** | Mobile (Android/iOS), WebGL, Console, visionOS |
| **Sprite & Tileset** | Grid detection, color variants, direction analysis, naming convention, import pipeline |

---

## Installation (30 seconds)

### Option A — Copy files to your project
```bash
# Minimum: the skill command
cp .claude/commands/unity.md YOUR_PROJECT/.claude/commands/unity.md

# Recommended: Khao agent + hooks
cp .claude/agents/khao.md YOUR_PROJECT/.claude/agents/khao.md
cp .claude/settings.json YOUR_PROJECT/.claude/settings.json
```

### Option B — Install globally (all your projects)
```bash
git clone https://github.com/rfkbzz/unity-expert-claude

# Windows
copy .claude\commands\unity.md %USERPROFILE%\.claude\commands\unity.md
copy .claude\agents\khao.md %USERPROFILE%\.claude\agents\khao.md

# macOS / Linux
cp .claude/commands/unity.md ~/.claude/commands/unity.md
cp .claude/agents/khao.md ~/.claude/agents/khao.md
```

---

## Usage

In any project with Claude Code, type:

```
/unity How do I synchronize a variable between server and clients with NGO 2.x?
```

```
/unity Create a 2D character controller with Rigidbody2D that handles slopes
```

```
/unity What's the difference between VFX Graph and Particle System? When to use which?
```

```
/unity How do I set up AR plane detection with AR Foundation in Unity 6?
```

```
/unity How to optimize draw calls for a mobile game with 500+ sprites?
```

```
/sprites Analyze this sprite sheet and tell me the grid size and animation structure
```

```
/sprites How do I detect color variants in a tileset and separate them in Unity?
```

```
/sprites I have a 4-direction character sheet — how do I build the AnimatorController?
```

---

## Examples

**Example — Networking question:**
```
/unity I need a NetworkVariable that syncs a player's team color to all clients
```
→ Returns complete NetworkBehaviour script with NetworkVariable<Color32>, OnValueChanged callback,
  SpawnWithOwnership, and a warning about writing only from Server.

**Example — VFX:**
```
/unity How do I trigger a VFX Graph effect on bullet impact?
```
→ Returns VisualEffect component usage, SendEvent, SetVector3 for spawn position,
  complete C# code.

**Example — Performance:**
```
/unity My game drops to 30fps when there are many enemies. How to diagnose and fix?
```
→ Step-by-step Profiler workflow, identifies likely culprits (draw calls, GC, physics),
  provides Object Pooling and GPU Instancing solutions.

---

## Khao — The Sub-Agent

**Khao** is a specialized Claude Code sub-agent included with this skill. When the `/unity` command needs to verify a specific Unity 6 API or fetch a documentation page, it automatically invokes Khao.

Khao only searches official Unity 6 sources:
- `docs.unity3d.com/6000.0` — API reference & manual
- `learn.unity.com` — official tutorials
- `discussions.unity.com` — community solutions (last resort)

### Hooks (`.claude/settings.json`)

| Event | Trigger | What it does |
|-------|---------|--------------|
| `PreToolUse` | WebSearch | Reminds Claude to target Unity 6 (6000.x) docs |
| `PostToolUse` | Write `.cs` | Checklist: namespaces, FixedUpdate, New Input System, cached GetComponent |
| `PostToolUse` | Edit `.cs` | Warns: CompareTag, NetworkVariable server-only writes, coroutine pitfalls |

---

## File Structure

```
unity-expert-claude/
├── README.md
├── .claude/
│   ├── commands/
│   │   ├── unity.md       ← /unity skill (1700+ lines of Unity 6 knowledge)
│   │   └── sprites.md     ← /sprites skill (pixel analysis, tileset slicing, animation)
│   ├── agents/
│   │   └── khao.md        ← Khao sub-agent (live Unity 6 docs research)
│   └── settings.json      ← Hooks (PreToolUse / PostToolUse)
└── mcp/
    └── README.md          ← Future MCP server (live Unity docs search)
```

---

## Roadmap

- [x] Claude Code Skill (`/unity` command)
- [x] **Khao** sub-agent (live Unity 6 docs research)
- [x] Hooks (PreToolUse / PostToolUse for C# quality checks)
- [x] **Sprite & Tileset Skill** (`/sprites` command — pixel scan, grid detection, naming, import pipeline)
- [ ] MCP Server — real-time Unity documentation search via `docs.unity3d.com`
- [ ] Skill variants: `/unity-2d`, `/unity-3d`, `/unity-xr`, `/unity-perf`
- [ ] Update for Unity 6.1 / 6.3 LTS

---

## Contributing

PRs welcome! If you find a missing Unity feature or an outdated API, open an issue or submit a PR updating `.claude/commands/unity.md`.

Areas that need improvement:
- DOTS / ECS (Entities 1.x) deep coverage
- HDRP-specific rendering techniques
- Platform-specific details (console certification, iOS App Store)

---

## License

MIT — free to use, modify, and distribute.

---

*Built for the Claude Code community. Powered by [Claude Code](https://claude.ai/code).*
