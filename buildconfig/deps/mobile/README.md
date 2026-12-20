# iOS and Android dependencies

This directory has `build_ios_deps.sh` and `build_android_deps.sh`, which cibuildwheel runs as the `before-build` step for iOS and Android wheels. Each one sets up a cross-compilation environment for the target (a CMake toolchain file, a meson cross file, and the `PG_BASE_*_FLAGS` variables), using shared configuration from `config_mobile.sh`, and then runs a subset of the dependency build scripts from `../../manylinux-build/docker_base/`. iOS libraries are built static, and Android libraries are built shared.

The base scripts check `PG_MOBILE_OS` (`ios` or `android`) for mobile-specific options. The check must come before any `$OSTYPE` checks, because `$OSTYPE` describes the build machine, not the target.

Downloads use `pg_download` from `docker_base/download.sh`. If `PG_DOWNLOAD_DIR` is set, archives are cached there and only downloaded if they're missing.

Libraries are installed into `build/deps/<os>_<arch>/prefix`, and source archives are cached in `.downloads/` at the root of the repository. The build machine must provide `cmake`, `pkgconf` and `unxz` (all three are available from Homebrew). The scripts also use `sha512sum`, which ships with macOS 14 and later; on older macOS, install it with `brew install coreutils`.
