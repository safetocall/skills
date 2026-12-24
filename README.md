# SafeToCall agent skill

A skill that tells an AI agent when and how to run a read-only check before it sends an EVM transaction
(swap, approve, deposit, transfer to a contract or token).

The check answers with one of three words, `no_flags_found`, `caution` or `stop`, and always lists what it did
not check (`not_checked[]`). It is not an audit.

## Install

```bash
npx skills add safetocall/skills
```

Or copy `skills/safetocall/` into your agent's skills folder.

## What the agent gets

- `SKILL.md`: when to run the check, how to call it, and what to do with each verdict
  (`stop`: do not send; `caution`: ask the user; a malformed answer or a timeout is handled like `caution`).
- `scripts/check.sh`: one GET with a 30 s timeout that validates the answer.
- `references/`: the API, payment options and the answer fields.

## MetaMask Agent Wallet

Agents that act through the MetaMask `mm` CLI: [skills/safetocall/references/metamask-agent-wallet.md](skills/safetocall/references/metamask-agent-wallet.md) maps each `mm` operation to the address to check, and shows how the wallet pays per call over x402.

## Coinbase Wallet MCP

[skills/safetocall/plugins/safetocall.md](skills/safetocall/plugins/safetocall.md) follows the Wallet MCP custom-plugin format: run the check before `send_calls`, `swap` or an approval, and what to do with each verdict.

## Wallet connectors

Three packages put the same check in front of a wallet's signature; source and limits:
[safetocall/wallet-connectors](https://github.com/safetocall/wallet-connectors).

| npm package | Works with |
|---|---|
| [`safetocall-wdk-middleware`](https://www.npmjs.com/package/safetocall-wdk-middleware) | Tether WDK (EVM accounts) |
| [`safetocall-dynamic-review`](https://www.npmjs.com/package/safetocall-dynamic-review) | Dynamic Transaction Review (your webhook) |
| [`safetocall-turnkey-coapprover`](https://www.npmjs.com/package/safetocall-turnkey-coapprover) | Turnkey consensus policies (a second approver with your own key) |

They are not made, reviewed or endorsed by those vendors.

## Cost

- Free key, no account: 100 checks a day (`POST https://safetocall.xyz/v1/keys/free`).
- Free remote MCP server, rate-limited: `https://safetocall.xyz/mcp`.
- Pay per call over x402 (USDC on Base); the live `402` answer states the price.

The skill tells the agent to ask the user before creating a key or paying.

## Links

- Service and docs: https://safetocall.xyz
- Machine-readable docs: https://safetocall.xyz/llms.txt
- Signed answers can be checked for free: `POST https://safetocall.xyz/v1/verify` with the whole answer

MIT license.
