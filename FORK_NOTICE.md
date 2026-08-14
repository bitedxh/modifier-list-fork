# Fork and modification notice

This is a modified version of [Modifier List](https://github.com/Symstract/modifier_list) by Symstract (Antti Tikka), released under the GNU General Public License v3.0 or later.

## Maintainer

This independent fork is maintained by bitedxh.

## Modifications in this fork

Date: 2026-08-14

- Updated the package metadata for distribution as a Blender Extension.
- Fixed `force_show_object()` for objects in nested collections by recursively searching the active view-layer collection tree.
- Avoided a `KeyError` when the object's collection is not present in the active view layer.

The original source-file copyright and license notices are preserved. This fork is not an official release of the upstream project and does not imply endorsement by Symstract or the Blender Foundation.
