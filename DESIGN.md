# fanod design notes

These design notes explain why fanod keeps its vendor summary report sorted, small and free of runtime dependencies.

Goal: vendor summary for media types. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Application/octet-stream is the safe default for unknown binary data, so this case is handled explicitly.
