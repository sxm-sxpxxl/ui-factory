# UI Factory

## [7.0.7] - 2026-12-18

### Bug Fixes
- Declares nothing in a `Unity` namespace: 7.0.6 defined its own `NoAutoStaticsCleanupAttribute` there for Unity versions before 6.5, which the Asset Store does not allow; the attribute is now applied on 6.5 and newer only, where Unity provides it

## [7.0.6] - 2026-12-18

### Bug Fixes
- Raises no static-analyzer warning on Unity 6.7: `UIFactoryManager` is marked `[NoAutoStaticsCleanup]`, which keeps its builder pools as they are today, since resetting them on entering Play mode would leak their native buffers

## [7.0.5] - 2026-12-18

### Breaking Changes
- The minimum Unity version is 6000.0.84f1. Releases 4.0.0 to 7.0.4 declared 2022.3 but never compiled below Unity 2023.1, since they use a `NativeArrayUnsafeUtility` overload that 2023.1 introduced; a 2022.3 project stays on 3.x

## [7.0.4] - 2026-12-18

### Bug Fixes
- The manifest declares `com.unity.mathematics` 1.2.1. The package's code uses it directly but relied on Burst to bring it in; the version is the one Burst already requires, so no project resolves anything new

## [7.0.3] - 2026-11-01

### Internal
- The manifest gives the author's email as sxm.sxpxxl.dev@gmail.com, the address the Asset Store listing uses for support; the package itself is unchanged

## [7.0.2] - 2026-10-23

### Bug Fixes
- The manifest requires Unity 2022.3 instead of 2021.2. The `com.unity.burst` 1.8.28 dependency already needs 2022.3, so an older editor could not resolve the package; the requirement now says so

## [7.0.1] - 2026-10-23

### Internal
- The manifest names the author SXM Tools, as the studio logo writes it; the package itself is unchanged

## [7.0.0] - 2026-09-07

### Breaking Changes
- The manifest requires Unity 2021.2 or newer instead of 2020.3. The mesh descriptions have been C# 9 records since they were introduced, so the package never compiled on 2020.3; the requirement now says so, and the Package Manager refuses the install up front instead of failing at compile time

### Internal
- The README describes the package as it is today: the handle-and-description model, the components, how cached meshes are reused through record equality and `Snapshot<T>` versions, a minimal control that draws with it, and the install steps under the `com.sxm-tools.ui-factory` name; the manifest description says the same in one sentence, and the preview image is drawn by the package itself: every line and marker in it is a mesh the factory built

## [6.4.0] - 2026-09-03

### Features
- `UIFactoryManager.ActiveBuilderCount` reports how many mesh builders are currently checked out by handles. Each of them owns native vertex and index buffers until its handle is disposed, so the number is the quickest way to tell whether a client releases the meshes it draws — the UI Line Chart tests use it to prove that a chart leaving its panel frees everything

## [6.3.0] - 2026-06-07

### Performance
- `VersionedList<T>` and `VersionedHashSet<T>` now expose a public `GetEnumerator()` returning the concrete `List<T>.Enumerator` / `HashSet<T>.Enumerator` struct, so `foreach` over either collection no longer boxes the enumerator onto the heap. The `IEnumerable<T>` / `IEnumerable` implementations are now explicit — boxing occurs only when iterating through the interface (e.g. via LINQ), matching the `System.Collections.Generic.List<T>` pattern

## [6.2.1] - 2026-05-11

### Bug Fixes
- Fixed `DashLineMeshBuilder` rendering a triangular artifact from uninitialized native memory when the requested line was zero-length (e.g. an axis-projection line collapsing to a point at the chart border). The Burst-compiled `FillDashes` procedure used to return early on `lineLength <= 0f` after the `MeshData` quad buffer had already been allocated with `NativeArrayOptions.UninitializedMemory` — the unwritten buffer was then handed to the renderer. The early-return is now performed in `DashLineMeshBuilder.Build` before allocation, so nothing is added to the mesh result when the line cannot be drawn
- Added a guard for lines shorter than a single dash gap (`lineLength / dashesCount <= dashGap`) — under the previous direct-vertex computation such cases produced a flipped/oversized quad. The original `LineSeriesMeshBuilder`-based path tolerated this incidentally via `math.atan2` symmetry; the new direct path skips rendering instead

## [6.2.0] - 2026-05-10

### Features
- All mesh description record properties changed from `{ get; init; }` to `{ get; set; }` — descriptions are now mutable post-construction, enabling reuse of a single description instance across frames without `with`-expression cloning. Affects `MeshDescription` (`ForceBuild`), `LineMeshDescription`, `SolidLineMeshDescription`, `DashLineMeshDescription`, `PointMeshDescription`, `FilledPointMeshDescription`, `OutlinedPointMeshDescription`, `SeriesMeshDescription`, `LineSeriesMeshDescription`, `PointSeriesMeshDescription`, `GraphMeshDescription`

