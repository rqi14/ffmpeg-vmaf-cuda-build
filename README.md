# ffmpeg-vmaf-cuda-build

GitHub Actions workflow that builds a static Windows `ffmpeg.exe` / `ffprobe.exe` with `libvmaf_cuda`
(Netflix libvmaf with CUDA, MSVC + nvcc), `scale_cuda` and NVDEC (`-hwaccel cuda`).
Contains `--enable-nonfree` (CUDA via nvcc), so for personal use only; do not redistribute binaries.

Run: Actions -> build -> Run workflow. Artifact: `ffmpeg-cuda-win64`.
