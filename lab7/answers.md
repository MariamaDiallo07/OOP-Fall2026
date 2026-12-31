# Lab 7: From Sequence Diagrams to Code

## Step 1

- (a) `User` is not an object in the program. It is an actor: whoever starts the scenario, from outside (here, the test code).
- (b) The return messages are 3, 5 and 7.
- (c) `Wallet` needs `withdraw` (message 2) and `deposit` (message 4).
- (d) The `transfer` object does not exist at the start; it is created during the scenario.
- (e) A transfer involves two wallets and creates a record. A separate service coordinates this, and `Wallet` only manages its own balance.

## Step 3

Prediction 1:

```text
Moussa → Awa: 50000 FCFA
65000 8000
```

Real output (before the fix in Step 4):

```text
Moussa → Awa: 50000 FCFA
65000 8000
```

- (a) Awa's extra money came from nowhere: `withdraw` refused and returned `false`, but `deposit` was still called.
- (b) The missing scenario is a refused withdrawal. The return value of message 2, `withdraw`, decides between the two.

## Step 4

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant S as service: TransferService
    participant From as from: Wallet
    participant To as to: Wallet
    User->>S: transfer(from, to, amount)
    S->>From: withdraw(amount)
    From-->>S: accepted?
    alt withdrawal accepted
        S->>To: deposit(amount)
        To-->>S: true
        create participant T as transfer: Transfer
        S->>T: new Transfer(from, to, amount)
        S-->>User: transfer
    else withdrawal refused
        S-->>User: undefined
    end
```

Question 3: the error is `'t1' is possibly 'undefined'.` (and the same for `'t2'`). `transfer` now returns `Transfer | undefined`, so TypeScript does not allow calling `describe()` without handling `undefined`.

## Step 5

Prediction 2:

```text
Awa → Moussa: 5000 FCFA
15000 8000
undefined
65000 8000
```

Question 4: the messages sent by this version are:

1. `deposit(amount)` to `to`
2. `withdraw(amount)` to `from`
3. `new Transfer(from, to, amount)`, only if both succeeded

`deposit` moved before `withdraw`. Money is added before we know it can be taken, which brings back the problem of Step 3: money created from nowhere.

## Step 6

Prediction 3:

```text
2 1000
Water true
Electricity false
Internet true
```

```mermaid
sequenceDiagram
    actor User
    participant P as payer: BillPayer
    participant W as wallet: Wallet
    participant B as bill: Bill
    User->>P: payAll(fatou, bills)
    loop for each bill
        P->>B: getAmount()
        B-->>P: amount
        P->>W: withdraw(amount)
        W-->>P: accepted?
        opt withdrawal accepted
            P->>B: markPaid()
        end
    end
    P-->>User: count
```

- (a) `opt`, because there is only one branch: when the withdrawal is refused, nothing happens.
- (b) No. `markPaid()` returns `void`, so the caller has no value to use.

## Step 7

| Diagram | Message | Receiver's class | Method in `transfer.ts`, with its return type |
|---|---|---|---|
| Step 4 | `withdraw(amount)` | `Wallet` | `withdraw(amount: number): boolean` |
| Step 4 | `deposit(amount)` | `Wallet` | `deposit(amount: number): boolean` |
| Step 4 | `new Transfer(from, to, amount)` | `Transfer` | `constructor(from: Wallet, to: Wallet, amount: number)` |
| Step 6 | `getAmount()` | `Bill` | `getAmount(): number` |
| Step 6 | `withdraw(amount)` | `Wallet` | `withdraw(amount: number): boolean` |
| Step 6 | `markPaid()` | `Bill` | `markPaid(): void` |

```mermaid
classDiagram
    direction LR
    class Wallet {
        +withdraw(amount: number) boolean
        +deposit(amount: number) boolean
    }
    class Transfer {
        +Transfer(from: Wallet, to: Wallet, amount: number)
    }
    class Bill {
        +getAmount() number
        +markPaid() void
    }
    class TransferService
    class BillPayer
    TransferService ..> Wallet
    TransferService ..> Transfer
    BillPayer ..> Wallet
    BillPayer ..> Bill
    Transfer --> "1" Wallet : from
    Transfer --> "1" Wallet : to
```

## Part C — first draft

```mermaid
sequenceDiagram
    actor User
    participant S as service: CashOutService
    participant A as agent: Agent
    participant F as fees: FeePolicy
    participant C as customer: Wallet
    participant N as notifier: Notifier
    User->>S: cashOut(customer, agent, amount)
    S->>A: isOpen()
    A-->>S: open?
    break agent is closed
        S-->>User: undefined
    end
    S->>F: feeFor(amount)
    F-->>S: fee
    S->>C: withdraw(amount + fee)
    C-->>S: accepted?
    break wallet refuses
        S-->>User: undefined
    end
    S->>A: receive(amount)
    create participant R as receipt: Receipt
    S->>R: new Receipt(customer, agent, amount, fee)
    opt amount >= 100000
        S-)N: sendSms(customer, amount)
    end
    S-->>User: receipt
```

## Part C — final

```mermaid
sequenceDiagram
    actor User
    participant S as service: CashOutService
    participant A as agent: Agent
    participant F as fees: FeePolicy
    participant C as customer: Wallet
    participant N as notifier: Notifier
    User->>S: cashOut(customer, agent, amount)
    S->>A: isOpen()
    A-->>S: open?
    break agent is closed
        S-->>User: undefined
    end
    S->>F: feeFor(amount)
    F-->>S: fee
    S->>C: withdraw(amount + fee)
    C-->>S: accepted?
    break wallet refuses
        S-->>User: undefined
    end
    S->>A: receive(amount)
    create participant R as receipt: Receipt
    S->>R: new Receipt(customer, agent, amount, fee)
    opt amount >= 100000
        S-)N: sendSms(customer, amount)
    end
    S-->>User: receipt
```

## Step 10

(a) I changed nothing between the draft and the final diagram. I checked that the code sends the messages in the same order, uses the same method names, stops on both refusals, and sends the SMS only for 100000 FCFA or more.

(b) Class diagram of `cashout.ts`:

```mermaid
classDiagram
    direction LR
    class CashOutService {
        +cashOut(customer: Wallet, agent: Agent, amount: number) Receipt
    }
    class Agent {
        +isOpen() boolean
        +receive(amount: number) void
    }
    class FeePolicy {
        +feeFor(amount: number) number
    }
    class Wallet {
        +withdraw(amount: number) boolean
    }
    class Notifier {
        +sendSms(customer: Wallet, amount: number) void
    }
    class Receipt {
        +Receipt(customer: Wallet, agent: Agent, amount: number, fee: number)
    }
    CashOutService --> "1" FeePolicy
    CashOutService --> "1" Notifier
    CashOutService ..> Wallet
    CashOutService ..> Agent
    CashOutService ..> Receipt
    Receipt --> "1" Wallet
    Receipt --> "1" Agent
    Notifier ..> Wallet
```

(c) The last message before the refusal is `withdraw(50500)` to `customer`, which returns `false`.
