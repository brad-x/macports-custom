---
name: qemu-hvdbt
description: Update, rebuild or test qemu-hvdbt, the QEMU build linked against the HybridHypervisor x86 engine (MacPorts port in macports-custom, Homebrew formula in homebrew-custom). Use to move it to a new QEMU release, pick up engine changes, regenerate the patch series, or benchmark it on the MacBook Air.
---

# qemu-hvdbt

## The pieces

| Piece | Where |
|---|---|
| Engine source | git.brad-x.com/brad/HybridHypervisor. `main` follows upstream nfzerox/VirtualIntelMacOnAppleSilicon `Source/HybridHypervisor`; `hvdbt` holds our changes. Releases are tags named `hvdbt-YYYY.MM.DD`. |
| QEMU patch series | `homebrew-custom/patches/qemu-hvdbt/000N-*.patch` (git format-patch output) and the same files as `macports-custom/emulators/qemu-hvdbt/files/patch-000N-*.diff`. Keep them identical. |
| Formula | `homebrew-custom/Formula/qemu-hvdbt.rb` (GitHub brad-x/homebrew-custom; patch URLs point at `raw/main`). |
| Port | `macports-custom/emulators/qemu-hvdbt/Portfile` (Gitea brad/macports-custom). The engine is the second distfile (`:engine` tag). |
| Test box | MacBook Air, `ssh Odyssey.local`, `~/hvdbt-test` (bench scripts, Alpine ISO, Debian image). |

What the series does:
- 0001–0005 are the generic TCG hand-off interface and the meson `hvdbt_engine` option (configure flag `--hvdbt-engine=<engine checkout>`; it links `.build/release/libEngine.a`).
- 0006 is `target/i386/tcg/system/hvdbt.c`, copied verbatim from the fork's `Source/vendor/qemu`.
- 0007 is PCID under TCG.

The engine is turned on at run time with `LC_HVDBT=1`.

## Move to a new QEMU release

1. Clone QEMU at the new tag, then `git am` the current patches. On a conflict, resolve it keeping only the hvdbt hunks. Don't carry the fork's other changes (PCID TLB tags, jump-cache generations, hashed TLB, Hyper-V, PVG/Metal meson bits).
2. If `meson_options.txt` changed, regenerate `scripts/meson-buildoptions.sh` inside patch 0005: run `meson introspect --buildoptions` piped into `scripts/meson-buildoptions.py`, using the build's pyvenv python. Ninja has no target for this. Fold the result in with `git commit --fixup` plus `GIT_SEQUENCE_EDITOR=true git rebase -i --autosquash`.
3. Run `git format-patch <tag>..` and copy the patches into both repos (the port gets the `patch-` prefix and the `.diff` suffix).
4. Update the version and checksums: sha256 in the formula; rmd160, sha256 and size in the port (`openssl dgst -rmd160`, `shasum -a 256`, `stat -f %z`). Update the patch sha256s in the formula too.

## Pick up engine changes

1. Commit to `hvdbt` in HybridHypervisor through a branch and a PR. If the fork's vendored `hvdbt.c` changed, regenerate patch 0006 with the same content: the glue and the engine ABI (`Sources/CEngine/include/engine_abi.h`) must match.
2. Tag the result `hvdbt-<date>` and push the tag. Download `https://git.brad-x.com/brad/HybridHypervisor/archive/<tag>.tar.gz` twice and check the sha256 matches both times (Gitea's archives are stable). Update the resource in the formula, and `engine_tag` plus the checksums in the port.
3. If the engine came from the fork itself, re-split it: `git subtree split --prefix=Source/HybridHypervisor <ref>`, then rebase onto our `main` (which has an extra LICENSE/README commit).

## Build and test (on the Air)

- Port. MacPorts drops to the `macports` user, which can't read `~/Workspace`:
  ```sh
  cp -R ~/Workspace/brad-x/macports-custom/emulators/qemu-hvdbt /Users/Shared/qemu-hvdbt-port/
  chmod -R a+rX /Users/Shared/qemu-hvdbt-port
  cd /Users/Shared/qemu-hvdbt-port/qemu-hvdbt && sudo port -N destroot   # about 20 min with dependencies
  ```
  Failure logs go to `/opt/local/var/macports/logs/_Users_Shared_qemu-hvdbt-port_qemu-hvdbt/qemu-hvdbt/main.log`. Clean up afterwards with `sudo port clean --all` and by removing the `/Users/Shared` copy. Never commit the `work` symlink `port` leaves in a port directory.
- Formula. The patch URLs only resolve after merge to `main`. To test earlier, use a copy whose patch URLs are `file://` paths to the checkout. Homebrew on the Air is empty, so ask before a build installs about 50 formulae.
- Check the binary:
  - `codesign -d --entitlements - qemu-system-x86_64` must show `com.apple.security.hypervisor` (patch 0005 does the signing).
  - To run a destroot binary that isn't installed, pass `-L <destroot>/opt/local/share/qemu`, via a small wrapper script.
- Benchmark:
  ```sh
  cd ~/hvdbt-test
  QEMU=./wrapper.sh CPU=Haswell-noTSX ./bench3.sh run1 "" LC_HVDBT=1
  QEMU=./wrapper.sh CPU=Haswell-noTSX SMP=4 ./bench3.sh run4 "" LC_HVDBT=1
  ```
  - The stderr must contain `hvdbt: the engine takes over`.
  - Reference on 2026-12-01: boot about 5.3s; loop 1.9s; sha256 1.34s with hash `a6d72ac7…6484`; 500×true 0.87s; dd 0.66s. Plain TCG boots in 18s, with the loop at 17s.
  - `debbench.sh` boots Debian 13. The first boot answers the prompts itself and takes several minutes.

## Known build requirements

- Xcode 16 or newer (Swift package). `build.sh` needs `--disable-sandbox` added to `swift_flags` inside the Homebrew or MacPorts sandbox; both recipes patch it in.
- bison 3 or newer (target/hexagon); macOS ships 2.3.
- macOS 27: `--disable-pvg` (`PGTask_t` is obsolete).
- arm64 only. The meson option errors out on any other host.

All repo changes go through a branch and a PR (tea for Gitea, GitHub for homebrew-custom); the user merges.
