---
name: qemu-hvdbt
description: Update, rebuild or test qemu-hvdbt, the QEMU build linked against the HybridHypervisor x86 engine (MacPorts port in macports-custom, Homebrew formula in homebrew-custom). Use to move it to a new QEMU release, pick up engine changes, release a new QEMU patch file from the brad/qemu fork, or benchmark it on the test Mac.
---

# qemu-hvdbt

> **Machines and paths.** This names roles, not machines: **the test Mac** (Apple silicon, macOS 27, Xcode 27, reached with `ssh $TEST_MAC`) and **the Intel Mac** (macOS 26, Xcode 26.3, where Claude's shell runs). `$SRC` is where the repositories are checked out, `$BENCH` the engine test bench on the test Mac, `$GLTEST` the GL test directory (test disk images, `run*.sh`, `tools/winid`, a CGWindowList helper that prints window ids) and `$W11D_TOOLS` the Windows debugging tools. Keep your own host names, paths and addresses in your Claude memory or a `CLAUDE.local.md`, not in this repository.

## The pieces

| Piece | Where |
|---|---|
| Engine source | git.brad-x.com/brad/HybridHypervisor. `main` holds upstream's engine plus our changes; fixes go in by PR. Releases are annotated tags named `hvdbt-YYYY.MM.DD` on `main`. |
| QEMU changes | git.brad-x.com/brad/qemu (public fork), one branch per QEMU version (`hvdbt-11.2`), one commit per change. `HVDBT.md` there explains it. **The only place to change QEMU.** |
| Patch file | A release of the fork, tag `v11.2.0-hvdbt.N`, with one file `qemu-11.2.0-hvdbt.N.patch`. |
| Formula | `homebrew-custom/Formula/qemu-hvdbt.rb` (GitHub brad-x/homebrew-custom). |
| Port | `macports-custom/emulators/qemu-hvdbt/Portfile` (Gitea brad/macports-custom): `qemu_patch`, `engine_tag` and their checksums. |
| vmctl's own QEMU | `qemu/sources.list` in brad/vmctl (rows `qemu`, `qemu-patch`, `engine`); see the `vmctl-dev` skill. |
| Test box | Test Mac, `ssh $TEST_MAC`, `$BENCH` (bench scripts, Alpine ISO, Debian image). |

The port, the formula and vmctl all apply the same patch file to the official archive from qemu.org: an archive made by git lacks QEMU's subprojects. Both packages build on Apple silicon and Intel; the engine is linked in on Apple silicon only (`--hvdbt-engine=<engine checkout>`, `libEngine.a`), and is turned on at run time with `LC_HVDBT=1`.

In the commit "add the hvdbt hybrid engine glue" (`target/i386/tcg/system/hvdbt.c`), keep the `include/qemu/timer.h` part on a QEMU bump: `cpu_get_host_ticks` on arm64 macOS returns `mach_absolute_time() * 125 / 3`, the engine's own TSC steps. Without it the guest's TSC jumps at every hand-off.

State on 2026-12-29: fork release `v11.2.0-hvdbt.3`, engine tag `hvdbt-2026.12.28`, port revision 10, formula revision 9.

Keep the change to `util/fdmon-poll.c` on a QEMU bump, unless upstream has it: macOS's `select()`, which `g_poll()` uses there, can lose a wakeup when two threads wait for the same descriptor. A vCPU then waits forever for a finished block request, holding the BQL.

## Change QEMU

1. Commit on the version's branch in the fork, one commit per change, through a PR. Take over a change from UTM or upstream with the source in the message.
2. `scripts/hvdbt-release.sh v11.2.0-hvdbt.N <folder>` tags the release, makes the patch file and checks that it applies to QEMU's archive. Push the tag and attach the file: `tea release create <tag> --repo brad/qemu --title <tag> --asset <file>`.
3. Bump the three users: port (rmd160, sha256, size, `revision`), formula (sha256, `revision`), and `qemu/sources.list` in vmctl. The packages can't be tested by others before the release is public.

The fork's `AGENTS.md` (QEMU's own) applies: an `AI-used-for:` trailer in each commit, and nothing written by AI goes to QEMU's maintainers. A report or patch for upstream is the user's to write.

## A QEMU that hangs

- Leave it running. 0% CPU and no answer at the QMP socket mean that QEMU itself is stuck, not the guest. `sample <pid> 2 -file <file>` shows where each thread waits; the released binaries have few symbols, but the build tree's binary with the same UUID (`dwarfdump --uuid`) has them.
- A debugger can't attach to the released binary. Build one that reports its own state (for example after 3 s in `aio_poll()`: notifier, bottom halves, thread pool, requests in flight), and boot copies in a loop.
- Loop on copies only: `cp -c` of the disk, `efi_vars.fd` and the `tpm` folder takes no time on APFS. Copy them while the VM is off. Loops with a rare hang can't prove a fix: find the cause and test that by itself.

To move to a new QEMU version, follow "A new QEMU version" in `HVDBT.md` (`git rebase --onto`), and drop what upstream has taken over. If `meson_options.txt` changed, regenerate `scripts/meson-buildoptions.sh`: `meson introspect --buildoptions` piped into `scripts/meson-buildoptions.py`, with the build's pyvenv python.

