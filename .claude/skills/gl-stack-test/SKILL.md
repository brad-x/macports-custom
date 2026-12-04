---
name: gl-stack-test
description: Build and test 3D for QEMU guests on macOS (angle +metal, virglrenderer-venus, qemu-utm10 +gl, qemu-hvdbt +gl from macports-custom) on the MacBook Air and the Intel iMac. Use to rebuild a port of the GL/Venus stack, boot the test guests, check virgl/Venus with vulkaninfo, eglinfo and kmscube, debug a black or misplaced guest display, or take screenshots of the guest window.
---

# gl-stack-test

## The stack

The ports live in macports-custom (Gitea brad/macports-custom):

| Port | What it is |
|---|---|
| `graphics/angle` | MacPorts' angle plus a default `+metal` variant. It keeps the name `angle` because `libepoxy +egl` depends on `port:angle`. Needs Xcode's Metal Toolchain (`xcodebuild -downloadComponent MetalToolchain`). Intel Macs with only the Command Line Tools can't build it. |
| `graphics/virglrenderer-venus` | UTM's virglrenderer fork (venus, render server, MoltenVK). Conflicts with MacPorts' `virglrenderer`. |
| `emulators/qemu-utm` subport `qemu-utm10 +gl` | UTM's QEMU. This is the working reference. |
| `emulators/qemu-hvdbt +gl` | Upstream QEMU with the hvdbt engine. virgl doesn't come up yet (see the `qemu-hvdbt` skill). |

What works:
- **Air (M2):** an arm64 Debian 13 guest on qemu-utm10. `vulkaninfo` shows "Virtio-GPU Venus (Apple M2)", eglinfo's renderer is virgl, and kmscube runs at about 120 fps with `sdl,gl=es` or `cocoa,gl=es`. No environment variables are needed.
- **Intel iMac (Excelsior, macOS 15, Radeon Pro 5500 XT + RX 6600 eGPU):** an amd64 Debian 13 guest on qemu-utm10 under HVF, `cocoa,gl=es` (and `sdl,gl=es` with the GPU pinned, below). Venus lists both AMD GPUs. The user's Gentoo VM runs the same way through qemuctl. See "Intel iMac" below.

## Build (on the Air, `ssh Odyssey.local`)

MacPorts drops to the `macports` user, so copy the ports to `/Users/Shared/glstack/<category>/<port>` first:

```sh
cd ~/Workspace/brad-x/macports-custom     # on Excelsior; then copy to the Air
for d in graphics/angle graphics/virglrenderer-venus emulators/qemu-hvdbt emulators/qemu-utm; do
  rsync -a --delete $d/ Odyssey.local:/Users/Shared/glstack/$d/
done
```