### Performance
- `DashLineMeshBuilder` now produces a single `MeshData` containing all dash quads via Burst-compiled `MeshUtils.CreateDashLineMesh` instead of delegating per-segment to `LineSeriesMeshBuilder` — reduces `MeshGenerationContext.Allocate` calls from N (one per dash) to 1 (one per dashed line); eliminates `ImplicitPool<MeshData>` growth pressure when many dashed lines are rendered
- Reusable inner descriptions in `LineSeriesMeshBuilder`, `PointSeriesMeshBuilder`, `GraphMeshBuilder` — mutated per-build with `ForceBuild=true` to bypass `CachedMeshBuilder` reference-equality check, avoiding per-frame allocation of inner description objects (`SolidLineMeshDescription`, `FilledPointMeshDescription`, `OutlinedPointMeshDescription`, `LineSeriesMeshDescription`, `PointSeriesMeshDescription`)
- `DashLineMeshBuilder` reallocates its `MeshData` only when `dashesCount` changes (one-shot for static charts; native realloc per frame on resize, no GC)

### Internal
- All mesh description records migrated to primary-constructor syntax with explicit `{ get; set; } = Param;` body initializers — consistent pattern enabling mutability without losing record-generated equality / `Equals` / `GetHashCode`
- Added `MeshData.AllocateQuads(int count)` factory for batch quad allocation (`4 * count` vertices, `6 * count` indices)
- Added Burst-compiled `BurstProcedures.FillDashes` in `MeshUtils.Rectangle.cs` — fills N dash quads in one pass, supports arbitrary line direction via perpendicular vector (no axis-alignment assumption)
- Removed `_lineSeriesHandle`, `_positions`, and reusable inner `LineSeriesMeshDescription` / `SolidLineMeshDescription` from `DashLineMeshBuilder` — all dash geometry now built inline in a single Burst call

## [6.1.1] - 2026-04-30

### Bug Fixes
- Fixed `NullReferenceException` in `LineSeriesMeshBuilder.Dispose` and `PointSeriesMeshBuilder.Dispose` when `Build` returned early without initializing the internal handle list (`linesCount`/`positionsCount` of zero) — added null guard before iteration
- Added defensive null guards (`?.Dispose()`) in `GraphMeshBuilder`, `DashLineMeshBuilder` and `OutlinedPointMeshBuilder` for the case when the builder is disposed without `Build` having been called

## [6.1.0] - 2026-03-30

### Features
- Added point selection support — `GraphMeshDescription` and `PointSeriesMeshDescription` now accept optional `SelectionPoint` and `SelectionPointIndices` parameters to render selected points with a distinct visual style
- `PointSeriesMeshBuilder` renders points matching `SelectionPointIndices` using `SelectionPoint` description, falling back to the default `Point` if not provided

## [6.0.0] - 2026-03-24

### Breaking Changes
- Removed `IDictionary<string, object>` rawData constructors from all mesh descriptions (`GraphMeshDescription`, `LineSeriesMeshDescription`, `PointSeriesMeshDescription`, `SolidLineMeshDescription`, `DashLineMeshDescription`, `FilledPointMeshDescription`, `OutlinedPointMeshDescription`) — use primary record constructors directly
- Removed `DictionaryExtensions` utility (`Get<T>`, `GetOrDefault<T>`)

## [5.0.0] - 2026-03-24

### Bug Fixes
- Fixed `CachedMeshBuilder` caching all accumulated mesh data instead of only newly built data — `startIndex` now tracks where new results begin, preventing mesh duplication on cache miss
- Fixed collection change detection in mesh descriptions — replaced O(n) element-by-element comparison (`CollectionEquality`) with O(1) version-based comparison via `Snapshot<T>` struct

### Breaking Changes
- Collection fields in mesh descriptions changed from `IList<Vector2>` / `HashSet<int>` to `Snapshot<VersionedList<Vector2>>` / `Snapshot<VersionedHashSet<int>>?` — clients must wrap collections in `VersionedList`/`VersionedHashSet` and pass them via `new Snapshot<T>(collection)` when constructing descriptions

### Performance
- Collection equality in descriptions is now O(1) regardless of collection size — `Snapshot<T>` compares reference identity + version counter instead of iterating elements

