<p align="center">
  <img src="assets/readme-banner.svg" alt="Sesi Math — A practical mathematics library for Sesi" width="100%">
</p>

<p align="center">
  <img src="assets/badge-sesi.svg" alt="Sesi v1.9.0" height="25">
  <a href="API.md"><img src="assets/badge-api.svg" alt="API: 195 exports" height="25"></a>
  <a href="examples"><img src="assets/badge-examples.svg" alt="Examples: 6 workflows" height="25"></a>
  <img src="assets/badge-license.svg" alt="License: MIT" height="25">
</p>

A general-purpose math library for Sesi. It exports more than 190 helpers for everyday arithmetic, statistics, number theory, geometry, matrices, complex numbers, finance, and physics.

See the complete [`API.md`](API.md) reference for every exported constant and function.

## Install

Install this package using the branch, tag, or commit to pin:

```bash
sesi install Misterscan/math#ref
```

This command:

1. Resolves the requested branch, tag, or commit from Git.
2. Creates or updates `sesi.json` in the consuming project.
3. Extracts the package into `sesi_modules/math`.

Replace `ref` with the desired branch, tag, or commit. For reproducible builds, prefer a release tag or commit over a moving branch.

## Import

Import the complete module under a namespace:

```sesi
allow "math" in as Math

let roots = Math.quadraticRoots(1, -5, 6)
show "Solutions to x² - 5x + 6 = 0:" roots
```

Or import only the exports a script needs:

```sesi
allow "math" in with {mean, median, percentile}

let response_times = [120, 135, 128, 142, 119, 310]
let p95 = percentile(response_times, 95)

show "Median latency:" median(response_times) "ms"
show "95th percentile:" p95 "ms"
show "Mean latency:" mean(response_times) "ms"
```

## Start with the examples

The examples demonstrate common workflows across the library's major API areas.

| Example                                                                 | What it teaches                                                           | Representative exports                                                                    |
| ----------------------------------------------------------------------- | ------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| [`01-order-summary.sesi`](examples/01-order-summary.sesi)               | Compose arithmetic into a checkout calculation and enforce a budget       | `accumulate`, `multiply`, `subtract`, `add`, `round`, `clamp`                             |
| [`02-analyze-scores.sesi`](examples/02-analyze-scores.sesi)             | Build a statistical report and identify high performers                   | `mean`, `median`, `percentile`, `sampleStandardDeviation`, `weightedMean`, `correlation`  |
| [`03-plan-a-site.sesi`](examples/03-plan-a-site.sesi)                   | Combine areas, distances, midpoints, and line equations                   | `rectangleArea`, `circleArea`, `distance`, `midpoint`, `lineEquation`                     |
| [`04-number-theory.sesi`](examples/04-number-theory.sesi)               | Generate primes and inspect factors, divisors, coprimes, and combinations | `isPrime`, `primeFactors`, `divisors`, `totient`, `gcd`, `lcm`, `combinations`            |
| [`05-growth-projections.sesi`](examples/05-growth-projections.sesi)     | Compare simple, periodic, and continuous growth over time                 | `simpleInterest`, `compoundAmount`, `continuousCompoundAmount`, `percentChange`           |
| [`06-matrices-and-complex.sesi`](examples/06-matrices-and-complex.sesi) | Run a tiny linear model and transform a complex signal                    | `mat_dot`, `mat_transpose`, `mat_scale`, `mat_mse`, `complexMultiply`, `complexMagnitude` |

Run any example from the root of the repository:

```bash
# If installed, cd into sesi_modules/math
cd sesi_modules/math

# Then run any example
sesi examples/01-order-summary.sesi
sesi examples/02-analyze-scores.sesi
sesi examples/03-plan-a-site.sesi
sesi examples/04-number-theory.sesi
sesi examples/05-growth-projections.sesi
sesi examples/06-matrices-and-complex.sesi
```

The repository examples import `../main.sesi` so they work directly from a clone. In a consuming project, change that first line to an installed package import:

```sesi
allow "math" in with {mean, median, percentile}
```

## Export guide

