# convert-to-chinese-number

## 1.1.6

### Patch Changes

- [#68](https://github.com/vampireneo/Convert-to-Chinese-Number/pull/68) [`b442662`](https://github.com/vampireneo/Convert-to-Chinese-Number/commit/b44266291120ebe50351ca7f4e2217d56541d650) Thanks [@vampireneo](https://github.com/vampireneo)! - Fix output for special and very small numbers

  - Numbers that JavaScript writes in scientific notation, such as `1e-7`, now convert correctly instead of including `undefined`
  - `Infinity` and `-Infinity` now return `無限大` and `負無限大` instead of causing a stack overflow
  - `NaN` now throws a `TypeError` instead of returning an empty string
  - Include the MIT license file in the package

## 1.1.5

### Patch Changes

- [#57](https://github.com/vampireneo/Convert-to-Chinese-Number/pull/57) [`9ca7219`](https://github.com/vampireneo/Convert-to-Chinese-Number/commit/9ca721900ba343a64d609bd38ad564a65da5e102) Thanks [@vampireneo](https://github.com/vampireneo)! - Nothing changed, just refactoring

## 1.1.4

### Patch Changes

- [#55](https://github.com/vampireneo/Convert-to-Chinese-Number/pull/55) [`c5a8673`](https://github.com/vampireneo/Convert-to-Chinese-Number/commit/c5a86738e0e4639227cb2caefb8c790858e08337) Thanks [@vampireneo](https://github.com/vampireneo)! - Update dependencies

## 1.1.1

### Patch Changes

- [`8525045`](https://github.com/vampireneo/Convert-to-Chinese-Number/commit/8525045230d940aa072eb3a4907723f8f0108d6e) - Add keywords in package.json

## 1.1.0

### Minor Changes

- [`7f670ed`](https://github.com/vampireneo/Convert-to-Chinese-Number/commit/7f670ed2036de91cf9ef225a39a689be15b2cac7) - Added a new function `toChineseFinancialNumeral` to convert numbers to financial numerals
  - Updated README
  - Cleaned up CHANGELOG
  - Updated dependencies

### Patch Changes

- [`7f670ed`](https://github.com/vampireneo/Convert-to-Chinese-Number/commit/7f670ed2036de91cf9ef225a39a689be15b2cac7) - Add more tests for interior zeros case

## 1.0.0

### Main Changes

- init release
