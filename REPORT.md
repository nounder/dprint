# dprint Codebase Architecture Report

## Executive Summary

**dprint** is a high-performance, pluggable code formatter written in Rust. It uses a sophisticated WebAssembly-based plugin system, single-threaded async architecture with Tokio, and advanced concurrency management to efficiently format code files in parallel.

---

## 1. ARCHITECTURE OVERVIEW

### 1.1 Project Structure

The project is organized as a Rust workspace with 6 crates:

```
/home/user/dprint/
├── crates/
│   ├── dprint/          # Main CLI application
│   ├── core/            # Core formatting engine
│   ├── dprint-core-macros/  # Procedural macros
│   ├── development/     # Development utilities
│   └── test-plugin/     # Test WASM plugins (v3 & v4)
```

**Key Files:**
- Main entry: `crates/dprint/src/main.rs:34` - Single-threaded Tokio runtime
- Core library: `crates/core/src/lib.rs` - Formatting primitives
- Workspace manifest: `Cargo.toml` - Workspace definition

### 1.2 Core Architecture Pattern

**Single-threaded async foundation + blocking thread pool:**
- Main runtime: `tokio::runtime::Builder::new_current_thread()` (main.rs:34)
- Blocking operations: `tokio::task::spawn_blocking()` for I/O-intensive tasks
- This prevents blocking the async runtime during file I/O or WASM operations

---

## 2. WEBASSEMBLY SYSTEM (PLUGIN ARCHITECTURE)

### 2.1 WebAssembly Engine

**Engine:** Wasmer 6.1.0-rc.3
**Compiler:** Cranelift JIT
**Location:** `crates/dprint/Cargo.toml:56`

```toml
[dependencies]
wasmer = { version = "=6.1.0-rc.3", default-features = false, features = ["cranelift"] }
```

### 2.2 Plugin Types

dprint supports two plugin types:

1. **WASM Plugins** (Primary)
   - Location: `crates/dprint/src/plugins/implementations/wasm/`
   - Schema versions: V3 (legacy) and V4 (current)
   - Isolated execution in dedicated threads

2. **Process Plugins** (Secondary)
   - Location: `crates/dprint/src/plugins/implementations/process/`
   - External executables communicating via stdin/stdout
   - JSON-RPC message passing

### 2.3 WASM Loading Process

**Discovery and Loading Flow:**

1. **Plugin Resolution** (`crates/dprint/src/plugins/resolver.rs`)
   - Resolves plugin URLs from configuration
   - Checks cache for existing plugins
   - Downloads if necessary

2. **Download and Caching** (`crates/dprint/src/utils/url.rs`)
   - Uses `ureq` HTTP client
   - Three-tier caching:
     - In-memory (RefCell HashMap)
     - Persistent manifest (plugin info + hash + timestamp)
     - Filesystem locks for process coordination
   - SHA256 checksum verification

3. **Module Compilation** (`crates/dprint/src/plugins/implementations/wasm/load_instance.rs`)
   - Compiles WASM to native code using Wasmer/Cranelift
   - Serializes compiled module using `rkyv` (zero-copy deserialization)
   - Cache location: `~/.cache/dprint/plugins/{plugin_name}/{version}-{wasmer_version}-{system_key}`

4. **Instance Pool Creation** (`crates/dprint/src/plugins/implementations/wasm/instance_pool.rs:44-91`)
   - Creates pool of reusable WASM instances
   - Each instance runs on dedicated blocking thread
   - Message-passing architecture for isolation

### 2.4 WASM Execution Model

**Isolation Architecture:**

```
Main Thread (Tokio)
    ↓
Instance Pool
    ↓
┌─────────────────────────────┐
│ WASM Instance 1 (Thread 1) │
│ WASM Instance 2 (Thread 2) │
│ WASM Instance N (Thread N) │
└─────────────────────────────┘
```

Each WASM instance:
- Runs on dedicated blocking thread (prevents runtime blocking)
- Communicates via message passing (crossbeam channels)
- Maintains isolated memory space
- Reusable within pool (avoids re-instantiation overhead)

**Code Location:** `crates/dprint/src/plugins/implementations/wasm/instance.rs:178-239`

