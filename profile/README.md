<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CarapaceHQ/.github/main/profile/assets/carapace-stacked-v2-reverse.png">
    <img src="https://raw.githubusercontent.com/CarapaceHQ/.github/main/profile/assets/carapace-stacked-v2.png" alt="Carapace" width="280">
  </picture>
</p>

Carapace helps developers and operators detect suspicious or abusive agent behavior before it becomes a production incident.

## First Promise

The first Carapace slice is deliberately narrow:

- capture behavioral telemetry from an AI-facing API
- evaluate that telemetry with transparent starter rules
- produce clear local policy outcomes such as `log`, `rate_limit`, or `block`
- make the path from request to detection explainable

## Public Repos

- [`carapace-schemas`](https://github.com/CarapaceHQ/carapace-schemas): canonical event schemas and telemetry contracts
- [`carapace-js`](https://github.com/CarapaceHQ/carapace-js): JavaScript packages, starting with `@carapacehq/express`
- [`carapace-detection-rules`](https://github.com/CarapaceHQ/carapace-detection-rules): maintained starter rule packs
- [`carapace-playground`](https://github.com/CarapaceHQ/carapace-playground): local demo environment and reference integration flow
- [`carapace-docs`](https://github.com/CarapaceHQ/carapace-docs): public docs and architecture guidance

## First Package

The first public package target is `@carapacehq/express`.

It will sit between a running Express app and a local rule engine so teams can see what suspicious traffic looks like before they need a large platform.

## Support Carapace

- Support on Patreon: <https://www.patreon.com/carapacehq>
- Follow the repo set as the first local-first demo loop comes online

## Current Status

The repo surfaces are live and the first implementation slice is now ready to begin inside the new public repo set.

