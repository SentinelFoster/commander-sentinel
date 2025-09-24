# SECURITY

- Secrets live only in the environment; never in code.
- Provide `.env.example` with placeholders.
- Validate all inputs; encode outputs.
- CORS locked to allowed origins except during local dev.
- Add `/healthz`; never expose sensitive info in health responses.
- Rotate `SHARED_KEY` periodically.
