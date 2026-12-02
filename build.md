# CTranslate2 4.4.0 for Jetson Xavier NX

This branch is based on v4.4.0 (`8f4d134`). Its source change in `src/ops/mean_gpu.cu` makes CUDA 11.4 compile the mean kernel: divide the accumulator while it is still `AccumT`, then assign it to the output. The former order assigned first and then divided an output that can be bfloat16.

Target: Xavier NX, JetPack 5 / L4T R35.6.5, CUDA 11.4, cuDNN 8.6, ARM64 `sm_72`. Build host: x86_64 dev-sun. The C++/CUDA library was cross-compiled on dev-sun using NVIDIA's `nvcr.io/nvidia/jetpack-linux-aarch64-crosscompile-x86:5.1.2` and an NX sysroot. The small Python 3.9 bindings wheel was built on the NX against that library.

For the sysroot layout, exact CMake invocation, transfer, Docker assembly, and verification, see the accompanying Wyoming Faster Whisper branch's `build.md`. The relevant CMake settings were `WITH_CUDA=ON`, `WITH_CUDNN=ON`, `WITH_OPENBLAS=ON`, `WITH_MKL=OFF`, `CUDA_ARCH_LIST=7.2`, `CMAKE_INSTALL_PREFIX=/opt/ct2`, and a toolchain with `CMAKE_SYSROOT=/workspace/nx-rootfs`. Build with `cmake --build ... -j8` and stage with `DESTDIR=/workspace/staging cmake --install ...`. Transfer `staging/opt/ct2` to the NX and build the wheel from `python/` with `CTRANSLATE2_ROOT=/opt/ct2 python3.9 setup.py bdist_wheel`.

Observed result: CTranslate2 4.4.0 ARM64 `cp39` wheel, `ctranslate2.get_cuda_device_count() == 1`, and successful faster-whisper 1.2.1 inference using CUDA INT8. The `build-cross/` directory is an untracked build artifact and should not be committed.
