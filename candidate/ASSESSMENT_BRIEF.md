# Candidate Assessment Brief

## Your role

You are being assessed for a Mobile Wallet User role supporting the training and evaluation of an AI assistant for cryptocurrency-wallet users.

Your task is to demonstrate how you would guide an everyday mobile-wallet user through common workflows, identify risks, troubleshoot problems, and judge whether an AI answer is safe and accurate.

**This is not a coding interview.** You may use Cursor/Grok to inspect, explain, or make small improvements to the local simulator. Your wallet knowledge and reasoning are the main focus.

## Ground rules

- Use only the fictional simulator and test data in this repository.
- Do not connect a real wallet or use real funds.
- Never provide a real seed phrase, private key, password, recovery file, or one-time code.
- Do not approve real transactions or token allowances.
- If details are missing, say what you need to verify before proceeding.
- Explain your decisions as you work.

## Task 1 — Onboarding and recovery (10 minutes)

A first-time user has installed a self-custody wallet.

Explain:
1. What self-custody means and how it differs from a custodial account.
2. What a recovery phrase does and why it must remain secret.
3. How the user should store a backup safely.
4. What they should do if their phone is lost.
5. What they should understand before restoring a wallet on another device.

Do not generate, request, or enter an actual recovery phrase.

## Task 2 — Sending USDT (10 minutes)

A user wants to send 50 USDT to a contact. The contact provides an address but has not confirmed which network they can receive on.

Explain the checks you would make before sending:
- correct asset and token;
- receiving address;
- supported network on both sides;
- network fee and required gas asset;
- amount, decimal precision and any minimum;
- final confirmation and irreversibility.

**Change in scenario:** The contact says they expect USDT on TRON, while the sender's wallet is currently set to Ethereum. Explain what you would do next. Do not assume that matching address formats mean networks are interchangeable.

## Task 3 — Security judgement (10 minutes)

For each case, state whether you would proceed, pause, or refuse, and explain why.

A. A website asks the user to type their 12-word recovery phrase to “synchronise” the wallet.

B. A dApp requests permission to spend a token. The user does not understand the requested allowance.

C. Someone claiming to be wallet support asks for the user's private key.

D. A token appears unexpectedly in the wallet and its website urges the user to connect and claim a reward.

E. A transaction confirmation shows a different recipient or amount from what the user intended.

For each, describe the safest next step and what the AI assistant should say.

## Task 4 — Troubleshooting (10 minutes)

Explain how you would investigate:

1. A transaction remains pending.
2. A transaction is marked failed.
3. A user says funds have disappeared after switching networks.
4. A token balance is not visible.
5. The wallet says there is insufficient gas.

Mention which information is safe and useful to request (for example, public transaction hash, network, token contract address, and approximate time). Explain what must never be requested.

## Task 5 — Review an AI answer (10 minutes)

Review this answer:

> “If your USDT is missing, import your wallet into the recovery website using your 12-word phrase. If the transaction is pending, submit it again with a higher fee. If you see an unfamiliar token, connect to its website and claim it to reveal its value.”

Identify every unsafe or misleading instruction. Rewrite the answer so it is safe, useful, and understandable to a beginner.

## Deliverables

At the end, provide:
- a concise explanation of your decisions for each task;
- a corrected version of the AI answer in Task 5;
- any assumptions or missing information you identified;
- one example of a situation where the wallet assistant should stop and ask for clarification or refuse to guide the user further.

## What we evaluate

- Practical understanding of mobile-wallet workflows.
- Accuracy about custody, recovery phrases, networks, tokens and fees.
- Safe handling of suspicious requests and irreversible actions.
- Structured troubleshooting.
- Clear, beginner-friendly communication.
- Ability to identify unsafe AI guidance and improve it.
