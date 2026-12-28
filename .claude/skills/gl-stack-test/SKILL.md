---
name: gl-stack-test
description: Build and test 3D for QEMU guests on macOS (angle +metal, virglrenderer-venus, qemu-utm10 +gl, qemu-hvdbt +gl from macports-custom) on the test Mac and the Intel Mac. Use to rebuild a port of the GL/Venus stack, boot the test guests, check virgl/Venus with vulkaninfo, eglinfo and kmscube, debug a black or misplaced guest display, or take screenshots of the guest window.
---

# gl-stack-test

> **Machines and paths.** This names roles, not machines: **the test Mac** (Apple silicon, macOS 27, Xcode 27, reached with `ssh $TEST_MAC`) and **the Intel Mac** (macOS 26, Xcode 26.3, where Claude's shell runs). `$SRC` is where the repositories are checked out, `$BENCH` the engine test bench on the test Mac, `$GLTEST` the GL test directory (test disk images, `run*.sh`, `tools/winid`, a CGWindowList helper that prints window ids) and `$W11D_TOOLS` the Windows debugging tools. Keep your own host names, paths and addresses in your Claude memory or a `CLAUDE.local.md`, not in this repository.

## The stack

The ports live in macports-custom (Gitea brad/macports-custom):

| Port | What it is |
|---|---|
| `graphics/angle` | MacPorts' angle plus a default `+metal` variant. It keeps the name `angle` because `libepoxy +egl` depends on `port:angle`. Needs Xcode's Metal Toolchain (`xcodebuild -downloadComponent MetalToolchain`). Intel Macs with only the Command Line Tools can't build it. |
| `graphics/virglrenderer-venus` | UTM's virglrenderer fork (venus, render server, MoltenVK). Conflicts with MacPorts' `virglrenderer`. |
| `emulators/qemu-utm` subport `qemu-utm10 +gl` | UTM's QEMU. This is the working reference. |
| `emulators/qemu-hvdbt +gl` | QEMU 11.2 with our changes, and the hvdbt engine on Apple silicon. virgl and Venus work on both Macs (see the `qemu-hvdbt` skill). |

What works:
- **Test Mac (M2):** an arm64 Debian 13 guest on qemu-utm10. `vulkaninfo` shows "Virtio-GPU Venus (Apple M2)", eglinfo's renderer is virgl, and kmscube runs at about 120 fps with `sdl,gl=es` or `cocoa,gl=es`. No environment variables are needed.
- **Intel Mac (macOS 26, two AMD GPUs):** an amd64 Debian 13 guest on qemu-utm10 under HVF, `cocoa,gl=es` (and `sdl,gl=es` with the GPU pinned, below). Venus lists both AMD GPUs. See "Intel Mac" below.

## Build (on the test Mac, `ssh $TEST_MAC`)

MacPorts drops to the `macports` user, so copy the ports to `/Users/Shared/glstack/<category>/<port>` first:

```sh
cd $SRC/macports-custom     # on the Intel Mac; then copy to the test Mac
for d in graphics/angle graphics/virglrenderer-venus emulators/qemu-hvdbt emulators/qemu-utm; do
  rsync -a --delete $d/ $TEST_MAC:/Users/Shared/glstack/$d/
done
```

On the test Mac, `port` is `/opt/local/bin/port` (it isn't on the ssh PATH):

- **Libraries:** `cd /Users/Shared/glstack/graphics/<port> && sudo -n /opt/local/bin/port -N install`. The installed versions replace MacPorts' own, so deactivate the conflicting port first, with `-f` if dependents are installed.
- **QEMU:** `qemu-utm10` stays a destroot only, because it conflicts with the installed qemu-hvdbt: `cd …/emulators/qemu-utm && sudo -n port -N destroot subport=qemu-utm10 +gl`. Destroots land under `/opt/local/var/macports/build/_Users_Shared_glstack_*`.
- **Long builds:** run them in the background with a script and a log in `/Users/Shared/glstack/`. `port rdeps` reads the published index, which doesn't know these branches' variants; use `port dependents <port>` on the registry instead.

## Run the guests

Both are in `$GLTEST` on the test Mac:

| Script | Guest | Needs | SSH, monitor |
|---|---|---|---|
| `run.sh [display]` | arm64 Debian, qemu-utm10 destroot | `-accel hvf,ipa-granule-size=0x1000` and `virtio-gpu-gl-pci,venus=on,blob=on,hostmem=4G` | 2250, 45550 |
| `run-x86.sh [display]` | amd64 Debian, qemu-hvdbt destroot, `LC_HVDBT=1` | the same GPU device | 2251, 45551 |

- **Launch:** start them in the GUI session, or the window can't open:
  ```sh
  sudo -n launchctl asuser $(id -u) sudo -n -u $(id -un) /bin/sh -c "cd $GLTEST && nohup ./run.sh sdl,gl=es > qemu.out 2>&1 &"
  ```
  That ssh command stays open (nohup keeps its stdout), so run it in the background.
- **Guest ssh:** from the test Mac, as `ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o LogLevel=ERROR -p 2250 tester@127.0.0.1`. The guests' host keys change. zsh doesn't word-split `$VAR`, so write the options out.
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

On the QEMU side, `grep -i -E "virgl|vrend" $GLTEST/qemu.out`. "virgl could not be initialized" means the guest falls back to llvmpipe.

## Screenshots

- **Window:** `$GLTEST/tools/winid qemu` lists QEMU's windows. Pick the one marked `onscreen`, then run `screencapture -x -o -l <id> f.png` and `sips -Z 800 f.png`. sshd-keygen-wrapper has Screen Recording permission.
- **Black vmctl preview with a working Cocoa window:** vmctl takes its pictures with QEMU's `screendump`. Older QEMU builds read the software surface even during GL scanout. With the Cocoa readback patch, `screendump` reads the active GL scanout or the last Metal frame. A black window capture while the host is locked or asleep is a separate issue with `screencapture`.
- **Test a standalone Cocoa GL build with the port's ANGLE setup.** Apply the port's ANGLE EGL constants patch so libepoxy exposes `EGL_METAL_DEVICE_ANGLE` to QEMU. Set `ANGLE_DEFAULT_PLATFORM=metal` if the build lacks the port's startup defaults, and pin `ANGLE_PREFERRED_DEVICE` on a multi-GPU host as needed. The desktop GL fallback can crash during Cocoa refresh before any screenshot request.
- **Verify readback on disposable guest overlays.** Capture a software console, then run an animated workload such as `kmscube` with both virgl and the Venus-enabled configuration. Compare the screenshots while updating and after pausing and letting queued GPU work settle. Paused virgl output can have minor pixel-level variation. Use a native Metal scanout or a known Metal texture fixture to test Metal readback specifically. Enabling Venus alone does not prove a guest is using native Metal scanout.

## Intel Mac

- **MacPorts source:** macports-custom is a git clone owned by your user at `/opt/local/var/macports/sources/macports-custom`, listed first in `sources.conf`, the same layout as the test Mac (the user's preference; never `/Users/Shared`). Work on a branch in that clone, run `portindex` after edits, and bump the revision so a plain `sudo -n port -N upgrade <port>` rebuilds. Switch back to `master` after the PR merges; `port sync` runs `git pull` there.
- **sudo:** NOPASSWD for root only. `sudo -n -u macports` asks for a password; use `sudo -n /usr/bin/sudo -u macports …`.
- **Never `port upgrade --force` without `-n`:** it force-rebuilds every dependency.
- **Variants matter for `port patch`:** `sudo -n port -N patch qemu-utm10 +gl`, or the +gl patches aren't applied. The patched tree is under `port work qemu-utm10`.
- **ANGLE Metal Toolchain:** The asset lives in the system MobileAsset store, and Xcode can mount it under the downloader's private `~/Library` on both macOS 15 and 26. Check whether the MacPorts user can run `xcrun metal --version` before building. If it fails after the download, use the asset path reported by `xcodebuild -showComponent MetalToolchain` to pick the matching `Restore/*.dmg` and mount that image read-only at a shared path:

  ```sh
  metal_image='/path/to/AssetData/Restore/metal-toolchain.dmg'
  metal_mount='/Library/Developer/MetalToolchain'
  sudo mkdir -p "$metal_mount" /Library/Developer/Toolchains
  sudo hdiutil attach -nobrowse -readonly -mountpoint "$metal_mount" "$metal_image"
  # If the link already exists, check its target before replacing it.
  sudo ln -s "$metal_mount/Metal.xctoolchain" /Library/Developer/Toolchains/Metal.xctoolchain
  sudo -H -u macports /Library/Developer/Toolchains/Metal.xctoolchain/usr/bin/metal --version
  ```

  The custom ANGLE port's xcrun shim falls back to that link if normal lookup fails. Reattach the image before a rebuild if the shared mount disappeared after reboot. Install `libepoxy +egl` before either QEMU build with `+gl`.
- **Test guest:** `$GLTEST/run-x86.sh [display]` (amd64 Debian, qemu-utm10, `-accel hvf -cpu host`, `-vga none`, `-global ICH9-LPC.noreboot=true`, `virtio-gpu-gl-pci,venus=on,blob=on,hostmem=4G`; SSH `-p 2251 tester@127.0.0.1`, monitor 45551). Claude's shell runs in the user's GUI session, so a plain `nohup ./run-x86.sh cocoa,gl=es &` opens the window.
- **Gotchas found here:**
  - Without `-vga none`, q35's bochs display is card0 and the window shows its console, not the GPU output.
  - Ghostty sets `XDG_DATA_DIRS` without `/opt/local/share`, so the Vulkan loader in the render server finds no MoltenVK ICD (guest: `vkCreateInstance` -9/-6, only llvmpipe). run-x86.sh and vmctl put it back.
  - Two GPUs: QEMU's display and virglrenderer can land on different Metal devices, and `sdl,gl=es` then fails ("Unable to create OpenGL context >= 3.0", `EGL_BAD_MATCH` with `QEMU_ENABLE_SDL_LOGGING=1`). Pin ANGLE to one GPU by its Metal name: `ANGLE_PREFERRED_DEVICE="<GPU name>"` (vmctl: `vmctl set NAME --gpu "<GPU name>"`). Pin the GPU that drives the screen the window is on.
  - A black EFI guest with CPU 0 halted in real mode (`info registers`: `CR0=00000030`, `HLT=1`, EIP 0xffef) meant the pflash firmware read as zeros: MacPorts installs files APFS-compressed and QEMU needs the file-posix SEEK_DATA fix (in qemu-utm10 r3+ and qemu-hvdbt r3+). A vars file must also match the code layout (540672 B for the 4 MB edk2-x86_64-code.fd).
  - Venus/blob guests reach the Cocoa window as **Metal** textures (`scanoutMetalTexture`), virgl-only guests as GL (`cocoa_gl_scanout_texture`). A display fix in `ui/cocoa.m` usually needs both paths.
- **Screenshots:** Ghostty has no Screen Recording permission here, so ask the user for a screenshot. The guest's own state can still be checked over SSH (`eglinfo`, `vulkaninfo`, GNOME's idle time via `gdbus … org.gnome.Mutter.IdleMonitor.GetIdletime` to tell whether input reaches it).

## After a change

Repo changes go through a branch and a tea PR on macports-custom; the user merges. Pushing to git.brad-x.com from the test Mac fails (locked keychain), so push from the Intel Mac.
