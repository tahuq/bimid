# bimid design notes

These design notes explain why bimid keeps its sub score report sorted, small and free of runtime dependencies.

Goal: sub score for JSON Web Tokens. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Base64url drops padding, so standard base64 decoders may fail, so this case is handled explicitly.
