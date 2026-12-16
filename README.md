# runtime-cpp

A Cojudge runtime plugin: compile and run C++ locally without Docker, using
[Zig](https://ziglang.org) as a self-contained Clang/libc++ toolchain.

```bash
cojudge plugin install cojudge/runtime-cpp
```

Checking answers on problems also needs the grader (`cojudge/runtime-java`),
which is installed alongside. The Playground works without it.

Zig is downloaded from ziglang.org at install time (pinned, sha256-verified);
this repo only holds the manifest.
