# Provenance

Imported verbatim from the `ORB-SLAM3/` subtree of
https://github.com/HuajianUP/Photo-SLAM @ 7e189c3 (viewer-free fork of
https://github.com/UZ-SLAMLab/ORB_SLAM3 v1.0). License: GPLv3 (see LICENSE).
The subtree was clean at import time (working tree == HEAD).

Local patches (build only, no functional changes):
- `CMakeLists.txt`: Release default build type; drop `-D_GLIBCXX_USE_CXX11_ABI=0`
  (no libtorch is linked here; conda-forge OpenCV/Boost use the cxx11 ABI); drop
  hardcoded CUDA/OpenCV paths; Boost serialization + OpenSSL crypto via
  `find_package` (resolved through `CMAKE_PREFIX_PATH`).
- `Thirdparty/DBoW2/CMakeLists.txt`: same ABI-flag removal; hardcoded
  `OpenCV_DIR` (opencv-cuda118) removed.
- `Thirdparty/g2o/CMakeLists.txt`: same ABI-flag removal.

Used by MAGiC-SLAM as the odometry backend (`scripts/orb_odometry/`), with
ORB-SLAM3's own loop closing disabled at runtime (`loopClosing: 0` in the
settings yaml, supported by this fork in `src/System.cc`).
