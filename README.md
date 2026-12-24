# ffmpeg-vmaf-cuda-build

GitHub Actions workflow that builds a static Windows `ffmpeg.exe` / `ffprobe.exe` with
`libvmaf_cuda` (Netflix libvmaf, CUDA), `scale_cuda` and NVDEC/CUVID (`-hwaccel cuda`).

- Toolchain: MinGW-w64 (UCRT64) gcc for libvmaf and ffmpeg; nvcc (with MSVC `cl` as host compiler) for the CUDA kernels.
- Pinned: FFmpeg n8.1.4, libvmaf v3.2.1, nv-codec-headers n13.1.15.0, CUDA 12.6.3.
- Built with `--enable-nonfree` (CUDA filters via nvcc): personal use only, do not redistribute the binaries.

Run: Actions -> build -> Run workflow. Artifact: `ffmpeg-cuda-win64`.
