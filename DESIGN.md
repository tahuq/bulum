# bulum design notes

These design notes explain why bulum keeps its tar lint report sorted, small and free of runtime dependencies.

Goal: tar lint for archives. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- The central directory at the end of a zip is the authoritative index, so this case is handled explicitly.
