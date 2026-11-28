# perf detours

Owned by the neXt-Ray performance work. Every file in `gamedata/scripts/` is a **full replacement**
for a script that ships elsewhere (a `_gamedata` script or another mod's copy). MO2 gives the last
enabled mod priority, so keep this mod at the **bottom of the left pane**.

Revert = untick the mod (or move it above the mod it replaces).

Versioning: this folder is a git repo. `baseline` holds the untouched originals, so
`git diff baseline` is exactly what we changed, and
`git checkout baseline -- gamedata/scripts/<file>` restores one file.
`_originals/` mirrors those paths too, for extract-to-restore without git.

Layout of a detour commit: baseline first, then the optimisation, one script per commit.
