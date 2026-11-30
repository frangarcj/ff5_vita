# Changelog

## 1.2

- Build with the regular hard-float VitaSDK instead of the softfp SDK. With the
  `vitasdk-softfp` image every GXM call succeeds but nothing reaches the display
  (stuck on the vitaGL splash or a black screen, issue #12); a minimal vitaGL
  clear-screen test built with that image shows the same black screen, while
  the same test built hard-float works.
- Bridge every floating-point import of the Android (softfp) `libff5lib.so`
  (math functions, `strtod`, `glColor4f`, `glClearColor`, `glOrthof`, ...),
  the `touch` JNI entry point and the float-returning JNI stubs with
  `__attribute__((pcs("aapcs")))`. Fix `atanf`, which resolved to `atan`.
- Support the Google Play 1.2.5 build of `libff5lib.so`: resolve `tan`, `atan2`,
  `lrint` and `lrintf`, answer the `GetBatteryState`/`GetBatteryLevel` JNI
  queries, and ignore `glFlush`, which ends vitaGL's GXM scene mid-frame.
- Point unresolved imports at a stub that returns 0 instead of address 0.
- Build OpenSLES from source with its native SCE threading backend (fixes the
  `object_lock_exclusive` assertion abort in `IBufferQueue_Enqueue`) and run the
  game thread as a native SCE thread again, as in 1.0.
- Build vitaGL without the boot splash screen.

## 1.1

- Fix the crash during audio player destruction reported in issue #10 by
  creating the game thread through pthreads, which initializes the thread state
  required by OpenSLES condition waits. Keep the existing 1 MiB stack and Vita
  thread priority.
- Close the file opened by `getFileSize()` after each size query, including error
  paths. Return an error if the file cannot be opened, measured or closed, or if
  its size cannot be represented by the existing API.
- Update the build environment, package the runtime data matching the linked ICU
  version, and provide debug symbols and checksums alongside the VPK.

## 1.0

- Initial release.
