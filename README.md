# Modifier List Fork

Modifier List Fork is an independent maintenance fork of [Modifier List by Symstract](https://github.com/Symstract/modifier_list), a Blender add-on that provides a searchable modifier list, modifier stack views, a sidebar panel, and a popup.

This fork is intended for Blender 4.2 and newer, including the Blender 5.x API changes covered by the current codebase. It is not an official Blender or upstream Symstract release.

## Current fork changes

- Fixed `force_show_object()` when an object is stored in a nested collection.
- Recursively searches the active view-layer collection tree.
- Avoids a `KeyError` when the object's collection is not present in the active view layer.
- Provides a Blender Extensions manifest for the maintained fork.

## Verification

The 2.0.2 package was validated and installed in an isolated Blender 5.2.0 LTS extension repository. Blender registered all 62 add-on classes, and the nested-collection visibility regression test passed. Blender 5.0-specific validation should still be run before advertising a release as tested on Blender 5.0.

## Installation

For Blender 4.2 and newer, build or download the extension package and install it from Blender's Extensions preferences or with **Install from Disk**.

For development, keep the complete source tree available. The extension package is built with:

```text
blender --command extension validate
blender --command extension build
```

## Attribution and license

This project is a modified version of Modifier List by Antti Tikka (Symstract), with contributions from the upstream fork maintainers preserved in the source tree. Original copyright and license notices must remain intact.

The project is released under the GNU General Public License v3.0 or later. See [LICENSE](LICENSE) and [FORK_NOTICE.md](FORK_NOTICE.md).

The fork is maintained independently by [bitedxh](https://github.com/bitedxh). It is not affiliated with or endorsed by the original author or the Blender Foundation.

## Links

- [Fork repository](https://github.com/bitedxh/modifier-list-fork)
- [Upstream repository](https://github.com/Symstract/modifier_list)
- [Upstream Blender Artists thread](https://blenderartists.org/t/modifier-list-1-7-5/1147752)
