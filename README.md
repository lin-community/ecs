# ecs

Pure-Lin zero-dependency Entity Component System (ECS) with generational entity handles, dense/sparse `Storage[T]` component sets, deterministic queries, and deferred `CommandBuffer` flushing.

[English](#english) | [简体中文](#简体中文)

---

## English

### Features

- **Generational entities**: `Entity { id: U32, gen: U32 }` with id `0` reserved for `Entity.Null()`. Destroying an entity increments its generation; `IsAlive`, component lookups/removals, and queries reject stale handles after id reuse.
- **Generic `Storage[T]` sparse set**: compact `denseData: List[T]`, parallel `denseEntities: List[Entity]` and `denseGen: List[U32]`, and sparse `sparse: List[I32]` id-to-slot map. `Insert` validates generations (stale handles rejected; a newer generation lazily replaces a stale occupant in place), and `Remove`/`Take` use `O(1)` swap-remove compaction.
- **World lifecycle and limits**: `EcsLimits { maxEntities: I64 = 10000000 }`, fallible `Spawn()` returning `.Err(.LimitExceeded)`, `Despawn()` incrementing generations and reusing free ids, `Reserve` with budget checks, `IsAlive`, `EntityCount`, and ascending-id `Entities()`.
- **Automatic component cleanup**: `World.Add` registers each `Storage` once for per-world cleanup on `Despawn`; storage generation checks also isolate stale handles if a storage is used standalone.
- **Deterministic queries with minimal-driver selection**: free `Query2`/`Query3` and `World.Query2`/`Query3` iterate the smallest dense storage (`O(min(|A|,|B|))` probes); results are in the driver storage's dense order (no global sort, preserving the `O(min)` complexity). Also provides `Query1`, `ForEach2`, and `Each1`/`Each2`/`Each3`.
- **Deferred `CommandBuffer`**: records spawn, despawn, add/set, and remove operations; `World.Flush(var cmd)` applies them in FIFO order at a safe point outside iteration. Deferred `Spawn` returns a placeholder entity (`Entity.IsPending() == true`) resolved by `CommandBuffer.Resolve` after flush.
- **Zero-allocation dense iteration**: public read-only dense/sparse views (`denseEntities`, `denseData`, `denseGen`, `sparse`) plus `DenseEntities()`/`DenseData()` accessors support allocation-free system loops (`BenchIterate100kTwoComponents`: `0 B`, `0 allocs`).
- **Structured errors**: `EcsErrorKind { DeadEntity; LimitExceeded; InvalidConfig }` and `EcsError { kind, message }` with `ToString` starting with `"ecs: "`.
- **Zero `unsafe`, zero FFI, zero third-party dependencies**.

### Installation

```toml
[dependencies]
ecs = { pkg = "lin-community/ecs", version = ">=0.1.0" }
```

Or with the CLI: `lin add lin-community/ecs --as ecs`, then:

```lin
import ecs
```

### Quick Start

```lin
import ecs

struct Position {
	x: F64
	y: F64
}

struct Velocity {
	dx: F64
	dy: F64
}

pub fun Main() {
	let world = ecs.World.New()
	let positions = ecs.Storage[Position].New()
	let velocities = ecs.Storage[Velocity].New()

	let e1 = match world.Spawn() {
		.Ok(e) => e
		.Err(err) => {
			Println(err.ToString())
			return
		}
	}
	let e2 = match world.Spawn() {
		.Ok(e) => e
		.Err(err) => {
			Println(err.ToString())
			return
		}
	}

	match world.Add(positions, e1, Position{ x: 1.0; y: 2.0 }) {
		.Ok(_) => {}
		.Err(err) => Println(err.ToString())
	}
	match world.Add(velocities, e1, Velocity{ dx: 0.5; dy: 0.0 }) {
		.Ok(_) => {}
		.Err(err) => Println(err.ToString())
	}
	_ = world.Add(positions, e2, Position{ x: 4.0; y: 4.0 })

	// Minimal-driver query: only alive entities owning both components.
	let moving = world.Query2(positions, velocities)
	for i in 0..moving.Len() {
		let e = moving[i]
		match world.Get(positions, e) {
			.Some(p) => Println("moving entity #" + (e.id as I64).ToString() + " x=" + p.x.ToString())
			.None => {}
		}
	}

	// Despawn cleans registered storages and invalidates e1's old generation.
	if world.Despawn(e1) {
		Println("alive=" + world.EntityCount().ToString())
	}
	let reused = match world.Spawn() {
		.Ok(e) => e
		.Err(_) => ecs.Entity.Null()
	}
	Println("old alive? " + world.IsAlive(e1).ToString()) // false
	Println("new alive? " + world.IsAlive(reused).ToString()) // true
}
```

### CommandBuffer Example

```lin
import ecs

let world = ecs.World.New()
let health = ecs.Storage[I64].New()
let e = world.Spawn() ?? ecs.Entity.Null()
_ = world.Add(health, e, 10)

// Record changes while iterating existing dense data; no structural mutation happens yet.
var cb = ecs.CommandBuffer.New()
cb.Add(health, e, 20)
let deferred = cb.Spawn()
cb.Add(health, deferred, 99)
cb.Remove(health, e)

match world.Flush(var cb) {
	.Ok(_) => {
		let spawned = match cb.Resolve(deferred) {
			.Some(x) => x
			.None => ecs.Entity.Null()
		}
		// spawned is alive with health=99; e has no health component.
		_ = spawned
	}
	.Err(err) => Println(err.ToString())
}
```

### Zero-Allocation Dense Iteration

For custom systems, bind the public read-only dense/sparse views outside the loop and keep the generation check:

```lin
let posData = positions.denseData
let posEnts = positions.denseEntities
let velData = velocities.denseData
let velGen = velocities.denseGen
let velSparse = velocities.sparse
var sum: F64 = 0.0
var k = 0
for k < posData.Len() {
	let e = posEnts[k]
	let slot = velSparse[e.id as I64]
	if slot >= 0 {
		let s = slot as I64
		if velGen[s] == e.gen {
			sum += posData[k].x
		}
	}
	k += 1
}
```

The direct fields are provided for read-only iteration performance. Mutating `denseData`, `denseEntities`, `denseGen`, or `sparse` directly can break the sparse/dense invariant; use the `Storage` and `World` methods for mutation and call `CheckInvariants()` in diagnostics/tests.

### Public API

**Entity**

- `Entity { pub id: U32; pub gen: U32 }`
- `Entity.Null() -> Entity`, `IsNull()`, `IsPending()`, `IsValid()`, `Equals(other) -> Bool`, `Pack() -> U64`, `ToString() -> String`
- `PENDING_GEN: U32 = 0xFFFF_FFFF`, `MAX_LIVE_GEN: U32 = 0xFFFF_FFFE`

**Errors and Limits**

- `EcsErrorKind { DeadEntity; LimitExceeded; InvalidConfig }`
- `EcsError { pub kind: EcsErrorKind; pub message: String }`, `EcsError.New(kind, message)`, `ToString()` -> `"ecs: <Kind>: <message>"`
- `EcsLimits { pub maxEntities: I64 = 10000000 }`, `EcsLimits.Default()`

**Storage[T]** (boxed handle: `Storage[T].New() -> ^Storage[T]`)

- Fields (read-only convention): `pub denseEntities: List[Entity]`, `pub denseData: List[T]`, `pub denseGen: List[U32]`, `pub sparse: List[I32]`
- `New()`, `WithCapacity(cap)`, `Len()`, `IsEmpty()`, `SparseLen()`, `DenseIndex(e) -> I64`, `EntityAt(slot)`, `ValueAt(slot)`
- `DenseEntities() -> List[Entity]`, `DenseData() -> List[T]`
- `Insert(e, value) -> Unit ! EcsError`, `Set(e, value) -> Unit ! EcsError`, `Get(e) -> ?T`, `TryGet(e) -> T ! EcsError`, `Has(e) -> Bool`, `Remove(e) -> Bool`, `Take(e) -> ?T`, `Clear()`
- `Entities() -> List[Entity]`, `ForEach(cb)`, `ClaimRegistration() -> Bool`, `CheckInvariants() -> Bool`

**World** (boxed handle: `World.New() -> ^World`)

- `New()`, `NewWithLimits(limits: EcsLimits) -> ^World ! EcsError`, `NewWithLimit(maxEntities: I64) -> ^World ! EcsError`
- `Spawn() -> Entity ! EcsError`, `TrySpawn() -> Entity ! EcsError`, `Create() -> Entity ! EcsError`, `Despawn(e) -> Bool`, `Destroy(e) -> Bool`
- `IsAlive(e)`, `EntityCount()`, `FreeCount()`, `Entities() -> List[Entity]`, `Reserve(additional) -> Unit ! EcsError`, `Flush(var cmd: CommandBuffer) -> Unit ! EcsError`
- `Register[T](slot)`, `Add[T](slot, e, value) -> Unit ! EcsError`, `Set[T](slot, e, value) -> Unit ! EcsError`
- `Get[T](slot, e) -> ?T`, `TryGet[T](slot, e) -> T ! EcsError`, `Has[T](slot, e) -> Bool`, `Remove[T](slot, e) -> Bool`, `Take[T](slot, e) -> ?T`
- `Query1[T](slot)`, `Query2[A, B](slotA, slotB)`, `Query3[A, B, C](slotA, slotB, slotC)` -> `List[Entity]`
- `ForEach2[A, B](slotA, slotB, cb)`, `Each1`, `Each2`, `Each3`
- Free functions: `Query2[A, B](sa, sb)`, `Query3[A, B, C](sa, sb, sc)`, `ForEach2[A, B](sa, sb, cb)`

**CommandBuffer** (value handle: `CommandBuffer.New() -> CommandBuffer`)

- `New()`, `Len()`, `PendingCount()`, `Clear()`
- `Spawn() -> Entity` (pending placeholder), `Despawn(e)`, `Add[T](slot, e, value)`, `Set[T](slot, e, value)`, `Remove[T](slot, e)`
- `Apply(world) -> Unit ! EcsError`, `Resolve(e) -> ?Entity`

### Performance Baselines

Environment: isolated official **Lin 0.20.2 (`aarch64-macos`)**, command:

```bash
lin bench . --samples 5 --time 200ms
```

| Benchmark | Median | +/- | Mean | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchIterate100kTwoComponents` | 4.6 ms | 10.1% | 4.6 ms | 661.8 MB/s | 0 B | 0 |
| `BenchSpawnDespawn10k` | 7.4 ms | 13.1% | 7.3 ms | - | 0 B | 0 |
| `BenchStorageInsertRemove10k` | 4.0 ms | 13.5% | 4.1 ms | - | 0 B | 0 |
| `BenchQuery2Sparse100k` | 4.0 ms | 19.4% | 4.3 ms | - | 762.3 KB | 15 |
| `BenchCommandBufferApply1k` | 841.1 us | 16.2% | 942.2 us | - | 63.4 KB | 1017 |

**Bottleneck note (honest measurement, no checks skipped)**: `BenchIterate100kTwoComponents` traverses 100,000 two-component entities through the generation-checked dense/sparse path with **0 B / 0 allocs**, rotating two deterministic 100k datasets. The reference target is `< 1 ms / 0 allocs`; the measured `4.6 ms` is dominated by Lin 0.20.2's safe `List` indexing cost (isolated tuning measured ~1.2 ms for one bare 100k `List` loop and ~2.1 ms for a two-list indexed scan with no ECS logic, before generation checks and sparse lookup). No `unsafe`, pointer tricks, caches, or skipped validation are used. `BenchQuery2Sparse100k` chooses the smaller storage as the driver and returns results in dense order without sorting (`O(min(|A|,|B|))`); its allocation is the returned snapshot list. `BenchCommandBufferApply1k` allocates one closure per queued command (1000 commands + bookkeeping) by design.

### Known Limitations

- **Explicit component storage only**: no runtime type reflection/erasure; create one `Storage[T]` per component type and pass it explicitly to `World` operations.
- **One world per `Storage`**: automatic despawn cleanup is registered once per storage via an internal flag. Do not share one `Storage` between worlds; create separate storages per world. Storage generation checks still prevent stale handles from overwriting newer-generation components.
- **World-local handles**: numeric `(id, gen)` handles are not globally unique across worlds; do not mix handles between worlds.
- **Upper entity budget**: `World.Spawn()` returns `.Err(.LimitExceeded)` at `maxEntities` (default 10,000,000); `NewWithLimits`/`NewWithLimit` reject non-positive limits with `.InvalidConfig`.
- **Query result order**: `Query2`/`Query3` return results in the driver storage's dense order and do not globally sort, preserving `O(min)` complexity. Free `Query2`/`Query3` operate purely on storages; use `World.Query2`/`Query3` when World liveness filtering is needed.
- **CommandBuffer semantics**: placeholders are `Entity`s with `gen == PENDING_GEN`; they must be resolved by an earlier `Spawn` command before `Add`/`Remove`/`Despawn` in the same buffer. `World.Flush(var cb)` runs FIFO, clears the queue on success, and stops at the first error after clearing remaining operations; resolved spawns stay available via `Resolve` until `Clear`. Deferred despawn/remove of dead/missing targets are no-ops. `CommandBuffer` is a value handle over boxed state; pass a mutable binding to `Flush`.
- **Public dense/sparse fields**: exposed for zero-allocation custom iteration; direct writes can violate invariants. Use methods for mutation and `CheckInvariants()` to verify.
- **Sparse memory grows with largest id**: storing a component for an entity with a large id allocates sparse slots up to that id (exercised by the 1,000,000-id test).
- **Generation retirement**: real generations stop at `MAX_LIVE_GEN` (`0xFFFF_FFFE`); an id at that generation is not returned to the free list. `PENDING_GEN` is reserved for command placeholders.
- **Concurrency**: concurrent mutation of a world/storage is not synchronized; concurrent read-only queries and independent per-coroutine worlds are supported and tested under `--race`.
- No serialization, reflection, scheduler, or system graph; this package provides the storage, world lifecycle, queries, and deferred command core only.

### Development

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache .
lin test --no-cache --race .
lin bench . --samples 5 --time 200ms
```

Tests cover entity generations and stale-handle rejection, dense/sparse/generation invariants, swap-remove compaction, large sparse ids, multi-world isolation, query filtering/driver selection, CommandBuffer ordering/deferred flush/error paths, model differential checks, a 100,000-entity batch lifecycle with reuse and no cross-talk, linear scaling, and 8-coroutine shared-read/independent-world stress.

### License

Apache-2.0

---

## 简体中文

### 功能特性

- **代际实体句柄**：`Entity { id: U32, gen: U32 }`，`id` 为 `0` 保留给 `Entity.Null()`。销毁实体时代际递增；id 复用后 `IsAlive`、组件查询/移除与查询都会拒绝旧句柄。
- **泛型 `Storage[T]` 稀疏集**：紧凑 `denseData: List[T]` + 平行 `denseEntities: List[Entity]` 与 `denseGen: List[U32]` + 稀疏映射 `sparse: List[I32]`（实体 id → dense 槽位）。`Insert` 验证代际（旧句柄拒绝；更新代际可原地惰性替换过期占用），`Remove`/`Take` 以 `O(1)` swap-remove 压缩。
- **World 生命周期与预算**：`EcsLimits { maxEntities: I64 = 10000000 }`，`Spawn()` 超限返回 `.Err(.LimitExceeded)`，`Despawn()` 递增代际并复用空闲 id，`Reserve` 带预算检查，提供 `IsAlive`、`EntityCount` 与按 id 升序的 `Entities()`。
- **组件自动清理**：`World.Add` 每个 `Storage` 仅登记一次，`Despawn` 时清理全部已登记存储；独立使用 `Storage` 时也由代际校验隔离旧句柄。
- **最小驱动集查询**：自由函数 `Query2`/`Query3` 与 `World.Query2`/`World.Query3` 始终遍历最小 dense 存储（`O(min(|A|,|B|))` 次成员探测）；结果按驱动存储的 dense 顺序返回（不做全局排序，保持 `O(min)` 复杂度）。另提供 `Query1`、`ForEach2` 与 `Each1`/`Each2`/`Each3`。
- **延迟 `CommandBuffer`**：记录 spawn、despawn、add/set、remove；在迭代外安全点调用 `World.Flush(var cmd)` 按 FIFO 批量执行。延迟 `Spawn` 返回占位实体（`Entity.IsPending() == true`），flush 后可用 `CommandBuffer.Resolve` 取得真实实体。
- **dense 迭代零分配**：公开只读 dense/sparse 视图（`denseEntities`、`denseData`、`denseGen`、`sparse`）与 `DenseEntities()`/`DenseData()` 访问器，支持零分配系统循环（`BenchIterate100kTwoComponents`：`0 B`、`0 allocs`）。
- **结构化错误**：`EcsErrorKind { DeadEntity; LimitExceeded; InvalidConfig }` 与 `EcsError { kind, message }`，`ToString` 以 `"ecs: "` 开头。
- **零 `unsafe`、零 FFI、零第三方依赖**。

### 安装

```toml
[dependencies]
ecs = { pkg = "lin-community/ecs", version = ">=0.1.0" }
```

或使用命令行：`lin add lin-community/ecs --as ecs`，随后：

```lin
import ecs
```

### 快速开始

```lin
import ecs

struct Position {
	x: F64
	y: F64
}

struct Velocity {
	dx: F64
	dy: F64
}

pub fun Main() {
	let world = ecs.World.New()
	let positions = ecs.Storage[Position].New()
	let velocities = ecs.Storage[Velocity].New()

	let e1 = match world.Spawn() {
		.Ok(e) => e
		.Err(err) => {
			Println(err.ToString())
			return
		}
	}
	let e2 = match world.Spawn() {
		.Ok(e) => e
		.Err(err) => {
			Println(err.ToString())
			return
		}
	}

	match world.Add(positions, e1, Position{ x: 1.0; y: 2.0 }) {
		.Ok(_) => {}
		.Err(err) => Println(err.ToString())
	}
	match world.Add(velocities, e1, Velocity{ dx: 0.5; dy: 0.0 }) {
		.Ok(_) => {}
		.Err(err) => Println(err.ToString())
	}
	_ = world.Add(positions, e2, Position{ x: 4.0; y: 4.0 })

	// 最小驱动集查询：仅返回同时拥有两个组件的存活实体。
	let moving = world.Query2(positions, velocities)
	for i in 0..moving.Len() {
		let e = moving[i]
		match world.Get(positions, e) {
			.Some(p) => Println("moving entity #" + (e.id as I64).ToString() + " x=" + p.x.ToString())
			.None => {}
		}
	}

	// 销毁会清理已登记存储，并使 e1 旧代际句柄失效。
	if world.Despawn(e1) {
		Println("alive=" + world.EntityCount().ToString())
	}
	let reused = match world.Spawn() {
		.Ok(e) => e
		.Err(_) => ecs.Entity.Null()
	}
	Println("old alive? " + world.IsAlive(e1).ToString()) // false
	Println("new alive? " + world.IsAlive(reused).ToString()) // true
}
```

### CommandBuffer 示例

```lin
import ecs

let world = ecs.World.New()
let health = ecs.Storage[I64].New()
let e = world.Spawn() ?? ecs.Entity.Null()
_ = world.Add(health, e, 10)

// 遍历已有 dense 数据时只记录变更，不立即发生结构修改。
var cb = ecs.CommandBuffer.New()
cb.Add(health, e, 20)
let deferred = cb.Spawn()
cb.Add(health, deferred, 99)
cb.Remove(health, e)

match world.Flush(var cb) {
	.Ok(_) => {
		let spawned = match cb.Resolve(deferred) {
			.Some(x) => x
			.None => ecs.Entity.Null()
		}
		// spawned 存活且 health=99；e 已无 health 组件。
		_ = spawned
	}
	.Err(err) => Println(err.ToString())
}
```

### 零分配 dense 迭代

自定义系统可将公开只读 dense/sparse 视图绑定到循环外，并保留代际校验：

```lin
let posData = positions.denseData
let posEnts = positions.denseEntities
let velData = velocities.denseData
let velGen = velocities.denseGen
let velSparse = velocities.sparse
var sum: F64 = 0.0
var k = 0
for k < posData.Len() {
	let e = posEnts[k]
	let slot = velSparse[e.id as I64]
	if slot >= 0 {
		let s = slot as I64
		if velGen[s] == e.gen {
			sum += posData[k].x
		}
	}
	k += 1
}
```

公开字段用于只读遍历性能；直接修改 `denseData`、`denseEntities`、`denseGen` 或 `sparse` 可能破坏稀疏/稠密不变量。修改请使用 `Storage`/`World` 方法，并可在诊断或测试中调用 `CheckInvariants()`。

### 公开 API

**Entity**

- `Entity { pub id: U32; pub gen: U32 }`
- `Entity.Null() -> Entity`、`IsNull()`、`IsPending()`、`IsValid()`、`Equals(other) -> Bool`、`Pack() -> U64`、`ToString() -> String`
- `PENDING_GEN: U32 = 0xFFFF_FFFF`、`MAX_LIVE_GEN: U32 = 0xFFFF_FFFE`

**错误与预算**

- `EcsErrorKind { DeadEntity; LimitExceeded; InvalidConfig }`
- `EcsError { pub kind: EcsErrorKind; pub message: String }`、`EcsError.New(kind, message)`、`ToString()` -> `"ecs: <Kind>: <message>"`
- `EcsLimits { pub maxEntities: I64 = 10000000 }`、`EcsLimits.Default()`

**Storage[T]**（盒装句柄：`Storage[T].New() -> ^Storage[T]`）

- 字段（约定只读）：`pub denseEntities: List[Entity]`、`pub denseData: List[T]`、`pub denseGen: List[U32]`、`pub sparse: List[I32]`
- `New()`、`WithCapacity(cap)`、`Len()`、`IsEmpty()`、`SparseLen()`、`DenseIndex(e) -> I64`、`EntityAt(slot)`、`ValueAt(slot)`
- `DenseEntities() -> List[Entity]`、`DenseData() -> List[T]`
- `Insert(e, value) -> Unit ! EcsError`、`Set(e, value) -> Unit ! EcsError`、`Get(e) -> ?T`、`TryGet(e) -> T ! EcsError`、`Has(e) -> Bool`、`Remove(e) -> Bool`、`Take(e) -> ?T`、`Clear()`
- `Entities() -> List[Entity]`、`ForEach(cb)`、`ClaimRegistration() -> Bool`、`CheckInvariants() -> Bool`

**World**（盒装句柄：`World.New() -> ^World`）

- `New()`、`NewWithLimits(limits: EcsLimits) -> ^World ! EcsError`、`NewWithLimit(maxEntities: I64) -> ^World ! EcsError`
- `Spawn() -> Entity ! EcsError`、`TrySpawn() -> Entity ! EcsError`、`Create() -> Entity ! EcsError`、`Despawn(e) -> Bool`、`Destroy(e) -> Bool`
- `IsAlive(e)`、`EntityCount()`、`FreeCount()`、`Entities() -> List[Entity]`、`Reserve(additional) -> Unit ! EcsError`、`Flush(var cmd: CommandBuffer) -> Unit ! EcsError`
- `Register[T](slot)`、`Add[T](slot, e, value) -> Unit ! EcsError`、`Set[T](slot, e, value) -> Unit ! EcsError`
- `Get[T](slot, e) -> ?T`、`TryGet[T](slot, e) -> T ! EcsError`、`Has[T](slot, e) -> Bool`、`Remove[T](slot, e) -> Bool`、`Take[T](slot, e) -> ?T`
- `Query1[T](slot)`、`Query2[A, B](slotA, slotB)`、`Query3[A, B, C](slotA, slotB, slotC)` -> `List[Entity]`
- `ForEach2[A, B](slotA, slotB, cb)`、`Each1`、`Each2`、`Each3`
- 自由函数：`Query2[A, B](sa, sb)`、`Query3[A, B, C](sa, sb, sc)`、`ForEach2[A, B](sa, sb, cb)`

**CommandBuffer**（值句柄：`CommandBuffer.New() -> CommandBuffer`）

- `New()`、`Len()`、`PendingCount()`、`Clear()`
- `Spawn() -> Entity`（待解析占位实体）、`Despawn(e)`、`Add[T](slot, e, value)`、`Set[T](slot, e, value)`、`Remove[T](slot, e)`
- `Apply(world) -> Unit ! EcsError`、`Resolve(e) -> ?Entity`

### 性能基线

环境：隔离官方 **Lin 0.20.2（`aarch64-macos`）**，命令：

```bash
lin bench . --samples 5 --time 200ms
```

| 基准用例 | Median | +/- | Mean | 吞吐 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchIterate100kTwoComponents` | 4.6 ms | 10.1% | 4.6 ms | 661.8 MB/s | 0 B | 0 |
| `BenchSpawnDespawn10k` | 7.4 ms | 13.1% | 7.3 ms | - | 0 B | 0 |
| `BenchStorageInsertRemove10k` | 4.0 ms | 13.5% | 4.1 ms | - | 0 B | 0 |
| `BenchQuery2Sparse100k` | 4.0 ms | 19.4% | 4.3 ms | - | 762.3 KB | 15 |
| `BenchCommandBufferApply1k` | 841.1 us | 16.2% | 942.2 us | - | 63.4 KB | 1017 |

**瓶颈说明（如实测量，未跳过任何校验）**：`BenchIterate100kTwoComponents` 通过带代际校验的 dense/sparse 路径遍历 10 万个双组件实体，实测 **0 B / 0 allocs**，并轮转两组确定性 10 万数据集。参考目标为 `< 1 ms / 0 allocs`；实测 `4.6 ms` 主要受 Lin 0.20.2 安全 `List` 索引开销影响（隔离调优测得单个裸 10 万 `List` 循环约 1.2 ms，双表索引扫描无 ECS 逻辑约 2.1 ms，尚未计入代际校验与稀疏查表）。实现未使用 `unsafe`、指针技巧、隐藏缓存或跳过校验。`BenchQuery2Sparse100k` 选择较小存储作为驱动集，不排序直接按 dense 顺序返回（`O(min(|A|,|B|))`）；其分配来自返回快照列表。`BenchCommandBufferApply1k` 按设计为每条排队命令分配一个闭包（1000 条命令及簿记）。

### 已知限制

- **仅显式组件存储**：无运行时类型反射/擦除；每种组件类型创建一个 `Storage[T]`，显式传给 `World` 操作。
- **一个 `Storage` 仅属一个 World**：自动销毁清理按存储内部标志只登记一次；不要在多个 World 间共享同一 `Storage`，每个 World 使用独立存储。存储代际校验仍可防止旧句柄覆盖新代际组件。
- **World 局部句柄**：`(id, gen)` 数值在跨 World 时不具备全局唯一性；不要跨 World 混用句柄。
- **实体上限**：达到 `maxEntities`（默认 10,000,000）后 `World.Spawn()` 返回 `.Err(.LimitExceeded)`；`NewWithLimits`/`NewWithLimit` 对非正上限返回 `.InvalidConfig`。
- **查询结果顺序**：`Query2`/`Query3` 按驱动存储的 dense 顺序返回，不做全局排序，保持 `O(min)` 复杂度。自由 `Query2`/`Query3` 仅基于存储；需要 World 存活性过滤时使用 `World.Query2`/`World.Query3`。
- **CommandBuffer 语义**：占位实体为 `gen == PENDING_GEN` 的 `Entity`，同一缓冲区内必须先有 `Spawn` 命令解析后才能被 `Add`/`Remove`/`Despawn` 使用。`World.Flush(var cb)` 按 FIFO 执行；成功后清空队列，遇首个错误时清空剩余命令并返回错误；已解析的 spawn 结果保留至 `Clear` 前可供 `Resolve` 查询。对已死亡实体或缺失组件的延迟 `Despawn`/`Remove` 为幂等空操作。`CommandBuffer` 是盒装状态的值句柄；传给 `Flush` 需使用可变绑定。
- **公开 dense/sparse 字段**：为支持零分配自定义遍历而公开；直接写入可能破坏不变量。修改请使用方法，并用 `CheckInvariants()` 校验。
- **稀疏数组随最大 id 增长**：为大 id 实体插入组件会分配直到该 id 的稀疏槽位（测试覆盖 1,000,000 id）。
- **代际退役**：真实代际上限为 `MAX_LIVE_GEN`（`0xFFFF_FFFE`）；达到该代际的 id 销毁后不再进入空闲复用列表。`PENDING_GEN` 保留给命令占位符。
- **并发**：不支持无同步地并发修改同一 World/存储；支持并发只读查询与每协程独立 World，并在 `--race` 下覆盖。
- 不包含序列化、反射、调度器或系统图；本包仅提供存储、World 生命周期、查询与延迟命令核心。

### 开发

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache .
lin test --no-cache --race .
lin bench . --samples 5 --time 200ms
```

测试覆盖实体代际与过期句柄拒绝、dense/sparse/代际不变量、swap-remove 压缩、大稀疏 id、多 World 隔离、查询过滤/驱动集选择、CommandBuffer 顺序/延迟 flush/错误路径、模型差分对拍、10 万实体批量生命周期与复用防串号、线性扩展测试，以及 8 协程共享只读查询 + 独立 World 并发压测。

### 许可证

Apache-2.0
