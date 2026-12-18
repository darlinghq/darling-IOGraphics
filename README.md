# darling-IOGraphics

## Upstream URL

https://github.com/apple-oss-distributions/IOGraphics/tree/IOGraphics-600

The tree is Apple's `IOGraphics` at Apple's newest release, `IOGraphics-600` (2026-04-13).
`darling-IOGraphics` is not a submodule of `darlinghq/darling`, so no superproject pin points
at it.

`IOGraphics-585.1` was the revision this tree used to carry; `IOGraphics-585.1` ->
`IOGraphics-600` is Apple's whole delta (24 files, +232/-49): the framebuffer and display
plumbing (`IOGraphicsFamily/IOFramebuffer.cpp`, `IODisplay.cpp`, `IODisplayWrangler.cpp`,
`IODisplayWranglerUserClients.cpp`, `IOBacklightDisplay.cpp`, `IOBootFramebuffer.cpp`,
`IOGraphicsDevice.cpp`, `IOI2CInterface.cpp`, `IOFramebufferUserClient.cpp`), `IONDRVSupport`,
the two `IOKit/graphics` headers, `IOGraphicsFamily/IOKit/graphics/tl/{iolocks,osmemory}`,
`GMetric`, `GTrace`, `iogdiagnose`, `tools/Utilities`, the two `Info-*.plist` files, the
Xcode project, and a new `Version.xcconfig`.

Darling's own part of the tree is the `#ifdef DARLING` addition in
`IOGraphicsFamily/IOKit/graphics/IOAccelClientConnect.h` (`kIOAccelSurface2ClientType`) and in
`IOGraphicsFamily/IOKit/graphics/IOAccelSurfaceConnect.h` (`kIOAccelSurfaceModeSurface2`),
plus this README.

## Updating Source

When updating the source code, make sure to refer to the [`Updating Sources`](https://docs.darlinghq.org/contributing/updating-sources/index.html#updating-sources) section from the Darling Docs website. Additional details (if any) can be found in [`darling/notes/UPDATE_SOURCE.md`](darling/notes/UPDATE_SOURCE.md).
