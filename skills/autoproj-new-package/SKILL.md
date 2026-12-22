---
name: autoproj-new-package
description: 'Only for autoproj workspaces (autoproj/ and .autoproj/ in this or a parent directory). Scaffolds a new CMake or Python package and registers it in a package set and the manifest layout. Use when the user asks to create, add, or scaffold a package in the workspace. Takes the package name and its type, cmake or python.'
---

# Create a New Autoproj Package

**Check the workspace first.** Starting from the package's directory, or the current
one, look upward for a directory that contains both `autoproj/` and `.autoproj/`. If
there is none:

- If the user did not mention autoproj, this skill does not apply. Stop following it, run
  no autoproj commands, and do the task the way the project itself does it.
- If the user did mention autoproj, tell them that no workspace was found and ask for its
  path.

**Name and type:** take the package name and its type (CMake or Python) from the
user's request. Ask for whichever is missing.

Load the `autoproj` skill first and follow its rules. See its config-files reference
for manifest and package-set structure.

Keep everything generic — do not assume any project-specific generator tooling
unless you find it configured in this workspace.

Steps:
1. **Confirm conventions first.** Inspect an existing package of the same type in
   this workspace to match its directory layout, build files, and metadata. Read
   `autoproj/manifest` and the relevant package set's `source.yml` to see how
   packages are declared here.
2. **Scaffold the source tree** in the appropriate source location (resolve where
   packages live from `.autoproj/config.yml` / installation-manifest — do not
   hardcode `src/`):
   - CMake: `CMakeLists.txt` (matching the project's CMake conventions), a minimal
     source/header, and an `install(...)` rule; add a test target if the project
     pattern includes one.
   - Python: `setup.py`/`setup.cfg` (or `pyproject.toml`) and a package directory
     with `__init__.py`, mirroring an existing Python package here.
3. **Declare the package** in the package set (its build definition + `source.yml`
   entry) following the existing entries' style. Edit the package set's checkout in
   `autoproj/remotes/<name>/`, or its directory in `autoproj/` if it is a local one.
4. **Add it to the build** by inserting it into the `layout` of `autoproj/manifest`.
5. **Verify** from the new package's source directory, not the workspace root,
   with `amake --tool <pkg>` inside the workspace env, and report the result.

Before editing any file under `autoproj/` or a package set, summarize the intended
changes. Do not modify generated files; package sets are not generated, even though
`autoproj/remotes/<name>` links into `.autoproj/`. Use `--no-interactive`.
