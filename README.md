# scoop-bucket

[Scoop](https://scoop.sh) manifests for Axiomata Labs' programs on Windows.

```powershell
scoop bucket add axiomata-labs https://github.com/axiomata-labs/scoop-bucket
scoop install axiomata-labs/glut
```

- **glut** — [Glut](https://glut-ai.com), a coding agent for the terminal that runs every command in an OS sandbox.
  On Windows it is a preview; the sandbox needs Windows 11 with its updates from September 2026 or later.
- **glut-window** — Glut's window, the same agent as a desktop program (`scoop install axiomata-labs/glut-window`; it
  brings **glut** along).

The manifests are written by each program's release, from the checksums it publishes.
