# Modifier List Fork — local development fork

This directory is the editable development copy of Modifier List Fork.

## Local change in 2.0.2

- Fixed `force_show_object()` for objects stored in nested collections.
- The active view layer is now searched recursively instead of assuming that an
  object's collection is a direct child of the view-layer root.
- If the collection is not present in the active view layer, the visibility
  operator no longer raises a `KeyError`.

The original GPL-3.0-or-later license and upstream author attribution are
preserved. The public fork is maintained by bitedxh and is not an official
upstream release.