### 2.5 WASM Plugin Schema

**V4 Schema** (Current):
- Configuration resolution
- File matching patterns
- Config diagnostics
- Format text operations
- Host format callback support

**V3 Schema** (Legacy):
- Basic formatting operations
- Limited configuration

**Location:** `crates/dprint/src/plugins/implementations/wasm/create_identity_import_object.rs`

---

## 3. LIBRARIES AND DEPENDENCIES

### 3.1 Core Dependencies

**From `crates/dprint/Cargo.toml`:**

| Library | Version | Purpose |
|---------|---------|---------|
| `tokio` | 1.42.0 | Async runtime (single-threaded mode) |
| `wasmer` | 6.1.0-rc.3 | WebAssembly execution engine |
| `rkyv` | 0.8.11 | Zero-copy serialization for WASM modules |
| `ureq` | 2.12.1 | HTTP client (synchronous) |
| `ignore` | 0.4.23 | File walking + gitignore parsing |
| `parking_lot` | 0.12.3 | Efficient synchronization primitives |
| `crossbeam-channel` | 0.5.14 | Multi-producer multi-consumer channels |
| `serde` | 1.0.216 | Serialization/deserialization |
| `anyhow` | 1.0.95 | Error handling |
| `sha2` | 0.10.8 | SHA256 checksums |

### 3.2 Async Runtime

**Tokio Configuration:**
```rust
// crates/dprint/src/main.rs:34
tokio::runtime::Builder::new_current_thread()
    .enable_all()
    .build()
    .unwrap()
```

**Why single-threaded?**
- dprint manages its own thread pool for WASM instances
- Simpler concurrency model for CLI application
- Blocking operations offloaded to `spawn_blocking()`

---

## 4. FILE FETCHING MECHANISM

### 4.1 HTTP Client

**Library:** `ureq` 2.12.1 (synchronous HTTP client)
**Location:** `crates/dprint/src/utils/url.rs`

### 4.2 Fetching Process

**Agent Pooling:**
```rust
// crates/dprint/src/utils/url.rs:93-116
lazy_static! {
    static ref AGENT_CACHE: Mutex<HashMap<(Cow<'static, str>, Option<String>), Agent>> =
        Mutex::new(HashMap::new());
}
```

Agents cached by: `(scheme, proxy_url)`

**Retry Logic:**
- Maximum 3 attempts
- Exponential backoff with logging
- Location: `crates/dprint/src/utils/url.rs:118-150`

### 4.3 Caching Strategy

**Three-tier caching:**

1. **In-memory Cache**
   - `RefCell<HashMap<Url, HttpUrlDownloadResult>>`
   - Valid for current session only

2. **Persistent Manifest**
   - Stores plugin metadata + hash + timestamp
   - Location: `~/.cache/dprint/`
   - Prevents re-downloads across sessions

3. **Filesystem Locks**
   - `fslock` library for cross-process coordination
   - Prevents concurrent downloads of same plugin

**Code Location:** `crates/dprint/src/cache/manifest.rs`

### 4.4 Proxy Support

**Environment Variables:**
- `HTTP_PROXY` / `http_proxy`
- `HTTPS_PROXY` / `https_proxy`
- `NO_PROXY` / `no_proxy` - comma-separated list of hosts to skip

**Implementation:** `crates/dprint/src/utils/url.rs:64-91`

---

## 5. THREADING AND CONCURRENCY MANAGEMENT

### 5.1 Thread Budget

**Calculation:**
```rust
// crates/dprint/src/format.rs:62-68
let max_threads = std::thread::available_parallelism()
    .map(|n| n.get())
    .unwrap_or(4);

let process_plugin_count = plugins.process_plugin_count();
let thread_budget = max_threads.saturating_sub(process_plugin_count + 1);
```

**Formula:** `available_parallelism() - (process_plugin_count + 1)`

### 5.2 Custom Concurrency Primitive: UnsyncSemaphore

**Location:** `crates/dprint/src/utils/unsync.rs`

