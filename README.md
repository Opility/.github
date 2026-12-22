# Opility — GitHub organization

**Build • Automate • Grow**
*Less busy work, more possibility.*

This repository holds organisation-wide templates and guidance for Opility. The public organisation profile is in [`profile/README.md`](profile/README.md).

## Official destinations

- Website: https://opility.com
- Founder: https://naveensharma.net
- Contact: hello@opility.com

## What Opility does

- **Opility AI** — prompt packs, agents, and automation playbooks
- **Opility Dev** — websites, apps, and implementation
- **Opility QA** — Playwright and Postman test suites, UAT and regression
- **Opility Studio** — branding, design, and business-asset templates
- **Products** — including [Opility Catalog AI](https://github.com/Opility/opility-catalog-ai), a multilingual e-commerce listing assistant, and Ella, the AI assistant for opility.com

## Organisation guidance

- Keep product code in its owning repository; shared organisation-wide templates and contribution guidance belong here.
- Every repository README should present its purpose, audience, architecture, setup, configuration, and usage accurately, with claims verified against the code.
- Never commit credentials, customer data, private keys, signing keys, or real environment files. Use each deployment platform's secret store, scoped per project and environment.
- Use focused branches and pull requests. Include the reason for the change, affected areas, tests run, and any manual verification still outstanding.
- Do not change licensing terms without explicit owner approval.

## Repository quality baseline

Before merging a code change, use the repository's documented commands and verify:

1. Dependency installation from the committed lockfile.
2. Lint/type checks where configured.
3. Focused tests for the changed behaviour, followed by the full suite.
4. Production build or platform-specific validation.
5. Secret and generated-file hygiene.
6. README and deployment documentation consistency.

A check that requires unavailable credentials or a live external service must be reported as **not verified**, not bypassed or represented as passing.

## Security reports

Please report suspected vulnerabilities privately through the contact route at https://opility.com/. Do not include passwords, API keys, customer data, or other secrets in reports. See [SECURITY.md](SECURITY.md).