### Internal
- Added `IVersioned` interface, `VersionedList<T>`, and `VersionedHashSet<T>` — collection wrappers that increment a version counter on every mutation
- Added `Snapshot<T>` readonly struct — captures collection reference + version at creation time for lightweight equality
- Replaced `IList<Vector2>` with `Snapshot<VersionedList<Vector2>>` and `HashSet<int>` with `Snapshot<VersionedHashSet<int>>?` in `GraphMeshDescription`, `SeriesMeshDescription`, `PointSeriesMeshDescription`, `LineSeriesMeshDescription`
- Removed `CollectionEquality` utility and custom `Equals`/`GetHashCode` overrides from all description records — record-generated equality now works correctly via `Snapshot<T>.Equals`
- Removed `MeshDescription.Snapshot()` virtual method and all overrides — no longer needed with version-based comparison
- Extracted `ResizeHandles` from `LineSeriesMeshBuilder`/`PointSeriesMeshBuilder` into `MeshHandleExtensions` extension method
- `DashLineMeshBuilder` and `OutlinedPointMeshBuilder` now use `VersionedList<Vector2>` as persistent field instead of `ListPool` allocation

## [4.0.1] - 2026-03-23

### Bug Fixes
- Fixed grid not updating when `Labels Offset` changed — `DashLineMeshBuilder` reused the same `_positions` list instance across builds, causing `CachedMeshBuilder` to always compare the list with itself (reference equality → always cache hit → stale mesh). Now each build allocates a fresh list from `ListPool` and releases the previous one after comparison
- Removed incorrect `ForceBuild` propagation in `DashLineMeshBuilder` — inner `LineSeriesMeshDescription` and `SolidLineMeshDescription` no longer blindly pass through `ForceBuild`, relying on correct structural equality instead

### Internal
- Added `CollectionEquality` utility with `SequenceEqual`/`SetEqual` and corresponding `GetHashCode` methods for `IList<T>` and `HashSet<T>`
- Added structural `Equals`/`GetHashCode` overrides to `SeriesMeshDescription`, `PointSeriesMeshDescription`, and `GraphMeshDescription` — C# records use reference equality for collection fields by default, which broke `CachedMeshBuilder` comparison

## [4.0.0] - 2026-03-19

### Breaking Changes
- Changed public API: `UIFactoryManager.Build()` replaced with `BuildMesh()` extension method on `MeshGenerationContext` — mesh data now writes directly to UIElements context instead of returning `IReadOnlyList<MeshData>`
- Removed `UIElementsMeshDataAdapter` (public `SetData` extension) — functionality absorbed into `BuildMesh`
- `MeshData` changed from `public` to `internal`

### Performance
- Migrated mesh geometry calculations (line, rectangle, circle, triangle) to Burst-compiled procedures via `Unity.Mathematics`
- Replaced managed `Vertex[]`/`ushort[]` arrays in `MeshData` with `NativeArray<Vertex>`/`NativeArray<ushort>` (persistent allocator, no GC pressure)
- Added smart resizing of mesh handles in `LineSeriesMeshBuilder` and `PointSeriesMeshBuilder` — only excess handles are disposed on count change instead of disposing all and recreating
- Reduced GC allocations with `ListPool` for temporary lists (positions in `DashLineMeshBuilder`, handles in series builders)
- Pre-allocated static arrays for intermediate vertex calculations (circle, rectangle, triangle circumference vertices)
- Reduced circle resolution for outlined points (from 32 to 8 segments)

### Bug Fixes
- Fixed `MeshHandle.ReleaseBuilder()` — builder was set to `null` before `Pool.Release()`, so builders were never returned to the pool
- Fixed `MeshHandle` dispose of mesh handle with incorrect type change detection
- Fixed negative line count exception in `LineSeriesMeshBuilder` when positions list has 0-1 elements

### Internal
- Added `MeshBuilder<T>.Init()` virtual method for pre-allocating mesh data on builder acquisition
- Cached mesh results in `CachedMeshBuilder` now use `ListPool` instead of raw allocation
- `MeshHandle` constructor restricted to `internal`
- Added `[CanBeNull]` annotations to `MeshHandle` fields
- Added `[UsedImplicitly]` to `IsExternalInit` compiler shim
- Explicit enum values for `PointShape`
- Added `com.unity.burst` 1.8.28 as package dependency

## [3.1.1] - 2026-02-23

- Optimization of graph mesh data creation

## [3.1.0] - 2026-02-23

- Added ignore point rendering by position indices

## [3.0.0] - 2026-02-18

- Changed namespace from `Sxm.UIFactory` to `SxmTools.UIFactory`

## [2.1.1] - 2026-01-25

- Removed redundant comments from code

## [2.1.0] - 2026-01-25

- Added optional points creation for Graph

## [2.0.1] - 2026-01-25

- Fixed Outlined/Triangle mesh creation

## [2.0.0] - 2026-01-25

- Removed dash line support for graph
- LineGraph renamed to Graph

## [1.0.3] - 2025-08-05

- Added missing metafile

## [1.0.2] - 2025-08-05

- Added OpenUPM info to README

## [1.0.1] - 2025-08-05

- Added preview.png

## [1.0.0] - 2025-08-05

Use it to create various UI components, from primitives (line, point) to complex objects (graph).