# Disk usage MCP and scan memory

Design for upstream 8c97f44. Local installation on the requesting Mac is authorized. This fork keeps normal GUI launch and the existing document model, including its legacy walker, package settings, sorting and file actions.

## Problem and scope

The parallel scanner retains every name and node in worker arenas until the app has built a second, editable FSItem tree. An agent asking for the ten largest files shouldn't pay for either tree. The GUI still needs the tree for treemaps, selection and editing.

* Add a native `--mcp` entry before AppKit startup in the same Xcode target. Use newline-delimited JSON-RPC over stdio. No network listener, service, runtime dependency or saved scan data.
* `disk_overview` gives agents volume capacity and starting points. `disk_usage` takes one folder and ranks immediate children, nested folders and files by allocated or logical bytes. Return exact byte counts, scope, coverage, errors and paths usable in another call. Keep calls read-only under the client's normal macOS permissions.
* Share the scanner's bulk metadata decoding, exclusions and hardlink set. Use a single depth-first traversal for queries, retaining only active directory buffers, the top results and multiply linked inode IDs. Descend into packages. Never traverse child symlinks or nested mounts. Count a multiply linked file at its first encountered path. The GUI keeps its existing ordered settlement. Allocated bytes are estimates of disk usage, especially on APFS with cloned blocks.
* Reduce the GUI's per-item cost while retaining edit behavior. Remove redundant node pointers and boxed size storage. Measure peak and retained memory with the same native scan and model on a real folder before and after.
* Verify Release build, app model, known fixture including hardlinks and sparse files, MCP discovery, cancellation, invalid inputs, actual folders and an agent drill-down using the installed command. Check totals against independent metadata. Roll back with `codex mcp remove disk_inventory` and remove this local app bundle.

## Not needed now

No deletion tools, privilege changes, remote service, publication or persisted index. Revisit parallel queries or caching only if real repeat scans require it. Revisit the GUI representation beyond local storage savings if the interactive tree remains the limiting cost.

## Release review

Implemented on `local/disk-inventory-mcp`. The two MCP tools run in the same binary as the GUI. The client can use [stdio discovery](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio) or the [initialize handshake](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle). A serial queue runs a single query at a time and the reader accepts cancellation. The server caps each ranking at 50, examples at three, and outstanding calls at 16. Timeouts return explicitly partial data. Blocking filesystem calls can outlast the cooperative budget.

The GUI retains both size values and an editable model. The raw scanner stores names inline, without a parent pointer. Each item boxes its current size on demand, shares immutable names through an 8,192-slot table scoped to tree construction, and allocates an empty folder's child array on first insert. On arm64, fixed storage went from 64 to 48 bytes per scan node and 112 to 96 bytes per FSItem. The name table borrows bytes from the still-live scan and strings from items already in the tree. It goes away before the arena does.

The local Release build passed the [build and test commands](../BUILD.md#local-mcp-build), model edits, folder rescans, cancellation during a live scan, a one-second partial scan, 100 consecutive calls, SDK discovery and a Codex app-server drill-down in a test configuration. A separate self-review covered request validation, bounds, cancellation, memory lifetimes and accounting. Clang analysis found no new warnings after fixes. Three existing warnings in the legacy FSItem enumerator and kind lookup were reproduced on the upstream source. No independent reviewer was used.

The requested rollout is limited to installing the verified bundle in Applications and registering it in local Codex via the commands in BUILD.md. Verify the installed signature and hash, repeat the integration tests, check Codex discovery and query returned directories. Compare selected totals with stat or du. Observe error counts and budget flags per call. No remote release or changes to macOS access settings.

## Installed verification, 18 December 2026

Built and installed implementation `bab87d3` on macOS 26.6.2 arm64 with Xcode 27.0. The installed binary matched the Release build byte for byte and passed strict signature verification. Codex reported the server connected, discovered both tools and returned a child total matching a fresh scan of that folder. Existing Codex settings were unchanged. All six integration tests also passed against the installed executable.

| Story | Correctness | Simplicity | Performance | Agent use |
| --- | --- | --- | --- | --- |
| Operator opens the LLVM folder | Treemap, size ranking, type breakdown and disclosure worked for 9,528 files | Existing app launch | Under one second in the window | The same folder can be queried headlessly |
| Agent investigates a large sparse VM image | Allocated bytes matched the filesystem block count | Overview, usage, then reuse a returned path | The first scan took 13 ms | The tool returns both sizes and paths |
| Agent encounters protected or slow storage | An unreadable subtree and a one-second timeout were both flagged | Same usage tool | Results available at the time budget on the local test | Narrow the path when partial, never infer an empty folder |
| Agent repeats a query | 1,500 successful scans in one process after cancellation | No index to invalidate | RSS 10.2 to 11.0 MiB on the small source tree | No scan IDs or lifecycle commands |

Median peak resident memory over three fresh processes on the same Homebrew tree (270,287 entries) was 89.0 MiB upstream, 78.8 MiB for the revised GUI scanner/model, and 11.3 MiB for MCP. Both GUI runs used the Release objects in `tests/model-scan.m` without a window. MCP avoids the editable tree. All three returned 11,987,808,256 allocated bytes. The serial query took 2.40 s versus 1.57 s for the revised parallel model. Keep the simpler single traversal for now. Large trees may require narrower queries, and GUI memory still scales with visible tree contents.