On the Air, `port` is `/opt/local/bin/port` (it isn't on the ssh PATH):

- **Libraries:** `cd /Users/Shared/glstack/graphics/<port> && sudo -n /opt/local/bin/port -N install`. The installed versions replace MacPorts' own, so deactivate the conflicting port first, with `-f` if dependents are installed.
- **QEMU:** `qemu-utm10` stays a destroot only, because it conflicts with the installed qemu-hvdbt: `cd …/emulators/qemu-utm && sudo -n port -N destroot subport=qemu-utm10 +gl`. Destroots land under `/opt/local/var/macports/build/_Users_Shared_glstack_*`.
- **Long builds:** run them in the background with a script and a log in `/Users/Shared/glstack/`. `port rdeps` reads the published index, which doesn't know these branches' variants; use `port dependents <port>` on the registry instead.

## Run the guests

Both are in `~/glstack-test` on the Air:

| Script | Guest | Needs | SSH, monitor |
|---|---|---|---|
| `run.sh [display]` | arm64 Debian, qemu-utm10 destroot | `-accel hvf,ipa-granule-size=0x1000` and `virtio-gpu-gl-pci,venus=on,blob=on,hostmem=4G` | 2250, 45550 |
| `run-x86.sh [display]` | amd64 Debian, qemu-hvdbt destroot, `LC_HVDBT=1` | the same GPU device | 2251, 45551 |

- **Launch:** start them in the GUI session, or the window can't open:
  ```sh
  sudo -n launchctl asuser $(id -u) sudo -n -u $(id -un) /bin/sh -c "cd ~/glstack-test && nohup ./run.sh sdl,gl=es > qemu.out 2>&1 &"
  ```
  That ssh command stays open (nohup keeps its stdout), so run it in the background.
- **Guest ssh:** from the Air, as `ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o LogLevel=ERROR -p 2250 tester@127.0.0.1`. The guests' host keys change. zsh doesn't word-split `$VAR`, so write the options out.
- **Stop:** `(echo quit; sleep 1) | nc 127.0.0.1 45550`.
- **Gotchas:** DYLD_* variables are stripped through /bin/sh (SIP), so set them in the shell that execs QEMU. aarch64 pflash vars must be padded to 64 MiB.

## Check

Inside the guest:

```sh
vulkaninfo --summary | grep deviceName      # Virtio-GPU Venus (Apple M2)
DISPLAY= eglinfo -B | grep -i renderer      # virgl
sudo dmesg | grep -E "virgl|cap set"        # +virgl, cap sets listed
sleep 30 | sudo kmscube                     # needs open stdin, else "user interrupted!"
```

kmscube prints "Rendered N frames in T sec". That shows the frame rate even when no window can be seen.

On the QEMU side, `grep -i -E "virgl|vrend" ~/glstack-test/qemu.out`. "virgl could not be initialized" means the guest falls back to llvmpipe.

## Screenshots

- **Window:** `~/glstack-test/tools/winid qemu` lists QEMU's windows. Pick the one marked `onscreen`, then run `screencapture -x -o -l <id> f.png` and `sips -Z 800 f.png`. sshd-keygen-wrapper has Screen Recording permission.
- **Screen asleep or locked:** screencapture gives solid black or "could not create image from window". QEMU's monitor `screendump` is always black for a GL scanout. Fall back to kmscube's frame output and ask the user to look at the screen.

## Intel iMac (Excelsior)

- **MacPorts source:** macports-custom is a brad-owned git clone at `/opt/local/var/macports/sources/macports-custom`, listed first in `sources.conf`, the same layout as the Air (the user's preference; never `/Users/Shared`). Work on a branch in that clone, run `portindex` after edits, and bump the revision so a plain `sudo -n port -N upgrade <port>` rebuilds. Switch back to `master` after the PR merges; `port sync` runs `git pull` there.
- **sudo:** NOPASSWD for root only. `sudo -n -u macports` asks for a password; use `sudo -n /usr/bin/sudo -u macports …`.
- **Never `port upgrade --force` without `-n`:** it force-rebuilds every dependency.
- **Variants matter for `port patch`:** `sudo -n port -N patch qemu-utm10 +gl`, or the +gl patches aren't applied. The patched tree is under `port work qemu-utm10`.
- **angle +metal on macOS 15:** Xcode 26's Metal Toolchain is mounted only in the downloader's `~/Library`. Before building angle, attach the asset image read-only for the macports user (gone after a restart):
  ```sh
  D=$(ls /System/Library/AssetsV2/com_apple_MobileAsset_MetalToolchain/*/AssetData/Restore/*.dmg)
  sudo mkdir -p /Library/Developer/MetalToolchain /Library/Developer/Toolchains
  sudo hdiutil attach -nobrowse -readonly -mountpoint /Library/Developer/MetalToolchain "$D"
  sudo ln -sfn /Library/Developer/MetalToolchain/Metal.xctoolchain /Library/Developer/Toolchains/Metal.xctoolchain
  ```
  angle's xcrun shim falls back to that link only when `xcrun metal` fails.
- **Test guest:** `~/glstack-test/run-x86.sh [display]` (amd64 Debian, qemu-utm10, `-accel hvf -cpu host`, `-vga none`, `-global ICH9-LPC.noreboot=true`, `virtio-gpu-gl-pci,venus=on,blob=on,hostmem=4G`; SSH `-p 2251 tester@127.0.0.1`, monitor 45551). Claude's shell runs in the user's GUI session, so a plain `nohup ./run-x86.sh cocoa,gl=es &` opens the window.
- **Gotchas found here:**
  - Without `-vga none`, q35's bochs display is card0 and the window shows its console, not the GPU output.
  - Ghostty sets `XDG_DATA_DIRS` without `/opt/local/share`, so the Vulkan loader in the render server finds no MoltenVK ICD (guest: `vkCreateInstance` -9/-6, only llvmpipe). run-x86.sh and qemuctl put it back.
  - Two GPUs: QEMU's display and virglrenderer can land on different Metal devices, and `sdl,gl=es` then fails ("Unable to create OpenGL context >= 3.0", `EGL_BAD_MATCH` with `QEMU_ENABLE_SDL_LOGGING=1`). Pin ANGLE: `ANGLE_PREFERRED_DEVICE="AMD Radeon Pro 5500 XT"` (qemuctl: per-VM `GL_DEVICE`). The 5500 XT drives the built-in 5K, the RX 6600 the two BenQs; pin the GPU of the screen the window is on.
  - A black EFI guest with CPU 0 halted in real mode (`info registers`: `CR0=00000030`, `HLT=1`, EIP 0xffef) meant the pflash firmware read as zeros: MacPorts installs files APFS-compressed and QEMU needs the file-posix SEEK_DATA fix (in qemu-utm10 r3+ and qemu-hvdbt r3+). A vars file must also match the code layout (540672 B for the 4 MB edk2-x86_64-code.fd).
  - Venus/blob guests reach the Cocoa window as **Metal** textures (`scanoutMetalTexture`), virgl-only guests as GL (`cocoa_gl_scanout_texture`). A display fix in `ui/cocoa.m` usually needs both paths.
- **Screenshots:** Ghostty has no Screen Recording permission here, so ask the user for a screenshot. The guest's own state can still be checked over SSH (`eglinfo`, `vulkaninfo`, GNOME's idle time via `gdbus … org.gnome.Mutter.IdleMonitor.GetIdletime` to tell whether input reaches it).

## After a change

Repo changes go through a branch and a tea PR on macports-custom; the user merges. Pushing to git.brad-x.com from the Air fails (locked keychain), so push from Excelsior.