The following map helps locate the right part of the API. See [`API.md`](API.md) for every signature and behavior note.

| Area                        | Common exports                                                                                                                              |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Constants                   | `INFINITY`, `NaN`, `pi`, `e`, `tau`, `phi`, `sqrt2`, `sqrt1_2`, `ln2`, `ln10`, `log2e`, `log10e`, `epsilon`, `speedOfLight`, `gravitationalConstant` |
| Arithmetic                  | `add`, `subtract`, `multiply`, `divide`, `square`, `cube`, `power`, `factor`, `abs`, `round`, `clamp`, `clz32`, `imul`, `fround`            |
| Numeric mapping             | `lerp`, `inverseLerp`, `mapRange`, `percentChange`, `approxEqual`, `nthRoot`, `cubeRoot`, `cbrt`                                            |
| Trigonometry and logs       | `sin`, `cos`, `tan`, `sec`, `csc`, `cot`, `acos`, `asin`, `atan`, `atan2`, `acosh`, `asinh`, `atanh`, `rad`, `deg`, `exp`, `expm1`, `log`, `log2`, `log10`, `logBase` |
| Number theory               | `gcd`, `lcm`, `isPrime`, `primeFactors`, `divisors`, `totient`                                                                              |
| Combinatorics and sequences | `permutations`, `combinations`, `fibonacci`, `arithmeticTerm`, `arithmeticSum`, `geometricTerm`, `geometricSum`                             |
| Statistics                  | `mean`, `median`, `mode`, `min`, `max`, `range`, `variance`, `standardDeviation`, `percentile`, `weightedMean`, `covariance`, `correlation` |
| Algebra and geometry        | `quadraticRoots`, `hypotenuse`, `distance`, `distance3D`, `midpoint`, `lineEquation`, area and volume helpers                               |
| Finance                     | `simpleInterest`, `compoundAmount`, `continuousCompoundAmount`, `getLocalTax`, `getTotalWithTax`                                            |
| Physics                     | `kineticEnergy`, `momentum`, `massEnergy`, `gravitationalForce`, `escapeVelocity`, `orbitalPeriod`, `timeDilation`                          |
| Matrices                    | `mat_create`, `mat_transpose`, `mat_dot`, `mat_add`, `mat_sub`, `mat_scale`, `mat_sigmoid`, `mat_mse`                                       |
| Complex numbers             | `complexNumber`, `complexAdd`, `complexSubtract`, `complexMultiply`, `complexDivide`, `complexMagnitude`, `complexConjugate`                |

## Behavior and units

- Angles passed to trigonometric functions are radians. Use `rad(degrees)` and `deg(radians)` when converting.
- Finance rates are percentages: pass `5`, not `0.05`, for five percent.
- `variance` and `standardDeviation` use population formulas. Their `sampleVariance` and `sampleStandardDeviation` counterparts divide by `N - 1`.
- `percentile` accepts a value from `0` through `100` and interpolates between sorted observations.
- Physics helpers use SI units.
- Functions that cannot produce a valid result generally print an error and return `0`, `null`, or an empty array depending on the return type. Validate user-controlled inputs before calling them.
- `getLocalTax` uses built-in rates for several cities and may use a model lookup for unknown cities, so it is not a deterministic offline helper for arbitrary locations.

## Development

Validate a small expression while developing:

```bash
npm run eval '
allow "./main.sesi" in as Math
show Math.gcd(84, 30)'
```

Check a script without executing it:

```bash
npm run check examples/02-analyze-scores.sesi
```

Lint a Sesi file:

```bash
npm run lint main.sesi
```

Run an example with local file access enabled if your Sesi environment requires it:

```bash
npm run sesi examples/01-order-summary.sesi
```

## Publishing this library

Because package resolution is Git-based:

1. Publish the source to a public Git repository.
2. Commit `main.sesi` at the repository root so the installed package has a clear entry point.
3. Create a semantic version tag, for example `git tag v1.0.0`.
4. Push the tag to the public remote.
5. Give consumers the pinned command: `sesi install Misterscan/math#v1.0.0`.

## License

MIT
