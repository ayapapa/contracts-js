[**@ayapapa-npm/contracts-js**](../api.md)

***

[@ayapapa-npm/contracts-js](../api.md) / Config

# Interface: Config

Defined in: [lib/Contracts.ts:20](https://github.com/ayapapa/contracts-js/blob/a775ac51bc85d38aa8b9d097383e4b0d4310f207/src/lib/Contracts.ts#L20)

Configuration

## Properties

### debug?

> `optional` **debug?**: `boolean`

Defined in: [lib/Contracts.ts:26](https://github.com/ayapapa/contracts-js/blob/a775ac51bc85d38aa8b9d097383e4b0d4310f207/src/lib/Contracts.ts#L26)

Debug mode state.
If `true`, `debug_mode`(internal state) is enabled; otherwise, it is disabled.
Default is `false`.

***

### logger?

> `optional` **logger?**: [`LogProvider`](../type-aliases/LogProvider.md)

Defined in: [lib/Contracts.ts:34](https://github.com/ayapapa/contracts-js/blob/a775ac51bc85d38aa8b9d097383e4b0d4310f207/src/lib/Contracts.ts#L34)

External logger.
If specified, it is used instead of the standard logger, `console`.
This module uses only the `error` method.
Default is `console`.

***

### returnType?

> `optional` **returnType?**: `"boolean"` \| `"void"`

Defined in: [lib/Contracts.ts:43](https://github.com/ayapapa/contracts-js/blob/a775ac51bc85d38aa8b9d097383e4b0d4310f207/src/lib/Contracts.ts#L43)

The return type of the evaluation method.<br>
When `void` is specified as the return type and debug mode is off,
`XXX_DEBUG()` neither evaluates the first argument nor validates the evaluation callback.
As a result, any provided evaluation callback is not invoked.
Default is `void`.
