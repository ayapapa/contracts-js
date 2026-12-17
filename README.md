[![CI](https://github.com/ayapapa/contracts-js/actions/workflows/ci.yml/badge.svg)](https://github.com/ayapapa/contracts-js/actions/workflows/ci.yml)
![Coverage](https://raw.githubusercontent.com/ayapapa/contracts-js/main/badges/coverage-total.svg)
![Branches](https://raw.githubusercontent.com/ayapapa/contracts-js/main/badges/coverage-branches.svg)
![Functions](https://raw.githubusercontent.com/ayapapa/contracts-js/main/badges/coverage-functions.svg)
![Lines](https://raw.githubusercontent.com/ayapapa/contracts-js/main/badges/coverage-lines.svg)
![Statements](https://raw.githubusercontent.com/ayapapa/contracts-js/main/badges/coverage-statements.svg)

## Table of contents
[Overview](#overview) | [API Reference](#api-reference) | [Installation](#installation) | [Contract Types](#contract-types) | [Usage](#usage)

# contracts-js
## Overview
A lightweight Design by Contract library for JavaScript.</br>
Provides runtime contract checks based on Design by Contract principles.</br>
All check functions return the evaluated condition itself, so they can be used directly in control flow when exception throwing is suppressed.

## API Reference
[API document](https://github.com/ayapapa/contracts-js/blob/main/docs/api.md)<br>
Implementation examples are also included.

## Installation

### Install from npm registry
Available now.
```bash
npm install @ayapapa-npm/contracts-js
```

### Install directly from GitHub Release:
Available now.
Check for the latest version before installation: https://github.com/ayapapa/contracts-js/releases
```bash
npm install https://github.com/ayapapa/contracts-js/releases/download/X.Y.Z/ayapapa-npm-contracts-js-X.Y.Z.tgz
```
If you see the error:
```
npm error code EALLOWREMOTE
npm error Fetching packages of type "remote" have been disabled
```
allow remote packages:

```bash
npm config set allow-remote all
```
Then run the install command again:
```bash
npm install https://github.com/ayapapa/contracts-js/releases/download/X.Y.Z/ayapapa-npm-contracts-js-X.Y.Z.tgz
```

## Contract Types

`contracts-js` provides runtime checks based on **Design by Contract** principles.

The library provides four types of contracts:

| Contract    | Purpose                | When to use                                                | Responsibility          |
| ----------- | ---------------------- | ---------------------------------------------------------- | ----------------------- |
| `REQUIRE`   | Precondition           | Check conditions before execution starts                   | Caller                  |
| `VERIFY`    | Intermediate condition | Check assumptions or intermediate results during execution | Internal process        |
| `ENSURE`    | Postcondition          | Check conditions after execution completes                 | Function                |
| `INVARIANT` | State consistency      | Check conditions that must remain valid over time          | Object / Data structure |

### Quick Guide

#### REQUIRE - "Can this operation start?"

Use `REQUIRE` to validate conditions that must be satisfied before calling a function.

Examples:

* Function arguments are valid.
* Required objects exist.
* Required external conditions are available.

```javascript
Contracts.REQUIRE(
  user !== null,
  'User is required'
);
```

---

#### VERIFY - "Is the current processing state valid?"

Use `VERIFY` to check intermediate assumptions or temporary states during execution.

Examples:

* Intermediate calculation results.
* Internal processing states.
* Temporary assumptions.

Do not use `VERIFY` for input validation.
Use `REQUIRE` for conditions required before execution.

```javascript
Contracts.VERIFY(
  result >= 0,
  'Intermediate result must not be negative'
);
```

---

#### ENSURE - "Did the operation complete correctly?"

Use `ENSURE` to verify guarantees provided by a function after execution.

Examples:

* Return values are valid.
* State changes completed correctly.
* Processing results satisfy expected conditions.

```javascript
Contracts.ENSURE(
  result !== null,
  'Result must be available'
);
```

---

#### INVARIANT - "Is the object still valid?"

Use `INVARIANT` to verify conditions that represent the internal consistency of an object or data structure.

Examples:

* Internal values remain consistent.
* Object state rules are maintained.
* Data structure integrity is protected.

```javascript
Contracts.INVARIANT(
  balance >= 0,
  'Balance cannot be negative'
);
```

## Usage

```javascript
import { Contracts } from '@ayapapa-npm/contracts-js';
// or:
// import Contracts from '@ayapapa-npm/contracts-js';

// CommonJS:
// const { Contracts } = require('@ayapapa-npm/contracts-js');

// Enable debug mode
Contracts.setConfig({ debug: true });


// REQUIRE: Check a precondition
function divide(a, b) {
  Contracts.REQUIRE(
    b !== 0,
    'Divisor cannot be zero'
  );

  return a / b;
}


// ENSURE: Check a postcondition
function getPositiveNumber(x) {
  Contracts.REQUIRE(
    x > 0,
    'Input must be positive'
  );

  const result = x * 2;

  Contracts.ENSURE(
    result > 0,
    'Result must be positive'
  );

  return result;
}


// INVARIANT: Check object state consistency
class BankAccount {
  constructor(balance) {
    this.balance = balance;
  }

  withdraw(amount) {
    Contracts.REQUIRE(
      amount >= 0,
      'Amount must not be negative'
    );

    this.balance -= amount;

    Contracts.INVARIANT(
      this.balance >= 0,
      'Balance cannot be negative'
    );
  }
}


// VERIFY: Check an intermediate condition
function processAccount(account) {
  const calculatedBalance = calculateBalance(account);

  Contracts.VERIFY(
    calculatedBalance >= 0,
    'Intermediate balance is invalid'
  );

  return calculatedBalance;
}
```

**IMPORTANT**: To avoid configuration conflicts with other modules using this library, please create and use separate contract objects as shown below.
```javascript
import { createContracts } from '@ayapapa-npm/contracts-js';

const MyContracts = createContracts();
....
```

**XXX_DEBUG() performs the same action as XXX() in debug mode; otherwise, no action.**

## How parameters are passed to error classes
The following is an example using `VERIFY()`, but the same principle applies to all others.

```ts
VERIFY(condition, message, ErrorClass) 
  => if (condition === false) throw new ErrorClass(message)

VERIFY(condition, message, ErrorClass, { hoge: "hello" })
  => if (condition === false) throw new ErrorClass(message, { hoge: "hello" })

VERIFY(condition, message, ErrorClass, ["hello", 1234]) 
  => if (condition === false), throw new ErrorClass(message, ...["hello", 1234])

VERIFY(condition, message, ErrorClass, { hoge: "hello" }, { hogehoge: 123 }) 
  => if (condition === false) throw Object.asigne(new ErrorClass(message, { hoge: "hello" }), { hogehoge: 123 })

VERIFY(condition, message, ErrorClass, ["hello", 1234], { hogehoge: 123 }) 
  => if (condition === false) throw Object.asigne(new ErrorClass(message, ...["hello", 1234]), { hogehoge: 123 })

VERIFY(condition, message, ErrorClass, undefined, { hogehoge: 123 }) 
  => if (condition === false) throw Object.asigne(new ErrorClass(message), { hogehoge: 123 })
```