**Why custom semaphore?**
- Standard Tokio semaphore is `Send`
- dprint uses single-threaded runtime (non-`Send` context)
- Implements semaphore using `Rc<RefCell<...>>` instead of `Arc<Mutex<...>>`

**Key Operations:**
```rust
pub async fn acquire(&self, count: usize) -> UnsyncSemaphorePermit
pub fn try_acquire(&self, count: usize) -> Option<UnsyncSemaphorePermit>
pub fn add_permits(&self, count: usize)
pub fn remove_permits(&self, count: usize)
```

### 5.3 Per-Group Fairness

**Problem:** Different file types/plugins shouldn't monopolize thread pool

**Solution:** Separate semaphore for each plugin/file group

**Code Location:** `crates/dprint/src/format.rs:125-150`

```rust
// Create semaphore per plugin group
let plugin_semaphores: HashMap<PluginName, Rc<UnsyncSemaphore>> =
    plugins.iter()
        .map(|plugin| (plugin.name(), Rc::new(UnsyncSemaphore::new(initial_permits))))
        .collect();
```

### 5.4 Adaptive CPU Throttling

**Algorithm:**

1. **Initial grace period:** 5 seconds full parallelism
2. **Monitoring:** Check CPU usage every 2 seconds
3. **Adjustment:**
   - If CPU > threshold: decrease permits
   - If CPU < threshold: increase permits
   - Limits: 1 to `thread_budget`

**Code Location:** `crates/dprint/src/format.rs:212-279`

```rust
// Sample every 2 seconds
const SAMPLE_INTERVAL: Duration = Duration::from_secs(2);

// Monitor thread
tokio::spawn(async move {
    tokio::time::sleep(Duration::from_secs(5)).await; // grace period

    loop {
        let current_cpu = get_cpu_usage();

        if current_cpu > threshold {
            // Decrease parallelism
            for semaphore in &semaphores {
                semaphore.remove_permits(1);
            }
        } else {
            // Increase parallelism
            for semaphore in &semaphores {
                semaphore.add_permits(1);
            }
        }

        tokio::time::sleep(SAMPLE_INTERVAL).await;
    }
});
```

### 5.5 Slow Format Detection

**Warning Threshold:** 10 seconds per file

**Implementation:** `crates/dprint/src/format.rs:350-365`

Logs warning if formatting single file exceeds threshold.

---

## 6. PERFORMANCE CONSIDERATIONS

### 6.1 Implemented Optimizations

**1. WASM Instance Pooling**
- Avoids repeated instantiation overhead
- Reuses compiled modules
- Location: `crates/dprint/src/plugins/implementations/wasm/instance_pool.rs`

**2. Compiled Module Caching**
- Uses `rkyv` for zero-copy deserialization
- Serialized to filesystem after first compilation
- Location: `crates/dprint/src/plugins/implementations/wasm/load_instance.rs:60-85`

**3. Incremental Formatting Cache**
- Tracks file hash + format result
- Skips formatting if hash unchanged
- Location: `crates/dprint/src/cache/incremental.rs`

**4. Blocking Thread Pool**
- Offloads I/O to dedicated threads
- Prevents blocking Tokio runtime
- Uses `tokio::task::spawn_blocking()`

**5. HTTP Connection Pooling**
- Reuses `ureq::Agent` instances
- Cached by scheme + proxy
- Location: `crates/dprint/src/utils/url.rs:93-116`

**6. Two-Threaded File Walking**
- One thread for `fs::read_dir`
- One thread for glob matching
- Reduces I/O wait time
- Location: `crates/dprint/src/utils/glob/glob.rs`

### 6.2 Stability Validation

**Non-idempotent Plugin Detection:**

Runs formatting up to 5 times to ensure output is stable:

```rust
// crates/dprint/src/format.rs:450-485
for attempt in 0..5 {
    let formatted = format_text(text);
    if formatted == text {
        break; // Stable
    }
    text = formatted;
}

if attempt == 5 {
    warn!("Plugin produced unstable output");
}
```

### 6.3 Performance Monitoring

**CPU Usage Tracking:**
- Uses `sysinfo` crate for CPU metrics
- Monitors system-wide CPU usage
- Adjusts parallelism dynamically

