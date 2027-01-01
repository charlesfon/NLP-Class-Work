# Security Policy

Do not commit API keys, passwords, access tokens, private keys, or other
credentials to this repository.

Use a local `.env` file for secrets and keep it out of version control. Copy
`.env.example` to `.env` and fill in only the credentials required by the
examples you run.

If you find a credential or another security issue in this repository, do not
open a public issue containing the secret. Revoke or rotate the credential
first, then report the issue privately through GitHub Security Advisories.
