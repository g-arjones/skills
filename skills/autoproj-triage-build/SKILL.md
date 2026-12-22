---
name: autoproj-triage-build
description: 'Only for autoproj workspaces (autoproj/ and .autoproj/ in this or a parent directory). Diagnoses a failing autoproj package build or test, finds the root cause, and fixes or proposes a fix for it. Use when a package fails to configure, build, install, or pass its tests, or when the user asks why amake or autoproj test fails. Takes the name of the failing package.'
---

# Triage a Failing Autoproj Package

**Check the workspace first.** Starting from the package's directory, or the current
one, look upward for a directory that contains both `autoproj/` and `.autoproj/`. If
there is none:

- If the user did not mention autoproj, this skill does not apply. Stop following it, run
  no autoproj commands, and do the task the way the project itself does it.
- If the user did mention autoproj, tell them that no workspace was found and ask for its
  path.

**Package:** use the package the user named, or the one whose failure is being
discussed. If that does not identify one package, ask.

Load the `autoproj` skill first and follow its rules. Also read its troubleshooting
reference.

Work inside the workspace environment. Resolve all paths from the workspace's
`.autoproj/installation-manifest`.
Use the package's `srcdir` as cwd for every package command, not the workspace root.
Here `root` is the absolute workspace root and `builddir` is the package's resolved
build dir. Source `"${root:?}/env.sh"` or use `"${root:?}/.autoproj/bin/autoproj" exec -- <cmd>`.

Steps:
1. **Reproduce with real output** so the underlying error is visible:
   - Build: `amake --tool <pkg>`.
   - Before Python tests, build/refresh with `amake <pkg>` (or `amake` from
     `srcdir`), or follow the skill's source-first `PYTHONPATH` recipe for a direct
     test without installing. Do not rely on environment activation alone.
   - Test: `autoproj test --tool <pkg>` (C++ fallback while the shell stays in
     `srcdir`: `"${root:?}/.autoproj/bin/autoproj" exec -- make -C "${builddir:?}" test ARGS=-V`).
     No output means that the tests did not run. If `autoproj test list <pkg>` shows
     them disabled, follow "When tests are disabled" in the `autoproj` skill, which
     requires asking the user before enabling them.
2. **Read the logs.** From the package's `logdir`, inspect the relevant
   `<pkg>-<phase>.log` (import/prepare/build/install/test). Also check
   `build_report.json` (and `import_report.json`) under the install dir's `log/`.
3. **Pinpoint the root cause** — the first real error (failed compile/link,
   missing dependency, configure error, failing assertion). Distinguish a *source*
   problem (fix in `srcdir`) from an *environment/workspace* problem.
4. **Check workspace health** if it looks environmental: run the `autoproj`
   skill's `envsh` health check.
   - If it succeeds, re-source `"${root:?}/env.sh"` and retry from `srcdir`.
   - If it fails, the workspace is broken: report findings and **propose** a fix
     (e.g. `reconfigure`, `osdeps`, rebuilding a dependency) but **request explicit
     user authorization before running any corrective action.**
5. **Propose the fix.** For a source/build issue, make the minimal edit in the
   package source or its package set (never in generated dirs) and re-verify with
   `amake --rebuild --tool <pkg>`.

Report: the exact failing output, the identified root cause, the fix applied or
proposed, and the verification result. Use `--no-interactive`.
