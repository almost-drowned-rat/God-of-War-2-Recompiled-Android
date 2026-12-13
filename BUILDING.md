# Building God of War II Recompiled for Android

This guide builds the APK from source on a Linux PC (x86_64). The APK holds **no game code**: it carries a
first-start kit that translates and compiles the player's own disc on the device. To build that kit you still need
**your own** *God of War II* (Europe/PAL, SCES-54206) disc image once, because the toolkit's Android libraries are
built together with the port, and the port needs the translated code.

In the commands below, `$REPO` is this repository and `$WORK` a build folder outside it.

## 1. What you need

| Tool | Version used | Where from |
|---|---|---|
| Android SDK + NDK | NDK `30.0.16248370`, platform 36 | Android Studio's SDK manager or `sdkmanager` |
| JDK | 21 | any OpenJDK 21 |
| Gradle | 9.x | gradle.org (no wrapper in the repo) |
| CMake + Ninja | CMake 3.24+ | your distribution |
| Python | 3.11+ on the PC | your distribution |
| CPython for Android | 3.15.2, aarch64 | python.org: `python-3.15.2-aarch64-linux-android.tar.gz` (unpack; its `prefix/` is `$PYPREFIX`) |
| libadrenotools | current master | https://github.com/bylaws/libadrenotools (with its submodules) |
| An on-device toolchain | LLVM clang + lld for **host** `aarch64-linux-android` | see below |
| The PC release's launcher | God of War II Recompiled `v0.5.2` | `gow2_launcher.exe` from the PC repository's releases |
| Your disc image | Europe/PAL, SCES-54206, `.iso` | your own copy |

SDL3 (`release-3.4.18`) is fetched by CMake during the engine build.

**The on-device toolchain** (`$DEVTC`) is a clang and an lld that *run on Android* (built statically for
`aarch64-linux-android`, AArch64 target only), with the NDK's sysroot. The setup kit needs this folder layout:

```
$DEVTC/bin/clang          clang, host aarch64-linux-android
$DEVTC/bin/ld.lld         lld, same host
$DEVTC/lib/clang/<ver>/   clang's resource directory
$DEVTC/sysroot/           the NDK's sysroot (API 29 or newer) with libc++
$DEVTC/LICENSES/          the licence texts
```

It is not part of this repository: build LLVM for that host with the NDK (a standard LLVM cross build with
`-DLLVM_HOST_TRIPLE=aarch64-linux-android -DLLVM_TARGETS_TO_BUILD=AArch64`, static, `clang;lld` enabled).

```sh
export ANDROID_HOME=<your SDK>
export NDK=$ANDROID_HOME/ndk/30.0.16248370
export JAVA_HOME=<your JDK 21>
```

## 2. Clone

```sh
git clone --recursive https://github.com/almost-drowned-rat/God-of-War-2-Recompiled-Android $REPO
```

The `engine` submodule is the toolkit [ps2recomp-option-p](https://github.com/almost-drowned-rat/ps2recomp-option-p).
Check out the commit the branch points to (`git submodule update --init engine`).

## 3. The payload from the PC launcher

The PC launcher carries the translator, the player package and the headers as a zip at its end: the 8-byte marker
`XRPAYLD1`, then a little-endian 64-bit offset (where the zip starts), then a 32-byte version string. The zip is
everything from that offset up to the marker.

```sh
mkdir -p $WORK/payload && python3 - gow2_launcher.exe $WORK/payload <<'EOF'
import io, struct, sys, zipfile
d = open(sys.argv[1], 'rb').read()
m = d.rfind(b'XRPAYLD1')
off = struct.unpack('<Q', d[m + 8:m + 16])[0]
print('payload', d[m + 16:m + 48].rstrip(b'\0').decode())
zipfile.ZipFile(io.BytesIO(d[off:m])).extractall(sys.argv[2])
EOF
```

When the toolkit in `engine` is newer than the one the PC release was built with, the kit gets the changed public
headers from `engine` with `--overlay` (step 6).

## 4. Translate your disc

The Android build of the port compiles the translated code, so translate your own disc once:

```sh
cd $REPO
python3 engine/tools/player_build.py --package $WORK/payload/game --iso <your God of War II (Europe).iso> --work $WORK/translated
ln -sfn $WORK/translated/game/src games/gow2/src
```

(`games/gow2/src` holds code translated from your disc - never commit it.)

## 5. Build the engine and the port for Android

```sh
cmake -G Ninja -S games/gow2/port -B $WORK/engine \
  -DCMAKE_TOOLCHAIN_FILE=$NDK/build/cmake/android.toolchain.cmake -DANDROID_ABI=arm64-v8a -DANDROID_PLATFORM=android-30 \
  -DCMAKE_BUILD_TYPE=Release -DPS2HOST_DEBUG_PANEL=OFF \
  -DPS2_GENERATED_DIR=$WORK/translated/game/build/port/generated
ninja -C $WORK/engine gow2
```

This builds the toolkit's libraries, the port's own objects and SDL3 (`$WORK/engine/_deps/sdl3-build/libSDL3.so`).
The game library itself (`libmain.so`) is only a check that everything links: the APK never carries it.

Then the app's native parts (the Vulkan driver loader shim, the touch pad, the small launchers for Python, the
linker and the disc unpacker):

