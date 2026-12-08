# Security Policy

## Scope of This Repository

**TechPedia** is strictly a static, documentation-only open-source repository consisting of Markdown files.

- It contains **no** executable application code, backend services, databases, or automation workflows.
- It does **not** use API keys, tokens, `.env` files, or third-party runtime dependencies.
- It does **not** collect user data, analytics, or telemetry.

Because there is no running software, traditional software vulnerabilities (such as remote code execution or SQL injection) do not apply to this repository.

## Reporting Sensitive Information or Unsafe Content

Security matters even in documentation-only projects. Please report any of the following concerns promptly:

1. **Accidental Credential Exposure:** Any API key, token, password, private key, or `.env` file accidentally committed in a file or pull request.
2. **Private or Confidential Data:** Any personal information (PII) or proprietary business data included by mistake.
3. **Unsafe External Links:** Any broken, hijacked, or malicious URL in a `Further Reading` or resource list.
4. **Accidental Executable Files:** Any script, binary, or workflow file that violates the documentation-only policy.

### How to Report

- **Do not** paste exposed secrets, tokens, or private data into a public GitHub issue.
- Use GitHub's **Private Vulnerability Reporting** (under the repository's **Security** tab) if enabled, or open a brief public issue stating only the affected file path and line range so a maintainer can review it privately and remove it from Git history.
- Maintainers will remove affected content, rotate or invalidate any accidentally exposed test placeholders if applicable, and rewrite Git history when necessary.

No private email addresses or personal contact details are published in this repository.
