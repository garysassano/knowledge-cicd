# Runner Behavior

Notes on how GitHub Actions runners behave underneath a workflow: images, hardware, disks, mounts, and cleanup. Cache capabilities of specific runner providers (RunsOn, Blacksmith, Depot, and others) belong in the cargo-cache topic's [provider pages](../cargo-cache/docs/providers/README.md).

Reviewed: 2026-12-12.

## Hosted runner fleet

- **Jobs can land on AWS.** Since 2026-10-28, standard 2-core and 4-core Linux runners, and compatible 2-core and 4-core larger runners without special configuration, may run on AWS as well as Azure. This is automatic on Free, Pro, and Team; Enterprise Cloud opts in under Enterprise Settings > Policies > Actions > General > Hosted compute cloud providers. Windows runners and runners with private networking stay on Azure. Allowlists must follow the `actions` ranges from `GET https://api.github.com/meta`, not Azure ranges. ([Changelog](https://github.blog/changelog/2026-10-28-github-actions-adds-multi-cloud-compute-to-improve-reliability/))
- **`ubuntu-latest` is Ubuntu 26.04.** The label moved from 24.04 between 2026-10-19 and 2026-11-19; 26.04 removes or changes some preinstalled tools. Pin `ubuntu-24.04` while a workflow still depends on them. ([Changelog](https://github.blog/changelog/2026-09-17-ubuntu-26-generally-available-and-latest-migration/))
- **`ubuntu-slim`** is a 1 vCPU, 5 GB container (not a VM) with a 15-minute job limit, meant for labeling, linting, and API calls. ([Changelog](https://github.blog/changelog/2026-01-22-1-vcpu-linux-runner-now-generally-available-in-github-actions/))
- **arm64 standard runners** (`ubuntu-24.04-arm`, `ubuntu-26.04-arm`, `windows-11-arm`) work in private repositories since 2026-01-29 with two vCPUs, four in public repositories, and count towards plan minutes. ([Changelog](https://github.blog/changelog/2026-01-29-arm64-standard-runners-are-now-available-in-private-repositories/))
- **JavaScript actions run on Node 24.** Node 20 and the `ACTIONS_ALLOW_USE_UNSECURE_NODE_VERSION` opt-out are gone since 2026-09-23; an action still declaring `node20` must be upgraded. ([Changelog](https://github.blog/changelog/2026-09-23-node-20-is-no-longer-available-in-github-actions/))
- **ARM32 job execution** on hosted Linux and Windows runners ended on 2026-12-08. ([Changelog](https://github.blog/changelog/2026-11-12-actions-for-arm32-linux-windows-retirement/))
- **macOS 14** images (`macos-14`, `-large`, `-xlarge`) were retired on 2026-11-02. ([Changelog](https://github.blog/changelog/2026-10-01-github-actions-macos-14-runner-image-retirement/))
- **Docker** on Ubuntu and Windows images is Engine 29.1 with Compose 2.40 or later since 2026-02-09 (not on `ubuntu-slim`). ([Changelog](https://github.blog/changelog/2026-01-30-docker-and-docker-compose-version-upgrades-on-hosted-runners/))
- **Custom images** for larger runners are generally available since 2026-03-26, can build on other custom images since 2026-06-18 ([Changelog](https://github.blog/changelog/2026-06-18-actions-build-custom-images-from-custom-images/)), and RHEL 9 and 10 base images are available for larger runners on Team and Enterprise Cloud since 2026-11-19. ([GA](https://github.blog/changelog/2026-03-26-custom-images-for-github-hosted-runners-are-now-generally-available/), [RHEL](https://github.blog/changelog/2026-11-19-red-hat-enterprise-linux-runner-images-now-generally-available/))

## Self-hosted runners

Registering a runner requires v2.329.0 or later, and a runner more than 30 days behind the latest release stops receiving jobs; on Enterprise Cloud full enforcement began on 2026-09-29. Runners with auto-update disabled, including ARC with `disableUpdate=true`, must be upgraded by hand. `GET /actions/runners/deprecations/{version}` returns the registration and runtime deprecation dates for a version. ([Enforcement](https://github.blog/changelog/2026-09-28-self-hosted-runner-version-enforcement-date-has-moved/), [API](https://github.blog/changelog/2026-09-03-github-actions-early-september-2026-updates/))

## Slow file deletion on Azure-backed runners

Status: measured here on 2026-12-12 ([TRIM benchmark](../../.github/workflows/trim-benchmark.yml), [run 48956124487](https://github.com/garysassano/knowledge-cicd/actions/runs/48956124487), [raw results](data/trim-benchmark-2026-12-12.jsonl)), after a report by Daniel Lockyer on X on 2026-12-11.

Hosted Linux images mount `/` as ext4 with `discard`, so every file delete sends a TRIM for the freed blocks before `rm` returns. On Azure-backed runners that makes deleting many files several times slower; remounting with `nodiscard` removes the cost. On AWS-backed runners the root disk (EBS) advertises no discard support, so the option does nothing and the remount neither helps nor hurts.

The benchmark ran 24 jobs in a public repository: 12 on `ubuntu-latest` (x64, 4 vCPUs; 8 landed on Azure, 4 on AWS as `m8id.xlarge`) and 12 on `ubuntu-26.04-arm` (arm64, 4 vCPUs; all on Azure). Each job deleted a synthetic tree three times in each mode, alternating the order, and then deleted the preinstalled SDKs once in one mode. Times are `rm` plus `sync`, medians over the runs:

| Workload                                   | Machine (root disk)        | Runs   | `discard` | `nodiscard` | Speedup |
| ------------------------------------------ | -------------------------- | ------ | --------- | ----------- | ------- |
| Synthetic tree, 40,100 files, 2.9 GiB      | AWS x64 (EBS)              | 12, 12 | 0.34 s    | 0.33 s      | 1.0×    |
| Synthetic tree                             | Azure x64 (Virtual Disk)   | 18, 18 | 3.35 s    | 0.95 s      | 3.5×    |
| Synthetic tree                             | Azure x64 (NVMe)           | 6, 6   | 8.44 s    | 0.63 s      | 13×     |
| Synthetic tree                             | Azure arm64 (Virtual Disk) | 33, 33 | 8.42 s    | 0.51 s      | 17×     |
| Synthetic tree                             | Azure arm64 (NVMe)         | 3, 3   | 3.65 s    | 0.37 s      | 9.9×    |
| Preinstalled SDKs, 436,000 files, 24.6 GiB | AWS x64 (EBS)              | 2, 2   | 46.0 s    | 45.6 s      | 1.0×    |
| Preinstalled SDKs                          | Azure x64 (Virtual Disk)   | 3, 3   | 57.7 s    | 32.7 s      | 1.8×    |
| Preinstalled SDKs                          | Azure x64 (NVMe)           | 1, 1   | 123.1 s   | 22.5 s      | 5.5×    |
| Preinstalled SDKs, 66,800 files, 9.9 GiB   | Azure arm64 (Virtual Disk) | 5, 6   | 14.7 s    | 3.9 s       | 3.8×    |

- The cost is in `rm` itself; `sync` afterwards took under 0.3 s in every mode.
- Azure runners came with two root disks: a "Virtual Disk" (`/dev/sda1`, most jobs) and an "MSFT NVMe Accelerator" (`/dev/nvme0n1p1`). Both pay for `discard`, and the NVMe one had the slowest single delete (123 s for the SDKs).
- The SDK rows on Azure x64 and AWS have one to three runs per cell, so take them as an order of magnitude. Without `discard`, deleting the x64 SDKs still took 22–46 s, so removing what a job does not need is no substitute for not deleting it.
- Deferred `fstrim -v /` after the deletes took a median of 0.2 s on Azure x64 and 1.5 s on Azure arm64, and failed with "the discard operation is not supported" on AWS.

Because a standard Linux job may run on either cloud (see [Hosted runner fleet](#hosted-runner-fleet)), the same workflow sees either timing. The step does nothing on AWS, so add it unconditionally on hosted Linux VMs:

```yaml
- name: Skip online TRIM for file deletes
  if: runner.environment == 'github-hosted' && runner.os == 'Linux'
  run: sudo mount -o remount,nodiscard /
```

Add it before the first step that deletes many files. Candidates are "free disk space" steps that remove preinstalled SDKs, `cargo clean` or removing `target/`, and cache restores that replace existing trees. Skip it on `ubuntu-slim`, which is a container rather than a VM.

Run one- or two-line host tweaks like `mount -o remount,nodiscard` and `sysctl` tuning (such as `vm.dirty_background_ratio` or `vm.dirty_ratio`) directly in an inline `run:` step rather than pulling in a third-party GitHub Action, which adds supply-chain surface for commands trivial to audit inline.

It is safe on ephemeral runners: the VM is discarded after the job, so blocks left untrimmed cost nothing. On a persistent self-hosted runner, run `fstrim` on a schedule instead of leaving the disk untrimmed. It only affects the filesystem it remounts; if the deleted files live on another mount, remount that one. [RunsOn](runs-on.md) runners run on AWS and do not need it.

To repeat the measurement, run the TRIM benchmark workflow with `gh workflow run trim-benchmark.yml` and compare its `RESULT` lines with the raw results above.