Packaging gotchas:
- Check a PR is still open before pushing more commits to its branch. Commits pushed after a merge never land; they need a new PR (and another revision bump).
- `sudo port install` of a version_revision that is already installed does nothing, even from a changed port directory. To rebuild the same revision on the test Mac: `sudo port -N -f uninstall qemu-hvdbt @<version>_<rev>+<variants>`, then install.
- `port clean --work` needs the variants of the build it should clean (`+gl`).

## Pick up engine changes

1. Change HybridHypervisor through a branch and a PR into `main`. If `hvdbt.c` in brad/qemu has to change with it, make a release there too: the glue and the engine ABI (`Sources/CEngine/include/engine_abi.h`) must match.
2. Tag the result `hvdbt-<date>` (annotated, `git tag -a`, like the others; `hvdbt-2026.12.07` slipped through as a lightweight tag) and push the tag. Download `https://git.brad-x.com/brad/HybridHypervisor/archive/<tag>.tar.gz` twice and check the sha256 matches both times (Gitea's archives are stable). Update the resource in the formula, and `engine_tag` plus the checksums in the port.
3. Check the new engine against Windows with the `hvdbt-windows-test` skill:
   - `aescheck 150 4` must report 0 bad blocks;
   - several fresh-overlay hash boots must all show 0 differing lines.
4. If the engine came from the fork itself, re-split it: `git subtree split --prefix=Source/HybridHypervisor <ref>`, then rebase onto our `main` (which has an extra LICENSE/README commit).

## Build and test (on the test Mac)

- Port. MacPorts drops to the `macports` user, which can't read your home directory:
  ```sh
  cp -R $SRC/macports-custom/emulators/qemu-hvdbt /Users/Shared/qemu-hvdbt-port/
  chmod -R a+rX /Users/Shared/qemu-hvdbt-port
  cd /Users/Shared/qemu-hvdbt-port/qemu-hvdbt && sudo port -N destroot   # about 20 min with dependencies
  ```
  Failure logs go to `/opt/local/var/macports/logs/_Users_Shared_qemu-hvdbt-port_qemu-hvdbt/qemu-hvdbt/main.log`. Clean up afterwards with `sudo port clean --all` and by removing the `/Users/Shared` copy. Never commit the `work` symlink `port` leaves in a port directory.
- Formula: test it in a disposable macOS VM on the test Mac, not on the Macs themselves (a build installs about 50 formulae). Copy it to `$(brew --repo <tap>)/Formula/`, then `HOMEBREW_NO_AUTO_UPDATE=1 brew reinstall --build-from-source <tap>/qemu-hvdbt` and `brew test`.
- Check the binary:
  - `codesign -d --entitlements - qemu-system-x86_64` must show `com.apple.security.hypervisor` (our meson change does the signing).
  - To run a destroot binary that isn't installed, pass `-L <destroot>/opt/local/share/qemu`, via a small wrapper script.
- Benchmark:
  ```sh
  cd $BENCH
  QEMU=./wrapper.sh CPU=Haswell-noTSX ./bench3.sh run1 "" LC_HVDBT=1
  QEMU=./wrapper.sh CPU=Haswell-noTSX SMP=4 ./bench3.sh run4 "" LC_HVDBT=1
  ```
  - The stderr must contain `hvdbt: the engine takes over`.
  - Reference on 2026-12-01: boot about 5.3s; loop 1.9s; sha256 1.34s with hash `a6d72ac7…6484`; 500×true 0.87s; dd 0.66s. Plain TCG boots in 18s, with the loop at 17s.
  - `debbench.sh` boots Debian 13. The first boot answers the prompts itself and takes several minutes.

## The +gl variant (MacPorts only)

`qemu-hvdbt +gl` adds virtio-gpu 3D: OpenGL through virgl on ANGLE/Metal, and Vulkan through Venus on MoltenVK. The Homebrew formula has no equivalent.

- **Dependencies:** `libepoxy +egl`, `angle` (our copy of MacPorts' port with a default `+metal` variant) and `virglrenderer-venus` (UTM's fork). The fork conflicts with MacPorts' `virglrenderer`. All three live in macports-custom `graphics/`.
- **Patches:** all in the fork, along with the rest.
- **Display:** `-display cocoa,gl=es`, `sdl,gl=es`, or `vmctl` (the window in vmctl). virgl and Venus work on Apple silicon and Intel.
- **Testing:** use the `gl-stack-test` skill (`run-x86.sh` on the test Mac).

## Compressed firmware

MacPorts installs files APFS-compressed, and without the commit "file-posix: Fix seeking compressed files on macOS" (QEMU issue #3124) pflash firmware reads as zeros and EFI guests halt at the reset vector. On a QEMU bump, drop it only if upstream has merged it.

## Known build requirements

- Xcode 16 or newer (Swift package). `build.sh` needs `--disable-sandbox` added to `swift_flags` inside the Homebrew or MacPorts sandbox; both recipes patch it in.
- bison 3 or newer (target/hexagon); macOS ships 2.3.
- macOS 27: `--disable-pvg` (`PGTask_t` is obsolete).
- The engine is arm64 only: the meson option errors out on any other host, so leave `--hvdbt-engine` out on Intel.

All repo changes go through a branch and a PR (tea for Gitea, GitHub for homebrew-custom); the user merges.
