# Toolkit patches carried by the Android build

Applied to `engine` (Option-P) before the Android build (`git -C engine apply packaging/android/toolkit_patches/*.patch`);
dropped once Option-P has them.

- `0001-android-portrait-picture-top.patch` - Android only: in portrait (the app's Rotation) the picture keeps a landscape
  shape (4:3 when it would follow the window's tall shape) and sits at the top edge, the touch controls below it
  (`gpu/src/vulkan_display.cpp`). Sent to P.
