---
'@vampireneo/convert-to-chinese-number': patch
---

Fix output for special and very small numbers

- Numbers that JavaScript writes in scientific notation, such as `1e-7`, now convert correctly instead of including `undefined`
- `Infinity` and `-Infinity` now return `無限大` and `負無限大` instead of causing a stack overflow
- `NaN` now throws a `TypeError` instead of returning an empty string
- Include the MIT license file in the package
