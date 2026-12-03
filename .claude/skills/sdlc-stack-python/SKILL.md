---
name: sdlc-stack-python
description: >-
  Python (FastAPI / Flask) guidelines: structure, recipes, secure coding, pitfalls. Use when
  writing, reviewing or testing Python code.
license: Proprietary — see framework/NOTICE.md
metadata:
  type: knowledge
  buddies: "cody, tess, aldo, rex"
  phase: "any"
  source: sdlc-pack
  version: "1.42.0"
  generated-from: "framework/guidelines/python.md"
  source-digest: "b639c71949619069"
---

# sdlc-stack-python — Python (FastAPI / Flask) guidelines

> Generated from `framework/guidelines/python.md` — do not edit here. To change it: edit the source, list it in `.framework-customized`, run `python framework/scripts/knowledge_skills.py` and commit both.

> **When does Cody load this?** Whenever an approved spec targets a Python backend service. FastAPI is the default for new greenfield projects; Flask guidance applies when extending existing Flask codebases.
>
> **Targets (minimums, not pins):** Python ≥ 3.12 · FastAPI on a release that installs Starlette ≥ 0.48 (the RFC 9110 status names, e.g. `HTTP_422_UNPROCESSABLE_CONTENT`) · Pydantic v2 (≥ 2.0) with `pydantic-settings` · SQLAlchemy ≥ 2.0 (2.0-style `select()`, `async_sessionmaker`). Exact versions live in the project's lock file.

---

## How to use this skill

1. Read this index — not the topic files — to find what the change needs (the *Covers* column lists the sections inside each topic).
2. Open **only** the topic files the change touches (a new endpoint: the endpoint recipe, its error handling and the security topics it touches — not the whole guide).
3. Code that handles external input, auth, data or secrets: always read the **Security-sensitive patterns › Secure coding approach** topic and the topics for the risks involved.
4. Adding files or folders: also read **1. Canonical Folder Structure**.
5. Before you hand the change over (self-review): read **3. Common Pitfalls**.
6. Follow the recipe's structure; don't invent a new pattern where one exists here.

## Topics

| Topic | Covers | File | Size |
|---|---|---|---|
| 1. Canonical Folder Structure |  | [references/01-canonical-folder-structure.md](references/01-canonical-folder-structure.md) | 2 KB |
| 2. Recipes › Recipe: New Endpoint | Recipe: New Endpoint | [references/02-recipe-new-endpoint.md](references/02-recipe-new-endpoint.md) | 3 KB |
| 2. Recipes › Recipe: New Service / Domain Logic |  | [references/03-recipe-new-service-domain.md](references/03-recipe-new-service-domain.md) | 2 KB |
| 2. Recipes › Recipe: New Data Model / Entity |  | [references/04-recipe-new-data-model-entity.md](references/04-recipe-new-data-model-entity.md) | 3 KB |
| 2. Recipes › Recipe: Error Handling |  | [references/05-recipe-error-handling.md](references/05-recipe-error-handling.md) | 5 KB |
| 2. Recipes › Recipe: Logging |  | [references/06-recipe-logging.md](references/06-recipe-logging.md) | 2 KB |
| 2. Recipes › Recipe: Configuration |  | [references/07-recipe-configuration.md](references/07-recipe-configuration.md) | 2 KB |
| 2. Recipes › Recipe: Testing |  | [references/08-recipe-testing.md](references/08-recipe-testing.md) | 5 KB |
| Security-sensitive patterns › Overview |  | [references/09-security-sensitive-patterns.md](references/09-security-sensitive-patterns.md) | 1 KB |
| Security-sensitive patterns › Secure coding approach |  | [references/10-secure-coding-approach.md](references/10-secure-coding-approach.md) | 7 KB |
| Security-sensitive patterns › SQL / query injection |  | [references/11-sql-query-injection.md](references/11-sql-query-injection.md) | 1 KB |
| Security-sensitive patterns › OS command injection |  | [references/12-os-command-injection.md](references/12-os-command-injection.md) | 1 KB |
| Security-sensitive patterns › Broken access control / IDOR |  | [references/13-broken-access-control-idor.md](references/13-broken-access-control-idor.md) | 1 KB |
| Security-sensitive patterns › Secrets handling |  | [references/14-secrets-handling.md](references/14-secrets-handling.md) | 1 KB |
| Security-sensitive patterns › Unsafe deserialization |  | [references/15-unsafe-deserialization.md](references/15-unsafe-deserialization.md) | 1 KB |
| Security-sensitive patterns › SSRF |  | [references/16-ssrf.md](references/16-ssrf.md) | 3 KB |
| Security-sensitive patterns › Input validation |  | [references/17-input-validation.md](references/17-input-validation.md) | 1 KB |
| Security-sensitive patterns › Output encoding / XSS |  | [references/18-output-encoding-xss.md](references/18-output-encoding-xss.md) | 1 KB |
| Security-sensitive patterns › Authentication & token validation |  | [references/19-authentication-token.md](references/19-authentication-token.md) | 4 KB |
| Security-sensitive patterns › Password storage |  | [references/20-password-storage.md](references/20-password-storage.md) | 3 KB |
| Security-sensitive patterns › Cryptography & secure randomness |  | [references/21-cryptography-secure.md](references/21-cryptography-secure.md) | 2 KB |
| Security-sensitive patterns › Path traversal & file upload |  | [references/22-path-traversal-file-upload.md](references/22-path-traversal-file-upload.md) | 2 KB |
| Security-sensitive patterns › Mass assignment & excessive data exposure |  | [references/23-mass-assignment-excessive.md](references/23-mass-assignment-excessive.md) | 2 KB |
| Security-sensitive patterns › Rate limiting & resource consumption |  | [references/24-rate-limiting-resource.md](references/24-rate-limiting-resource.md) | 2 KB |
| Security-sensitive patterns › CORS, CSRF & security headers |  | [references/25-cors-csrf-security-headers.md](references/25-cors-csrf-security-headers.md) | 2 KB |
| Security-sensitive patterns › XML external entities (XXE) |  | [references/26-xml-external-entities-xxe.md](references/26-xml-external-entities-xxe.md) | 1 KB |
| Security-sensitive patterns › Security logging & error handling |  | [references/27-security-logging-error.md](references/27-security-logging-error.md) | 3 KB |
| Security-sensitive patterns › Regular-expression DoS (ReDoS) |  | [references/28-regular-expression-dos-redos.md](references/28-regular-expression-dos-redos.md) | 1 KB |
| Security-sensitive patterns › Supply chain & dependencies |  | [references/29-supply-chain-dependencies.md](references/29-supply-chain-dependencies.md) | 1 KB |
| 3. Common Pitfalls |  | [references/30-common-pitfalls.md](references/30-common-pitfalls.md) | 1 KB |
| 4. Integration with the SDLC Framework | Specs → Code; OpenAPI Alignment; Test ↔ test_preview Mapping; ADR Compliance; CI Integration | [references/31-integration-with-the-sdlc.md](references/31-integration-with-the-sdlc.md) | 2 KB |
