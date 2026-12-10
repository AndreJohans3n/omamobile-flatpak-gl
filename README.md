# omamobile-flatpak-gl

Omamobile's Mesa as a Flatpak GL extension, so that Flatpak apps get GPU acceleration on the Pixel 7 Pro (Mali-G710, Panthor).

Flathub's `org.freedesktop.Platform.GL.default` has no Mali-G710 entry in Mesa's model table. Flatpak apps therefore fall back to llvmpipe/lavapipe. This extension builds Mesa 26.2.4 with Omamobile's patches 0001 (the G710 model entry) and 0002 (image BOs on panthor), with only Panfrost (Gallium) and PanVK enabled.

Measured on the phone: Bazaar dropped from 173 % CPU on lavapipe to 3 % with libgallium and PanVK.

## Build (on the phone, aarch64)

```bash
flatpak install flathub org.freedesktop.Platform//26.08 org.freedesktop.Sdk//26.08 org.freedesktop.Sdk.Extension.llvm22//26.08
flatpak-builder --repo=repo --force-clean --jobs=4 build org.freedesktop.Platform.GL.omamobile.yml
flatpak remote-add --no-gpg-verify omamobile-gl-local repo
flatpak install omamobile-gl-local org.freedesktop.Platform.GL.omamobile//26.08
```

The extension branch has to match the app's runtime. Use 26.08 for GNOME 51 apps and 25.08 for KDE 6.11 apps. To build 25.08, change `branch` and `runtime-version` to `'25.08'` and install the 25.08 Platform, Sdk and llvm22 extension.

Then select it for the session. With Omarchy and Hyprland on Lua, add this to `~/.config/hypr/hyprland.lua` and log in again:

```lua
hl.env("FLATPAK_GL_DRIVERS", "omamobile")
```

`FLATPAK_GL_DRIVERS` replaces the default list. Apps on a runtime branch you have not built will get no GL at all.

## Notes

- Mesa's CL compiler needs SPIRV-Headers, SPIRV-Tools, SPIRV-LLVM-Translator 22.1.8, libclc (LLVM 22.1.8) and pyyaml. They are built as build-only modules and cleaned up afterwards. `libLLVM.so.22.1` is bundled, and the result is about 420 MB.
- The build is heavy for the phone. Use `--jobs=4` and keep an eye on it. During one full-speed build, Hyprland could not allocate a scanout buffer when the screen woke, and it crash-looped until a reboot.
- Once the G710 entry lands in upstream Mesa and Flathub, this is no longer needed.

The patches are from [derekross/omamobile](https://github.com/derekross/omamobile) (`packages/mesa`), and Mesa's code is MIT. The manifest and this README are 0BSD.
