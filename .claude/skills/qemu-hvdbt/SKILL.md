---
name: qemu-hvdbt
description: Update, rebuild or test qemu-hvdbt, the QEMU build linked against the HybridHypervisor x86 engine (MacPorts port in macports-custom, Homebrew formula in homebrew-custom). Use to move it to a new QEMU release, pick up engine changes, regenerate the patch series, or benchmark it on the test Mac.
---

# qemu-hvdbt

> **Machines and paths.** This names roles, not machines: **the test Mac** (Apple silicon, macOS 27, Xcode 27, reached with `ssh $TEST_MAC`) and **the Intel Mac** (macOS 15, Xcode 26.3, where Claude's shell runs). `$SRC` is where the repositories are checked out, `$BENCH` the engine test bench on the test Mac, `$GLTEST` the GL test directory (test disk images, `run*.sh`, `tools/winid`, a CGWindowList helper that prints window ids) and `$W11D_TOOLS` the Windows debugging tools. Keep your own host names, paths and addresses in your Claude memory or a `CLAUDE.local.md`, not in this repository.

## The pieces

| Piece | Where |
|---|---|
| Engine source | git.brad-x.com/brad/HybridHypervisor. `main` holds upstream nfzerox/VirtualIntelMacOnAppleSilicon `Source/HybridHypervisor` plus our changes (the old `hvdbt` branch is merged into it; fixes go in by PR to `main`). Releases are tags named `hvdbt-YYYY.MM.DD` on `main`. |
| QEMU patch series | `homebrew-custom/patches/qemu-hvdbt/000N-*.patch` (git format-patch output) and the same files as `macports-custom/emulators/qemu-hvdbt/files/patch-000N-*.diff`. Keep them identical. |
| Formula | `homebrew-custom/Formula/qemu-hvdbt.rb` (GitHub brad-x/homebrew-custom; patch URLs point at `raw/main`). |
| Port | `macports-custom/emulators/qemu-hvdbt/Portfile` (Gitea brad/macports-custom). The engine is the second distfile (`:engine` tag). |
| Test box | Test Mac, `ssh $TEST_MAC`, `$BENCH` (bench scripts, Alpine ISO, Debian image). |

What the series does:
- 0001–0005 are the generic TCG hand-off interface and the meson `hvdbt_engine` option (configure flag `--hvdbt-engine=<engine checkout>`; it links `.build/release/libEngine.a`).
- 0006 is `target/i386/tcg/system/hvdbt.c`, from the fork's `Source/vendor/qemu`, with our fixes since: the APIC state cleared at reset (rev 12), CPUID leaves above the model's `cpuid_level` up to 0x15 zeroed (rev 15), and an `include/qemu/timer.h` hunk making `cpu_get_host_ticks` on arm64 macOS return `mach_absolute_time() * 125 / 3`, the engine's own TSC steps (rev 15). Without it TCG's TSC counts host sleep and the engine's doesn't, and the guest TSC jumps at every hand-off. Keep that hunk on a QEMU bump.
- 0007 is PCID under TCG.

State on 2026-12-08: engine tag `hvdbt-2026.12.07` (HybridHypervisor #5, stale hash entries after flushes), port revision 15, formula revision 6.

The engine is turned on at run time with `LC_HVDBT=1`.

## Move to a new QEMU release

1. Clone QEMU at the new tag, then `git am` the current patches. On a conflict, resolve it keeping only the hvdbt hunks. Don't carry the fork's other changes (PCID TLB tags, jump-cache generations, hashed TLB, Hyper-V, PVG/Metal meson bits).
2. If `meson_options.txt` changed, regenerate `scripts/meson-buildoptions.sh` inside patch 0005: run `meson introspect --buildoptions` piped into `scripts/meson-buildoptions.py`, using the build's pyvenv python. Ninja has no target for this. Fold the result in with `git commit --fixup` plus `GIT_SEQUENCE_EDITOR=true git rebase -i --autosquash`.
3. Run `git format-patch <tag>..` and copy the patches into both repos (the port gets the `patch-` prefix and the `.diff` suffix).
4. Update the version and checksums: sha256 in the formula; rmd160, sha256 and size in the port (`openssl dgst -rmd160`, `shasum -a 256`, `stat -f %z`). Update the patch sha256s in the formula too.

## Change one patch in the series

1. `git worktree add --detach <dir> v11.1.4` in `$SRC/qemu`, then `git am` the 7 patches from homebrew-custom.
2. Make the change, `git commit --fixup` onto the patch's commit, then `GIT_SEQUENCE_EDITOR=true git rebase -i --autosquash v11.1.4`.
3. `git -c core.abbrev=8 format-patch --signature="2.39.5 (Apple Git-154)" -o <out> v11.1.4`. With these flags the untouched patches come out byte-identical apart from the `From <sha>` line, so copy only the changed one (into both repos) and update its sha256 in the formula.
4. Bump the port revision and the formula revision in the same PR.

Packaging gotchas:
- Check a PR is still open before pushing more commits to its branch. Commits pushed after a merge never land; they need a new PR (and another revision bump).
- `sudo port install` of a version_revision that is already installed does nothing, even from a changed port directory. To rebuild the same revision on the test Mac: `sudo port -N -f uninstall qemu-hvdbt @<version>_<rev>+<variants>`, then install.

## Pick up engine changes

1. Change HybridHypervisor through a branch and a PR into `main`. If the fork's vendored `hvdbt.c` changed, regenerate patch 0006 with the same content: the glue and the engine ABI (`Sources/CEngine/include/engine_abi.h`) must match.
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
- Formula. The patch URLs only resolve after merge to `main`. To test earlier, use a copy whose patch URLs are `file://` paths to the checkout. Homebrew on the test Mac is empty, so ask before a build installs about 50 formulae.
- Check the binary:
  - `codesign -d --entitlements - qemu-system-x86_64` must show `com.apple.security.hypervisor` (patch 0005 does the signing).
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
- **Patches:** `patch-qemu-egl-native-display-cast.diff` comes from the qemu port. Three SDL/ANGLE patches are shared with `qemu-utm10 +gl` and rebased for this QEMU: `sdl-gles-profile-before-window`, `sdl-gl-drawable-size` and `macos-angle-defaults`. On a QEMU bump, rebase them with the hvdbt series.
- **Display:** use `-display sdl,gl=es`. QEMU's own Cocoa display has no GL here.
- **Known gap (2026-12-02):** the guest falls back to llvmpipe. QEMU logs "virgl could not be initialized: 22" and the guest logs "timed out waiting for cap set 0". vrend gets SDL's GLES 3.0 context, whereas UTM's QEMU hands it its own ANGLE EGL display. `sdl,gl=on` fails because QEMU compiles `#version 300 es` shaders on desktop GL.
- **Testing:** use the `gl-stack-test` skill (`run-x86.sh` on the test Mac).

## MacPorts-only patch

`patch-qemu-block-file-posix-compressed.diff` (revision 3): MacPorts installs files APFS-compressed, and without this upstream fix (QEMU issue #3124, carried by MacPorts' qemu port) pflash firmware reads as zeros and EFI guests halt at the reset vector. Homebrew doesn't compress, so the formula doesn't need it. On a QEMU bump, check whether upstream merged it, and drop it if so.

## Known build requirements

- Xcode 16 or newer (Swift package). `build.sh` needs `--disable-sandbox` added to `swift_flags` inside the Homebrew or MacPorts sandbox; both recipes patch it in.
- bison 3 or newer (target/hexagon); macOS ships 2.3.
- macOS 27: `--disable-pvg` (`PGTask_t` is obsolete).
- arm64 only. The meson option errors out on any other host.

All repo changes go through a branch and a PR (tea for Gitea, GitHub for homebrew-custom); the user merges.
