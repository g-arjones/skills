---
name: autoproj-build-test
description: 'Only for autoproj workspaces (autoproj/ and .autoproj/ in this or a parent directory). Builds and tests one autoproj package and reports the real build and test output. Use when the user asks to build and test a package, or whether it still builds and passes its tests. Takes an optional package name; the default is the package that owns the current file or directory.'
---

# Build and Test an Autoproj Package

**Check the workspace first.** Starting from the package's directory, or the current
one, look upward for a directory that contains both `autoproj/` and `.autoproj/`. If
there is none:

- If the user did not mention autoproj, this skill does not apply. Stop following it, run
  no autoproj commands, and do the task the way the project itself does it.
- If the user did mention autoproj, tell them that no workspace was found and ask for its
  path.

**Package:** use the package the user named. If they named none, use the package that
owns the current file or directory. If that does not identify one package, ask.

Load the `autoproj` skill first and follow its rules.

Work inside the workspace environment
(`source "${root:?}/env.sh"` or `"${root:?}/.autoproj/bin/autoproj" exec -- …`, where
`root` is the absolute workspace root). Resolve paths from the workspace's
`.autoproj/installation-manifest`, not `alocate`; `srcdir` and `builddir` below
are the target package's resolved paths.

Steps:
1. Identify the target package. Read its `type`, `srcdir`, `builddir`, and `logdir` from
   `.autoproj/installation-manifest`. **Set every package command's working
   directory to `srcdir`, not the workspace root** (or use `cd "${srcdir:?}" && <cmd>`).
2. Build it with real output:
   - `amake --tool <pkg>` (use `-n`/`--no-deps` only if dependencies are already
     built; use `--rebuild` if a clean build is requested).
   - For Python, this refreshes the package before testing; workspace environment
     activation alone does not ensure current sources are importable.
3. If the build fails, read `<logdir>/<pkg>-build.log` and report the root cause
   before going further. Do not edit generated build/install files.
4. **Check test enablement before running:** `autoproj test list <pkg>` (shows
   `Enabled` / `Available`). `autoproj test` produces **no output and exits 0**
   when tests are disabled or unavailable — treat that as "not run", never "passed".
   - **Disabled** → follow "When tests are disabled" in the `autoproj` skill instead of
     step 5: run the tests directly if possible, and ask the user before running
     `autoproj test enable <pkg>`, which changes the workspace config permanently.
   - **Available = false** while enabled and built → the package has no runnable
     test suite; report that and stop.
5. Run tests with real output:
   - `autoproj test --tool <pkg>`.
   - For a C++ package whose `make test` hides per-test output, fall back to
     `"${root:?}/.autoproj/bin/autoproj" exec -- make -C "${builddir:?}" test ARGS=-V`,
     keeping the shell in `srcdir`.
6. Use `--no-interactive` so nothing blocks.

Report: package name, type, and `srcdir`, build result, test result (pass/fail
counts if available, and whether tests ran directly or through autoproj), and the exact failing output for anything that failed. If commands
fail at the workspace level, run the `autoproj` skill's `envsh` health check and report —
do **not** take corrective action without explicit authorization.
