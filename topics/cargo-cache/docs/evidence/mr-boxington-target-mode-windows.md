# Mr. Boxington target mode on Windows

## Question

How long does the default `github-cache-mode: target` save take on a GitHub-hosted Windows runner when a dependency change forces a new cache entry, and does the action's unit-use pruning apply there?

## Test Setup

These are observations from an ordinary push CI job in one public Rust workspace (a desktop app with a web server and engine crates), not a controlled trial. Both jobs ran on 2026-12-15 on the same commit, with mbx 2.1.0 and `jdx/mr-boxington-action` v1.10.0 at its defaults (`backend: github`, `github-cache-mode: target`). The commit changed `Cargo.lock` and one crate manifest, so the dependency-keyed primary key missed and the restore used a restore key from the previous commit. Each job ran `mbx clippy --locked --workspace --all-targets` and `mbx nextest run --locked --workspace`, then the action's post step saved a new entry. Runners were `windows-latest` and `ubuntu-latest`, 4 vCPUs each.

## Observations

| Phase                                         | `windows-latest`                         | `ubuntu-latest`                                               |
| --------------------------------------------- | ---------------------------------------- | ------------------------------------------------------------- |
| Restore (action main step)                    | 2m11s                                    | 1m11s                                                         |
| Clippy                                        | 2m12s                                    | 24s                                                           |
| Test                                          | 8m15s                                    | 3m54s                                                         |
| Post step total                               | 9m41s                                    | 1m07s                                                         |
| Post step: listing Cargo's packages           | 29.0 s                                   | 1.9 s                                                         |
| Post step: archiving and uploading            | 544.6 s                                  | 62.1 s                                                        |
| Target entry, uncompressed upload size        | 2,953,779,646 bytes                      | not recorded in the log                                       |
| Incremental-state entry                       | 1,791,980,731 bytes, saved in 179.65 s   | saved in 18.58 s                                              |
| Unit-use report                               | none                                     | "did not use 141 of the 1431 build units in the target directory" |
| `mbx gc` result                               | evicted 0 objects                        | evicted 0 objects                                             |
| Job wall time                                 | 22m47s                                   | 7m08s                                                         |

On Windows, the action ran Git for Windows' `tar.exe` with `--use-compress-program "zstd -T0"`. The target archive took about 5m55s from the `tar` command to the first upload progress line and about 9 s to upload at 169–342 MB/s. The incremental-state archive took about 2m55s before its upload began. Linux ran `/usr/bin/tar` with `zstdmt`.

On the previous commit, whose primary key hit exactly, the Windows post step took 29 s and the job 7m17s.

## Interpretation

- The Windows cost is local archive creation, not upload. With target mode's default payload, a Windows job that writes a new entry spends about 9 minutes in the post step for a target tree of this size; Linux writes the same kind of entry in about 1 minute.
- Unit-use pruning ([action PR #130](https://github.com/jdx/mr-boxington-action/pull/130), released in v1.9.0) runs only on Linux. `tracksUnitUse()` in [`src/unit-use.ts`](https://github.com/jdx/mr-boxington-action/blob/v1.10.0/src/unit-use.ts) returns true only when `process.platform === 'linux'`, and the Windows log has no unit-use report. Windows and macOS entries keep the earlier package-name pruning.
- Every new dependency key on Windows pays the full save. Pushes that leave `Cargo.lock` and manifests unchanged hit the exact key and skip the save.

## Follow-up: the repository cache budget

Two pushes later, the same repository held 11.27 GB of Actions cache entries against the 10 GB default: one Windows target entry (1.89 GB), two Windows incremental-state entries keyed by commit (2.43 GB and 2.44 GB), one Linux target entry (1.99 GB), two Linux incremental-state entries (0.75 GB each), and mise tool caches. Eviction had removed the Windows target entry the next push needed, so that push's Windows job logged no cache hit, finished the restore step in 3 s, compiled from scratch (Clippy 9m24s, Test 9m49s), and was cancelled by its 25-minute job timeout while the post step was archiving the new target entry.

- With the default target payload, each push to the default branch saves a new incremental-state entry keyed by commit. On Windows those were about 2.4 GB each, so two Windows pushes and one Linux push are enough to pass 10 GB.
- A job timeout shorter than a cold build plus a full save leaves the next job cold as well. Size the timeout for the cold case, or raise the repository's cache limit.
- Neither `incremental: "false"` nor object mode was measured here as a way to stay under the budget.

## Limitations

- One job per platform, on one workload and one commit; no repeat samples.
- The Linux target entry's byte size was not printed in the log, so the archive sizes are not compared directly.
- Object mode was not run in the same batch, so this page does not show whether `github-cache-mode: objects` is faster end to end on Windows.
