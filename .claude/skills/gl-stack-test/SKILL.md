---
name: gl-stack-test
description: Build and test 3D for QEMU guests on macOS (angle +metal, virglrenderer-venus, qemu-utm10 +gl, qemu-hvdbt +gl from macports-custom) on the MacBook Air. Use to rebuild a port of the GL/Venus stack, boot the test guests, check virgl/Venus with vulkaninfo, eglinfo and kmscube, or take screenshots of the guest window.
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

What works (Air, M2): an arm64 Debian 13 guest on qemu-utm10. `vulkaninfo` shows "Virtio-GPU Venus (Apple M2)", eglinfo's renderer is virgl, and kmscube runs at about 120 fps with `sdl,gl=es` or `cocoa,gl=es`. No environment variables are needed.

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

## After a change

Repo changes go through a branch and a tea PR on macports-custom; the user merges. Pushing to git.brad-x.com from the Air fails (locked keychain), so push from Excelsior.
