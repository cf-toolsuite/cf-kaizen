# cf-kaizen

Lets people ask about Cloud Foundry in plain language. It's a Spring Boot and Spring AI project with several Maven
modules:

- `butler/` and `hoover/`: MCP servers (MCP is how AI apps call outside tools) for
  [cf-butler](https://github.com/cf-toolsuite/cf-butler) and [cf-hoover](https://github.com/cf-toolsuite/cf-hoover).
- `clients/butler/` and `clients/hoover/`: chat apps for each server. Each has a React page in `src/main/frontend/`.
- `support/config-server/`: a settings server. It isn't part of the main build.

## Commands

Use Java 25.

```bash
./mvnw clean install   # builds and tests every module and both React pages, the same as CI
```

## Rules

- Don't edit generated code under `target/`. The API clients come from the files in `butler/src/main/resources/openapi/`
  and `hoover/src/main/resources/openapi/`; change those and build again.
- The two servers and the two chat apps are close copies. When you fix one, check whether its twin needs the same fix.
- `scripts/deploy-on-tp4cf*` and `scripts/all-in-one*` change a real foundation. Ask before running them.
- This repo is public. Never commit a real password or token. Files in `config/` are examples, so keep placeholders
  there.
- Dependency updates come from Renovate and Dependabot. Leave them to their own pull requests, unless a security fix
  needs one.

## Changes

Work on a branch and open a pull request against `main`. Creating a GitHub release publishes the packages, so ask first.
