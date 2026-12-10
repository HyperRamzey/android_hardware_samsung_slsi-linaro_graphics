# `v4l2_uapi/` — vendor V4L2 ABI headers for libhwjpeg

## Why this directory exists

`libhwjpeg` drives the Exynos **SMFC** ("Still MFC") JPEG encoder through V4L2
(`/dev/video12`, driver `exynos-jpeg`). It includes `<linux/videodev2.h>`.

Without this directory that include resolves to **bionic's** copy
(`bionic/libc/kernel/uapi/linux/videodev2.h`), which is the *upstream* layout:

| header | `VIDEO_MAX_PLANES` | `sizeof(struct v4l2_format)` | `VIDIOC_TRY_FMT` |
| --- | --- | --- | --- |
| bionic (`bionic/libc/kernel/uapi`) | 8 | 204 (arm) / 208 (arm64) | `0xc0cc5640` / `0xc0d05640` |
| this device's kernel (`kernel/samsung/exynos7885/include/uapi`) | **17** | **384** | **`0xc1805640`** |
| Samsung vendor HAL headers (`exynos/kernel-4.4-headers/kernel-headers`) | 17 | **384** | `0xc1805640` |

The ioctl number encodes `sizeof(struct v4l2_format)`, so a bionic-built caller
sends a command the V4L2 core does not recognise and **every** format ioctl comes
back `-1 ENOTTY`:

```
E/exynos-libhwjpeg: Failed to TRY_FMT for compression [Inappropriate ioctl for device]
E/SecCameraUtil   : m_jpegEnc.setInBuf() fail
```

Measured on device (`RF8M834JT4D`, 2026-11-02) by scanning
`_IOWR('V', 64, size)` for `size` in 150..620 against `/dev/video12`: **only
`size = 384` is accepted** (it reaches the driver and returns `EINVAL` because
the payload layout is wrong); every other size, including bionic's 204 and 208,
returns `ENOTTY`. The same scan against the working MFC node (`/dev/video7`)
behaves identically — vendor codec HALs work because Samsung compiled them
against the 384-byte headers, while `REQBUFS` (whose struct is *not* affected)
does reach the driver on both nodes.

This is a **Soong-conversion regression**, not a Samsung bug: the vendor tree
exported the matching headers through

```
hardware/samsung_slsi-linaro/config/BoardConfigCommon.mk:17
    TARGET_BOARD_KERNEL_HEADERS := hardware/samsung_slsi-linaro/exynos/kernel-$(TARGET_LINUX_KERNEL_VERSION)-headers/kernel-headers
```

with `TARGET_LINUX_KERNEL_VERSION := 4.4`
(`hardware/samsung_slsi-linaro/config/BoardConfig7885.mk:17`). build/make turns
that into the `device_kernel_headers` header library and imports it into every
vendor/product `Android.mk` module (`build/make/core/binary.mk:1717-1718`); Soong
exposes the same directory as the `device_kernel_headers` `kernel_headers`
module (`build/soong/Android.bp:56`) and gives it only to modules that list
`header_libs: ["device_kernel_headers"]`. The `Android.mk` → `Android.bp`
conversion (`d002992`) listed `libexynos_headers`, not `device_kernel_headers`,
so `libhwjpeg` silently fell back to bionic's UAPI. Hardware JPEG encode has
therefore been dead on this ROM for every build built from Soong
(`m_pop failed, request is not EXIST` in the HAL, no `jpeg_captured`, no still
image), independently of stream ordering, crop tables or buffer managers.

## What is here

Byte-for-byte copies of the three self-contained V4L2 headers from
`hardware/samsung_slsi-linaro/exynos/kernel-4.4-headers/kernel-headers/linux/`:

* `linux/videodev2.h`
* `linux/v4l2-common.h`
* `linux/v4l2-controls.h`

They are copied (not exported via a shared `cc_library_headers`) on purpose: that
vendor directory also contains a 4.4-era `linux/ion.h` that would shadow
`system/memory/libion/kernel-headers/linux/ion.h` for every consumer, and
`libhwjpeg` only needs the V4L2 part. `-I` (project include) is searched before
the `-isystem` sysroot, so these three win for this module only.

## Check it is still correct

`hardware/samsung_slsi-linaro/graphics/base/libhwjpeg/Android.bp` adds
`local_include_dirs: ["v4l2_uapi"]`. If the copies ever drift from the vendor
set, or from what the kernel actually accepts, run

```
hm_mod/v4l2_abi_selftest.sh          # in the Derp scratch tree
```

which compiles a size probe against both the kernel UAPI and this directory and
asserts that `sizeof(struct v4l2_format)` and `VIDIOC_TRY_FMT` are identical.

Related documentation: `docs/projects/CAMERA.md` (still-capture path),
`hm_mod/AGC_RAW_FINDINGS.md`.
