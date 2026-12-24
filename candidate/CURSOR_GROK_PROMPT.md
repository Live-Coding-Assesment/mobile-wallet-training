# Suggested Cursor/Grok prompt

Paste this into Cursor's AI chat if the assessor asks you to inspect or improve the local simulator:

> Review this repository as a mobile-cryptocurrency-wallet user-experience assessment. Do not connect to a blockchain, wallet, exchange, external API, or remote service. Do not request or generate real credentials or recovery phrases.
>
> Explain the purpose of each screen and identify any missing safety checks in the simulated onboarding, send, receive, transaction-status, and troubleshooting flows.
>
> Use only the fictional data already in the project. If you suggest a transaction flow, ensure it remains a simulation and clearly displays the asset, network, recipient, amount, fee, and irreversible-action warning before a simulated confirmation.
>
> Distinguish facts from assumptions. Where information is insufficient, explain what should be verified rather than guessing.

## Candidate note

You do not need to build a complete application. The prompt is a support tool for explaining and reviewing wallet workflows. The assessor is evaluating your crypto-wallet knowledge, not prompt-engineering fluency.
