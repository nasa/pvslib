# fixed_point

Fixed-point arithmetic for PVS. A fixed-point format is given by a base, a number of
fractional digits (the scaling factor) and a maximum representation; a fixed-point number is
a bounded integer (its representation) whose real value is the integer shifted by the scaling
factor. The library defines conversions between reals and fixed-point numbers for any rounding
function that is monotone and range-preserving, in particular rounding to nearest with ties to
even; total, saturating operations (addition, subtraction, multiplication, division, negation,
absolute value, natural logarithm and exponential) and comparisons; and bounds on the
accumulated round-off error of each operation, given the errors of its arguments.

## Highlights

All operations are total functions, so the specifications can be evaluated directly, e.g., with
PVSio. Results that do not fit in the format are saturated to the largest or smallest
representable value, and inputs for which an operation is mathematically undefined (division by
zero, logarithm of a non-positive number) also produce the smallest value, as fixed-point
libraries such as libfixmath do. The error bounds hold for inputs where the operations are
defined. Rounding errors are measured in real units: for rounding to nearest, the error of each
rounding is at most half a unit in the last place (`base^-scaling_factor / 2`).

### Major theorems

| Theorem | Location | PVS Name |
| --- | --- | --- |
| Error bound for addition and subtraction, without overflow | `fixed_point@accumulated_error` | `accum_err_add`, `accum_err_sub` |
| Error bound for addition and subtraction, with saturation on overflow | `fixed_point@accumulated_error` | `accum_err_add_overflow`, `accum_err_sub_overflow` |
| Error bound for multiplication, without overflow | `fixed_point@accumulated_error` | `accum_err_mul` |
| Error bound for multiplication, with saturation on overflow | `fixed_point@accumulated_error` | `accum_err_mul_overflow` |
| Error bound for division | `fixed_point@accumulated_error` | `accum_err_div` |
| Error bounds for negation and absolute value | `fixed_point@accumulated_error` | `accum_err_neg`, `accum_err_abs` |
| Error bounds for the natural logarithm and the exponential | `fixed_point@accumulated_error` | `accum_err_ln`, `accum_err_exp` |
| Rounding to nearest (even) is within half a unit, is the identity on integers, and is monotone | `fixed_point@roundings` | `rne_error`, `rne_int`, `rne_monotone` |

![zoomed dependency graph](./fixed_point-zoomed.svg "Zoomed Dependency Graph")

# Contributors
* Anthony Dario, University of Oregon
* Laura Titolo, AMA Inc.
* Mariano Moscato, AMA Inc.

Anthony Dario's work on this library was carried out under the AMA Inc. internship program,
funded by NASA through RSES.

The library was completed in December 2026 with the help of Claude Opus 5.5 through Claude Code,
directed by Mariano Moscato: several definitions were corrected (error bounds in real units,
rounding before scaling in `ln` and `exp`, saturation of undefined inputs) and the remaining
proofs were finished. PVS checks every step of every proof.

## Maintainer
* Mariano Moscato, AMA Inc.

# Dependencies

![dependency graph](./fixed_point.svg "Dependency Graph")
