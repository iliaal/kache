# Local Rust cache patches

The `all-in` branch starts at `2f29e5bdc346afc124ec7f5cdf836f8cc8bee43b` on `kunobi-ninja/kache` main. Apply the rows in order. The deployment ledger at `~/.local/share/kache-local/ledger.json` records the installed source tree and binary hashes.

| Upstream PR | Branch | Source | Applied | Change |
| --- | --- | --- | --- | --- |
| Local | `perf/rust-repeat-edit` | `46f735e3` | `f759c897` | Look up repeated edits after reverts when no donor is available. |
| [#2306](https://github.com/kunobi-ninja/kache/pull/2306) | `perf/concurrent-seed-imports` | `f583e14a` | `36be9910` | Allow parallel worktrees to import the same incremental seed. |
| [#2308](https://github.com/kunobi-ninja/kache/pull/2308) | `perf/rust-cache-retention` | `34433a6d` | `4dc2267c` | Weigh rebuild cost when choosing which artifacts to evict. |
| [#2308](https://github.com/kunobi-ninja/kache/pull/2308) | `perf/rust-cache-retention` | `ed6b9b28` | `3632696a` | Discount superseded dev builds and preserve fresh entries. |
| [#2309](https://github.com/kunobi-ninja/kache/pull/2309) | `perf/rust-worktree-dedup` | `f1472f56` | `3e2a5c29` | Share eligible read-only Linux archives during target seeding. |
| [#2310](https://github.com/kunobi-ninja/kache/pull/2310) | `perf/rust-key-computation` | `bf8116ba` | `bf07b71a` | Skip canonicalization for confirmed missing linker candidates. |
| [#2311](https://github.com/kunobi-ninja/kache/pull/2311) | `perf/rust-lazy-deps` | `9727fb13` | `abf709da` | Prepare private incremental graphs only when compilation starts. |
| [#2312](https://github.com/kunobi-ninja/kache/pull/2312) | `perf/rust-overlap-restore` | `f66742f8` | `6d994c28` | Overlap read-only Cargo probes with daemon seeding. |
| [#2313](https://github.com/kunobi-ninja/kache/pull/2313) | `perf/rust-memory-admission` | `7a47fc2f` | `887ad4d0` | Pace active incremental compiles through the shared scheduler. |
| Local | `perf/rust-batch-restore` | `019606ef` | `a58f1c3d` | Remember unsupported Linux reflinks per worker and donor. |

The two local experiments have no upstream PR. Caching repeat edits can increase cache size. Skipping unsupported reflinks reduced failed system calls without a consistent startup improvement.

## Sync and verify

1. Fetch both remotes. Fast-forward `main` to the verified upstream base and sync the fork. Preserve the last deployed commit until the replacement passes verification.
2. Check each source commit for ancestry or an equivalent patch in the new base. Inspect squash merges separately. Remove a row only once the base contains its behavior. Retire a branch only when all its work is accounted for and no open PR needs it.
3. Replay remaining commits with `git cherry-pick -x`. Keep the repeated-root check before reserving a lazy seed. Keep the checked archive fallback when a reflink fails or is skipped. Update both commit columns if the source or replay changes.
4. Run `just check` with the Rust wrapper disabled. Build both binaries from the same clean tree with `RUSTC_WRAPPER= KACHE_VERSION="2.5.1+all-in.$(git rev-parse --short=12 HEAD)" cargo build --locked --release -p kache --bin kache --bin kache-engine`. Use the new Cargo package version when the base changes.
5. Verify an isolated Cargo miss and hit, then switch both binaries while builds are idle. Restart the daemon, verify the running executable, and update the deployment ledger. Keep one rollback pair.