```sh
cmake -G Ninja -S packaging/android/app/jni -B $WORK/native \
  -DCMAKE_TOOLCHAIN_FILE=$NDK/build/cmake/android.toolchain.cmake -DANDROID_ABI=arm64-v8a -DANDROID_PLATFORM=android-30 \
  -DCMAKE_BUILD_TYPE=Release \
  -DADRENOTOOLS_SRC=<libadrenotools source> \
  -DSDL3_SRC=$WORK/engine/_deps/sdl3-src -DSDL3_LIB=$WORK/engine/_deps/sdl3-build/libSDL3.so \
  -DPYTHON_PREFIX=$PYPREFIX -DGAME_ENGINE=$REPO/engine -DCHD2ISO_OUTPUT_NAME=libchd2iso_exe
ninja -C $WORK/native
mkdir -p $WORK/native/out && cp $WORK/native/adrenotools/src/hook/*.so $WORK/native/out/
```

## 6. The first-start kit

```sh
python3 packaging/android/make_setup_assets.py \
  --payload $WORK/payload --tree $WORK/engine --device-toolchain $DEVTC --ndk $NDK --python $PYPREFIX \
  --native $WORK/native --out $WORK/kit \
  --overlay engine/host/include/ps2host/vu_core.h=include/1/ps2host/vu_core.h \
  --overlay engine/host/include/ps2host/run.h=include/1/ps2host/run.h \
  --overlay engine/platform/include/ps2platform/platform.h=include/3/ps2platform/platform.h
```

The three `--overlay` lines are needed while `engine` is newer than the PC release's toolkit (here: `acf8429` over
v0.5.2's `5e78d88`); they put the toolkit's current headers into the kit, so the code translated on the device is
compiled against the same headers as the libraries. Leave them out when both are the same commit.

The kit goes into the APK as `assets/setup` (python.zip, tools.zip, toolchain.zip, version.txt) and `libs/arm64-v8a`.
`version.txt` is the kit's id: a new id makes the app build the game again after an update.

## 7. The APK

```sh
cd packaging/android
gradle --offline assembleRelease \
  -PoutDir=$WORK/gradle -Psdl3Src=$WORK/engine/_deps/sdl3-src \
  -PprebuiltLibs=$WORK/kit/libs -PassetsDir=$WORK/kit/assets \
  -PreleaseStore=<your keystore.jks> -PreleasePassFile=<a file with its password> [-PreleaseAlias=<alias>]
```

The APK is `$WORK/gradle/app/outputs/apk/release/app-release.apk`. Sign it with your **own** key: an APK signed with
another key does not install over the official one (uninstall that first - this deletes its saves, so export them
in BACK > Import / Export > Saves).

## 8. Test it

Install it (`adb install -r app-release.apk`), start it, choose your disc image and a Turnip driver, tap
**Install**. The first start takes about 10 minutes on a Snapdragon 8 Gen 2. The logs are in
`Android/data/io.github.almostdrownedrat.gow2/files/data/logs/` (`setup.log` for the first start, the game's log
next to it).
