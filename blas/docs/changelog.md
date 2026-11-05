# BLAS Module Changelog

_This page documents the version history of the KDB-X BLAS Module, including released versions, fixes, and improvements._

## 1.2.3

**Fixes and Improvements**
- A `params` option of the wrong type (e.g. `alpha:2` instead of `alpha:2f`), an unknown key or a repeated key now signals an error. Previously the option was silently ignored and its default used.
- Invalid option values are reported as `invalid <option>` (previously `trans value`, `invalid_side`, `invalid_trans` or unchecked); `transA`/`transB`/`uplo`/`side`/`diag` are now validated and case-insensitive in every function.
- Empty, ragged and (where square is required) non-square matrices are rejected.
- Vector length checks in `daxpy`, `dcopy`, `ddot`, `drot` and `dswap` were never applied; mismatched lengths now signal an error instead of reading or writing out of bounds.
- `dgemv`/`dgbmv` y length check was testing `x`.
- `kl`/`ku` given as q longs were ignored; they are now honoured and must be non-negative.
- `dsbmv` and `dspmv` validate the matrix and `y` sizes.
- Removed the "using default values" messages printed to stdout.

## 1.2.2

**Release Date**: 2026-09-11

**Fixes and Improvements**
- Improved error handling and argument validation
- Added installing with qmamba instructions

## 1.2.0

**Release Date**: 2026-05-13

**Fixes and Improvements**
- Additional argument validation
