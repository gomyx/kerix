# kerix design notes

These design notes explain why kerix keeps its plus guard report sorted, small and free of runtime dependencies.

Covers plus guard for email addresses and headers. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- The local part is case-sensitive by spec but almost never in practice, so this case is handled explicitly.