**Progress Reporting:**
- Real-time progress bar with `indicatif`
- Shows: formatted count / total files / errors
- Location: `crates/dprint/src/commands/format.rs`

---

## 7. FILE PROCESSING AND INCLUSION

### 7.1 File Discovery Flow

**Process:**

1. **Configuration Loading** (`crates/dprint/src/resolution.rs:470-499`)
   - Searches for: `.dprint.json`, `dprint.json`, `.dprint.jsonc`, `dprint.jsonc`
   - Traverses ancestor directories if not found
   - Supports multi-config discovery in descendant directories

2. **File Walking** (`crates/dprint/src/utils/glob/glob.rs`)
   - Custom two-threaded implementation:
     - **Thread 1:** `ReadDirRunner` - handles `fs::read_dir` calls
     - **Thread 2:** `GlobMatchingProcessor` - handles glob matching
   - Communication: `Arc<SharedState>` with `parking_lot::Mutex` + `Condvar`
   - Starts from specified directory, walks recursively

3. **Pattern Matching** (`crates/dprint/src/patterns.rs`)
   - Applies include patterns
   - Applies exclude patterns
   - Respects gitignore rules
   - Filters by file extensions

### 7.2 Glob Pattern Support

**Library:** `ignore` crate 0.4.23

**Pattern Types:**
- `**/*` - Wildcard recursion
- `**/*.{ts,js,tsx}` - Brace expansion
- `!pattern` - Negation
- `**/filename` - Specific file names
- Absolute patterns (converted to relative)

**Pattern Processing:**
- CLI patterns: resolved relative to CWD
- Config patterns: resolved relative to config file location
- All backslashes → forward slashes (cross-platform)

**Code Location:** `crates/dprint/src/patterns.rs:184-235`

### 7.3 Default Exclusions

**Always Excluded:**
- `.git` directories (hardcoded in glob.rs:274)
- `**/node_modules` (unless `--allow-node-modules` flag used)

**Exclude Logic:**
```rust
// crates/dprint/src/patterns.rs:167-179
if !args.allow_node_modules {
    let node_modules_exclude = String::from("**/node_modules");
    excludes.push(node_modules_exclude);
}
```

### 7.4 Configuration Options

**Config File Schema:** `website/src/assets/schemas/v0.json`

```json
{
  "includes": ["**/*.{ts,js,tsx,jsx}"],
  "excludes": ["**/node_modules", "**/dist"]
}
```

**CLI Arguments:**
- `--include <pattern>` - Add include pattern
- `--exclude <pattern>` - Add exclude pattern
- `--include-override <pattern>` - Override config includes
- `--exclude-override <pattern>` - Override config excludes
- `--allow-node-modules` - Allow formatting node_modules
- `--staged` - Format only git-staged files

**Code Location:** `crates/dprint/src/arg_parser.rs:214-222`

---

## 8. GIT IGNORE SUPPORT

### 8.1 Current Implementation

**Status:** ✅ **Fully Implemented**

**Library:** `ignore` crate 0.4.23
**Location:** `crates/dprint/src/utils/gitignore.rs`

### 8.2 How It Works

**Key Components:**

1. **`DirGitIgnores`** - Represents resolved gitignore for a directory
2. **`GitIgnoreTree<TEnvironment>`** - Manages hierarchical gitignore resolution

**Resolution Process:**

1. Reads `.gitignore` in each directory during traversal
2. Builds parent/child hierarchy
3. Respects `.git` directory boundaries (stops upward search)
4. Supports negation patterns (`!pattern`)
5. Caches resolved gitignores for performance

**Boundary Detection:**
```rust
// crates/dprint/src/utils/gitignore.rs:78-84
fn resolve_gitignore_in_dir(&mut self, dir_path: &Path, maybe_parent: Option<&Path>)
    -> Option<Rc<DirGitIgnores>>
{
    if let Some(parent) = maybe_parent {
        // Stop searching if parent has .git directory
        if self.environment.path_exists(parent.join(".git")) {
            return None;
        }
    }
}
```

### 8.3 Explicit Include Override

Users can override gitignore exclusions:

