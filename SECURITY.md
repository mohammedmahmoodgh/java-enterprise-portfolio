# Security Policy

- Never commit credentials, API keys, access tokens, private certificates, or production connection strings.
- Store secrets in environment variables or secret managers.
- Commit `.env.example`, never a real `.env`.
- Enable dependency scanning.
- Use least privilege.
- Validate external input.
- Keep dependencies supported.
