# Repository agent guidance

Before working in this repository, read the shared DOGESEC guidance in
[.agent-guidance/AGENTS.md](.agent-guidance/AGENTS.md), then read the linked
Stixify and external API consumer guides. This repository-specific file adds
the rules below.

- Treat this extension as a production-critical Stixify API consumer.
- Preserve the `API-KEY` authentication contract and never commit API keys or
  captured customer content.
- For API-facing changes, validate the extension build plus submission, job
  polling, quota/error handling, and hosted-result URL construction against an
  ephemeral isolated Stixify environment.
- Coordinate incompatible API changes with the Stixify server release; do not
  assume the extension auto-updates immediately for every installed user.

## Brand and writing

Before changing visual identity, interface text, or public-facing copy, read the
relevant [brand and writing guide](https://github.com/muchdogesec/agent-guidance/tree/main/docs/brand) in the
internal `muchdogesec/agent-guidance` repository. Use the [public brand kit](https://xn--8k8h.dogesec.com/)
for logo files, colour tokens, and product names.