```rust
// crates/dprint/src/utils/gitignore.rs:92-101
// Override gitignore to include these paths
for path in &self.include_paths {
    if let Ok(suffix) = path.strip_prefix(dir_path) {
        // Add whitelist patterns
    }
}
```

---

## 9. GIT SUBMODULES SUPPORT

### 9.1 Current Status

**Status:** ❌ **Not Implemented**

**Evidence:**
- No references to `.gitmodules` found
- No submodule detection logic
- Grep search: 0 matches for "submodule" in `crates/dprint/src/`

### 9.2 Current Behavior

**What happens today:**
- dprint traverses into submodules as regular directories
- Each submodule's `.gitignore` is respected (if present)
- Submodule boundaries are NOT detected
- No special handling or awareness

### 9.3 How to Implement Submodule Support

**Implementation Strategy:**

**1. Detection Phase** (during file walking):
```rust
// Pseudo-code for crates/dprint/src/utils/glob/glob.rs
fn should_enter_directory(dir: &Path) -> bool {
    // Check if directory is a git submodule
    if is_git_submodule(dir) {
        // Apply submodule policy
        return !config.exclude_submodules;
    }
    true
}

fn is_git_submodule(dir: &Path) -> bool {
    // Look for .git file (not directory) in submodule
    let git_path = dir.join(".git");
    if git_path.is_file() {
        // Read .git file, check if it contains "gitdir:" reference
        if let Ok(content) = fs::read_to_string(git_path) {
            return content.starts_with("gitdir:");
        }
    }
    false
}
```

**2. Configuration Option**:
```json
// Add to dprint.json schema
{
  "excludeSubmodules": false,  // Default: format submodules
  "submoduleHandling": "auto" | "include" | "exclude"
}
```

**3. Alternative: `.gitmodules` Parsing**:
```rust
// Parse .gitmodules file at repo root
use git2::Repository;

fn detect_submodules(repo_root: &Path) -> HashSet<PathBuf> {
    let gitmodules_path = repo_root.join(".gitmodules");
    // Parse INI-style format
    // Extract [submodule "name"] sections with path = ...
}
```

**Recommended Approach:**
- Check for `.git` **file** (vs directory) in subdirectories
- This is faster than parsing `.gitmodules`
- Works even if `.gitmodules` is outdated

**Code Integration Points:**
1. `crates/dprint/src/utils/glob/glob.rs:136-155` - Add submodule check
2. `crates/dprint/src/configuration/mod.rs` - Add config option
3. `website/src/assets/schemas/v0.json` - Update schema

---

## 10. GIT WORKTREES SUPPORT

### 10.1 Current Status

**Status:** ❌ **Not Implemented**

**Evidence:**
- No references to "worktree" in codebase
- Grep search: 0 matches for "worktree" in `crates/dprint/src/`

### 10.2 Current Behavior

**What happens today:**
- Worktrees treated as regular directories
- `.git` file in worktree (reference to main git dir) causes traversal to stop
- No special handling or awareness

### 10.3 How to Implement Worktree Support

**Implementation Strategy:**

**1. Worktree Detection**:

Git worktrees have a `.git` **file** (not directory) containing:
```
gitdir: /path/to/main/.git/worktrees/branch-name
```

```rust
// Pseudo-code for crates/dprint/src/utils/glob/glob.rs
fn is_git_worktree(dir: &Path) -> bool {
    let git_path = dir.join(".git");
    if git_path.is_file() {
        if let Ok(content) = fs::read_to_string(git_path) {
            // Check if points to .git/worktrees/
            return content.contains("/worktrees/");
        }
    }
    false
}
```

**2. Handle `.git` File vs Directory**:

Currently, dprint stops traversal when it encounters `.git` directory:
```rust
// crates/dprint/src/utils/glob/glob.rs:274
if entry_name == ".git" {
    continue; // Skip .git directories
}
```

**Update to:**
```rust
if entry_name == ".git" {
    // Allow .git files (worktrees/submodules), skip .git directories
    if git_path.is_dir() {
        continue;
    }
}
```

**3. Configuration Option**:
```json
{
  "includeWorktrees": true,  // Default: format worktrees
  "worktreeHandling": "auto" | "include" | "exclude"
}
```

