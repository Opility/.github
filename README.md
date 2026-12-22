# Opility — GitHub organization

**Build • Automate • Grow**  
Less busy work. More possibility.

This organization contains the source repositories for Opility's website, products, and four divisions. Repository descriptions below distinguish active platforms from work in progress and concept material; a repository existing does not mean its product is commercially launched.

## Official destinations

- Website: https://opility.com
- Founder: https://naveensharma.net
- Contact: hello@opility.com

## Repository map

### Core platform

| Repository | Purpose | Status |
| --- | --- | --- |
| [opility-website](https://github.com/Opility/opility-website) | Official marketing website and storefront; Next.js, Cloudflare Pages and Functions | Live website; commerce and account features remain gated/in development until verified |
| [Opility-app](https://github.com/Opility/Opility-app) | Android companion app and web workflow-studio code | Development; Android release/build status must be verified separately |
| [opility-ella](https://github.com/Opility/opility-ella) | Ella assistant interface, knowledge and chat endpoint | Development; live AI replies depend on server-side provider configuration |
| [opility-catalog-ai](https://github.com/Opility/opility-catalog-ai) | Multilingual product-listing assistant frontend | Private preview / in development; human review required |

### Four divisions

| Division | Repository | Scope | Status |
| --- | --- | --- | --- |
| Opility AI | [opility-ai](https://github.com/Opility/opility-ai) | AI assistants, agent and prompt playbooks, workflow automation | Playbooks and experiments; confirm each asset's readiness individually |
| Opility Dev | [opility-dev](https://github.com/Opility/opility-dev) | Website/app starters and reusable UI components | In development |
| Opility QA | [opility-qa](https://github.com/Opility/opility-qa) | Playwright, API and workflow validation suites | Working test collection; packaged QA kit in development |
| Opility Studio | [opility-studio](https://github.com/Opility/opility-studio) | Business templates, workspace specifications and creative assets | In development |

### Organization guidance

- Keep product code in its owning repository; shared organization-wide templates and contribution guidance belong here.
- Each repository must have a current README with purpose, actual status, prerequisites, setup, commands, configuration, and known limitations.
- Never label a concept, demo, inactive integration, or unverified deployment as production-ready.
- Never commit credentials, customer data, private keys, signing keys, or real environment files. Use each deployment platform's secret store.
- Keep secrets and environment configuration scoped per project and environment.
- Use focused branches and pull requests. Include the reason for the change, affected areas, tests run, and any manual verification still outstanding.
- Do not change licensing terms or make legal/compliance claims without explicit owner approval and evidence.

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

Please report suspected vulnerabilities privately through the contact route at https://opility.com/. Do not include passwords, API keys, customer data, or other secrets in reports.
