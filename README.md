<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/statement-dark.svg">
  <img src="assets/statement-light.svg" width="100%" alt="Account statement for hessax24, fintech and blockchain. Focus: payments that clear once, and fees and totals that add up. Learning: price oracles.">
</picture>

I work where fintech meets blockchain, mostly on the unglamorous questions. Who is allowed to move this money? Can it be paid twice? Do the totals still add up? I'm building those skills in open source.

## How a payment should clear

```mermaid
sequenceDiagram
    participant P as Payer
    participant C as Contract
    participant R as Recipient
    P->>C: Signed payment
    Note over C: Checks signature,<br/>balance and limits
    C->>R: Pays once
    P->>C: Same payment again
    C-->>P: Rejected
```

## Statement of skills

| Entry | Details | Status |
|:--|:--|--:|
| Languages | Rust, TypeScript, JavaScript | In use |
| Contracts | Soroban SDK | In use |
| Frontend | React | In use |
| Mutation testing | Checking that the tests catch mistakes | Accruing |
| Price oracles | Refusing to act on stale prices | Accruing |
| On-chain dividends | Fair splits, no lost remainders | Accruing |

<sub>"Accruing" means I'm still learning it.</sub>