**4. Alternative: Use `git2` Library**:
```rust
// Add to Cargo.toml
[dependencies]
git2 = "0.18"

// Detection code
use git2::Repository;

fn detect_worktrees(repo_root: &Path) -> Vec<PathBuf> {
    if let Ok(repo) = Repository::open(repo_root) {
        // List worktrees via git2 API
        // repo.worktrees() - available in newer git2 versions
    }
}
```

**Recommended Approach:**
- Distinguish `.git` file from `.git` directory
- Allow traversal when `.git` is a file (indicates worktree/submodule)
- Respect gitignore in worktree root
- No special configuration needed (just works)

**Code Integration Points:**
1. `crates/dprint/src/utils/glob/glob.rs:274` - Update `.git` skip logic
2. `crates/dprint/src/utils/gitignore.rs:78-84` - Update boundary detection
3. Optional: Add config option for explicit control

---

## SUMMARY TABLE

| Feature | Status | Library/Location | Notes |
|---------|--------|------------------|-------|
| **WASM Engine** | ✅ Implemented | Wasmer 6.1.0-rc.3 + Cranelift | `crates/dprint/src/plugins/implementations/wasm/` |
| **Async Runtime** | ✅ Implemented | Tokio 1.42.0 (single-threaded) | `crates/dprint/src/main.rs:34` |
| **HTTP Client** | ✅ Implemented | ureq 2.12.1 | `crates/dprint/src/utils/url.rs` |
| **File Walking** | ✅ Implemented | Custom two-threaded | `crates/dprint/src/utils/glob/glob.rs` |
| **Glob Patterns** | ✅ Implemented | ignore 0.4.23 | `crates/dprint/src/patterns.rs` |
| **Gitignore** | ✅ Implemented | ignore 0.4.23 | `crates/dprint/src/utils/gitignore.rs` |
| **Concurrency** | ✅ Implemented | Custom UnsyncSemaphore + adaptive CPU throttling | `crates/dprint/src/utils/unsync.rs` |
| **Caching** | ✅ Implemented | Three-tier (memory, manifest, filesystem) | `crates/dprint/src/cache/` |
| **Submodules** | ❌ Not Implemented | N/A | See Section 9 for implementation guide |
| **Worktrees** | ❌ Not Implemented | N/A | See Section 10 for implementation guide |

---

## KEY ARCHITECTURAL DECISIONS

1. **Single-threaded async runtime** - Simplifies concurrency model, offloads blocking work
2. **WASM instance pooling** - Avoids re-instantiation overhead
3. **Custom semaphore** - Required for non-Send single-threaded context
4. **Adaptive CPU throttling** - Prevents system overload during parallel formatting
5. **Per-group fairness** - Ensures different file types don't monopolize threads
6. **Two-threaded file walking** - Overlaps I/O and glob matching for performance
7. **Three-tier caching** - Balances speed (memory) and persistence (filesystem)
8. **Compiled module serialization** - Zero-copy deserialization with `rkyv`

---

## PERFORMANCE CHARACTERISTICS

**Strengths:**
- ✅ Efficient WASM execution via Cranelift JIT
- ✅ Reusable instance pool avoids instantiation overhead
- ✅ Incremental cache skips unchanged files
- ✅ Adaptive parallelism prevents CPU saturation
- ✅ HTTP connection pooling reduces latency
- ✅ Zero-copy WASM module deserialization

**Potential Improvements:**
- Consider multi-threaded Tokio runtime for larger workloads
- Add file watching for incremental formatting
- Implement WASM Ahead-of-Time (AOT) compilation for faster startup
- Add WASM SIMD support when stabilized

---

## CONCLUSION

The dprint codebase demonstrates sophisticated engineering with a well-designed plugin architecture, efficient concurrency management, and comprehensive file processing capabilities. The WebAssembly-based plugin system provides isolation and extensibility, while the adaptive CPU throttling ensures optimal performance across different system configurations.

Key areas for future enhancement include git submodule and worktree support, which would improve integration with complex git repository structures. The implementation guides provided in Sections 9 and 10 offer clear pathways for adding these features.
