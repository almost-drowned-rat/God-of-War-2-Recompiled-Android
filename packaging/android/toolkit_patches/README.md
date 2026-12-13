# Toolkit patches carried by the Android kit

Files of the toolkit (`engine`, ps2recomp-option-p) that the APK's first-start kit carries in a newer form than the
toolkit commit the release is built from. `make_setup_assets.py --overlay <file>=<payload path>` puts the patched
file into the kit; the Android engine build (the kit's libraries) is made from the patched toolkit too.

| Release | Patch | Payload file | Why |
|---|---|---|---|
| 0.1.0 (God of War II v0.5.2, engine 5e78d88) | `0001-steady-arms-outside-sse-gate.patch` | `include/1/ps2host/vu_core.h` | The generated VU code's "arms" dispatcher calls `SteadyArmsOn()` on every build, but the toolkit defines it only inside the x86 SSE block - an ARM (sse2neon) build does not compile. The patch moves the function out of that block; on ARM the steady functions stay empty, so the blocks run the loop. Sent to the toolkit; drop it once the toolkit has it. |

To make the kit's file: `git -C engine apply` the patch on 5e78d88, then pass
`--overlay engine/host/include/ps2host/vu_core.h=include/1/ps2host/vu_core.h`.
