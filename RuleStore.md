The `RuleStore` class provides an organized way to manage transformation rules for your variables. It works in conjunction with the `Transformer` class, which uses these rules to match and replace placeholders in text strings based on the identifiers defined within the `RuleStore`.

### `RuleStore(rules: Rule[]): RuleStore`

- **Purpose:** Manages and organizes multiple transformation rules for Discord bot messages.
- **Parameters:**
  - `rules`: An array of `Rule` objects that define how text should be transformed.
- **Returns:** A `RuleStore` instance that can be used to apply and manage the rules.
