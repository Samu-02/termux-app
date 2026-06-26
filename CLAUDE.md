# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

`termux-app` is the Android application for [Termux](https://termux.com): a terminal emulator + Linux environment. This repo covers the app UI and terminal emulation only. The installable packages live in the separate [termux/termux-packages](https://github.com/termux/termux-packages) repo, and the optional plugin apps (Termux:API, :Boot, :Float, :Styling, :Tasker, :Widget) live in their own repos but depend on the `termux-shared` library published from here.

## Build, test, run

Gradle multi-project build (Android Gradle Plugin 4.2.2, JDK 11, NDK via `ndkVersion` in `gradle.properties`). Use the wrapper.

```bash
./gradlew assembleDebug            # build all debug APKs (downloads bootstrap zips on first build)
./gradlew test                     # run all JVM unit tests (what CI runs)
./gradlew :terminal-emulator:test  # run tests for one module
./gradlew clean                    # also deletes downloaded src/main/cpp/bootstrap-*.zip
```

Run a single test class / method (tests use JUnit 4 + Robolectric):

```bash
./gradlew :terminal-emulator:test --tests "com.termux.terminal.CursorAndScreenTest"
./gradlew :app:test --tests "com.termux.app.TermuxActivityTest.someMethod"
```

There is no separate lint step in CI; `lintOptions` only disables `ProtectedPermissions`. CI is in `.github/workflows/`: `run_tests.yml` (`./gradlew test`) and `debug_build.yml` (matrix-builds both `apt-android-7` and `apt-android-5` variants, validates the version string and the per-ABI split APKs).

### Bootstrap download
`app/build.gradle` defines `downloadBootstraps`, wired as a dependency of Java compilation. It fetches per-arch `bootstrap-*.zip` from termux-packages releases and verifies SHA-256 checksums (hardcoded in the task, keyed by `packageVariant`). A build with no network access will fail here unless the zips are already present in `app/src/main/cpp/`. The variant is chosen by env var `TERMUX_PACKAGE_VARIANT` (default `apt-android-7`; `apt-android-5` is the legacy Android 5/6 variant) and is baked into `BuildConfig.TERMUX_PACKAGE_VARIANT`, which must match a value in `TermuxBootstrap.PackageVariant` or the app crashes at startup.

## Module structure

Four Gradle modules (`settings.gradle`), dependency direction app → terminal-view → terminal-emulator, and app → termux-shared:

- **`terminal-emulator`** — Pure-Java VT100/xterm emulator, no Android UI deps. `TerminalEmulator` parses the escape-sequence stream into a `TerminalBuffer` of `TerminalRow`s; `TerminalSession` owns the PTY (native code in `src/main/jni`, `JNI.java`) and the subprocess. This module has by far the most test coverage (`src/test/.../terminal/`); extend `TerminalTestCase` for new emulator tests.
- **`terminal-view`** — The `TerminalView` Android `View` that renders a `TerminalEmulator` and handles input/gestures/text-selection. Communicates outward via `TerminalViewClient`.
- **`termux-shared`** — Shared constants and utilities for the app AND all plugin apps; published to Jitpack as a library. See conventions below. This is where most non-trivial logic lives (file ops, shell execution model, settings, logging, markdown, sockets).
- **`app`** — The Termux Android app itself (`applicationId "com.termux"`).

## App architecture (the big picture)

The interesting design lives in how Activity, Service, and the shell layer relate — reading any one class in isolation is misleading.

- **`TermuxService`** is the source of truth for running shells. It holds the live `TermuxSession`s (interactive terminal sessions) and `AppShell`s (background tasks) via `TermuxShellManager`, and runs as a foreground service so shells survive without the UI. It deliberately **outlives `TermuxActivity`**: the activity can be destroyed and recreated while sessions keep running.
- **`TermuxActivity`** binds to `TermuxService` and provides the UI. Because the service is authoritative, the activity is a client of it, not the owner of session state. The client/controller seam is split across `TermuxTerminalSessionActivityClient` / `TermuxTerminalSessionServiceClient` (session callbacks routed to UI vs. service) and `TermuxTerminalViewClient` (input/view callbacks) under `app/.../terminal/`.
- **`TermuxInstaller`** sets up `$PREFIX` (the Linux rootfs) on first run by extracting the bootstrap zip and recreating symlinks listed in `SYMLINKS.txt`; the class javadoc documents the exact staging steps.
- **Plugin / external command path**: third-party apps and plugins send a `RUN_COMMAND` intent to **`RunCommandService`**, which validates and forwards the execution extras to `TermuxService`. Plugins do not run commands themselves. The intent/extras contract is defined as constants in `TermuxConstants` (`RUN_COMMAND_SERVICE`, `TERMUX_SERVICE`) — see the wiki page `RUN_COMMAND-Intent`.
- **Execution model** (in `termux-shared`): an `ExecutionCommand` describes a command + its `Runner` (terminal session vs. background app shell). `AppShell` runs background commands and collects a `ResultData`; results can be returned to callers via `ResultSender` (pending intent / socket). Shell environment is assembled through the `IShellEnvironment` hierarchy (`TermuxShellEnvironment` and friends).

## Conventions that matter here

- **No hardcoded `com.termux` paths or values.** Anything potentially shared must be a constant/util in `termux-shared`. `TermuxConstants` is the canonical source for paths, package names, intent actions, and extras, and its javadoc also documents how to fork/rename the package. PRs introducing hardcoded values are rejected. Put Termux-specific classes under the `com.termux.shared.termux` package and general-purpose ones outside it.
- **`termux-shared` classes are versioned in-file.** Many classes (e.g. `TermuxConstants`) carry their own `Version:` and a changelog in the header comment — bump and update these when you change such a class.
- **Commit messages use Conventional Commits, capitalized type AND description**, because changelogs are generated from them. Valid types are exactly: `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security`. Optional scope allowed. Examples: `Fixed(terminal): Fix some bug`, `Changed!: Change baz` (the `!` marks a breaking change). Do not use lowercase or other types like `fix`/`add`.
- **`versionName` must be valid semver 2.0.0** (`major.minor.patch`). `app/build.gradle` validates it at configure time and the build fails otherwise; release tags include the patch (`v0.1.0`, not `v0.1`).
- **Native C** (terminal PTY, `app/src/main/cpp`) is built with `-Wall -Wextra -Werror`, so warnings break the build.
- Debug APKs are signed with the **public test key** `app/testkey_untrusted.jks` (password in `app/build.gradle`). It is intentionally untrusted and shared; never treat it as a real signing key.

## Constraints to keep in mind

- `minSdkVersion 21`, `targetSdkVersion 28`, `compileSdkVersion 30`. Java 8 source/target with core library desugaring — don't assume newer Java/Android APIs without checking desugaring support.
- All Termux apps share `sharedUserId "com.termux"`, so the app and every plugin must be signed with the same key to interoperate.
