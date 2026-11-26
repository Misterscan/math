# Sesi Math API

Public API reference for the 218 symbols exported by [`main.sesi`](main.sesi).

## Importing

Import the module as a namespace:

```sesi
allow "math" in as Math

let result = Math.power(2, 8)
```

Import selected symbols:

```sesi
allow "math" in with {power, square_root, pi}

let result = power(2, 8)
```

## Constants and conversion

| Export                  | Type or signature         | Description                                    |
| ----------------------- | ------------------------- | ---------------------------------------------- |
| `INFINITY`              | `number`                  | Positive infinity.                             |
| `negInfinity`           | `number`                  | Negative infinity.                             |
| `NaN`                   | `number`                  | Not-a-number value.                            |
| `pi`                    | `number`                  | Pi, approximately `3.14159`.                   |
| `e`                     | `number`                  | Euler's number, approximately `2.71828`.       |
| `tau`                   | `number`                  | One full turn in radians: `2 * pi`.            |
| `phi`                   | `number`                  | Golden ratio.                                  |
| `sqrt2`                 | `number`                  | Square root of two.                            |
| `sqrt1_2`               | `number`                  | Square root of one half.                       |
| `ln2`                   | `number`                  | Natural logarithm of two.                      |
| `ln10`                  | `number`                  | Natural logarithm of ten.                      |
| `log2e`                 | `number`                  | Base-2 logarithm of Euler's number.            |
| `log10e`                | `number`                  | Base-10 logarithm of Euler's number.           |
| `epsilon`               | `number`                  | Default comparison scale: `0.000000000001`.    |
| `speedOfLight`          | `number`                  | Speed of light in vacuum in metres per second. |
| `gravitationalConstant` | `number`                  | Gravitational constant in `m³ kg⁻¹ s⁻²`.       |
| `n`                     | `n(value: any) -> number` | Converts a value with Sesi's `num` conversion. |

## Numeric predicates

| Export         | Signature                          | Description                                                                       |
| -------------- | ---------------------------------- | --------------------------------------------------------------------------------- |
| `isNaN`        | `isNaN(value: any) -> bool`        | Tests whether a value represents an invalid number; `null` is treated as invalid. |
| `isInteger`    | `isInteger(value: any) -> bool`    | Tests whether a value has no fractional component.                                |
| `isFloat`      | `isFloat(value: any) -> bool`      | Tests whether a value has a fractional component.                                 |
| `isNumber`     | `isNumber(value: any) -> bool`     | Tests whether the input is a number.                                              |
| `isPositive`   | `isPositive(value: any) -> bool`   | Tests whether the input is a number greater than zero.                            |
| `isNegative`   | `isNegative(value: any) -> bool`   | Tests whether the input is a number less than zero.                               |
| `isRational`   | `isRational(value: any) -> bool`   | Tests whether the input is a finite number.                                       |
| `isIrrational` | `isIrrational(value: any) -> bool` | Returns the inverse of `isRational`.                                              |
| `isEven`       | `isEven(value: any) -> bool`       | Tests whether the input is an even integer.                                       |
| `isOdd`        | `isOdd(value: any) -> bool`        | Tests whether the input is an odd integer.                                        |

## Arithmetic

| Export           | Signature                                 | Description                                                               |
| ---------------- | ----------------------------------------- | ------------------------------------------------------------------------- |
| `ceil`           | `ceil(value: any) -> number`              | Rounds upward to the nearest integer.                                     |
| `floor`          | `floor(value: any) -> number`             | Rounds downward to the nearest integer.                                   |
| `add`            | `add(a: any, b: any) -> number`           | Adds two numeric values.                                                  |
| `subtract`       | `subtract(a: any, b: any) -> number`      | Subtracts `b` from `a`.                                                   |
| `multiply`       | `multiply(a: any, b: any) -> number`      | Multiplies two numeric values.                                            |
| `divide`         | `divide(a: any, b: any) -> number`        | Divides `a` by `b`; prints an error and returns `0` when `b` is zero.     |
| `square`         | `square(a: any) -> number`                | Returns `a²`.                                                             |
| `cube`           | `cube(a: any) -> number`                  | Returns `a³`.                                                             |
| `square_root`    | `square_root(a: any) -> number`           | Returns the square root; negative inputs print an error and return `0`.   |
| `power`          | `power(a: any, b: any) -> number`         | Raises `a` to power `b`.                                                  |
| `exponent`       | `exponent(base: any, exp: any) -> number` | Alias-style exponentiation helper equivalent to `power`.                  |
| `factor`         | `factor(n_val: any) -> number`            | Returns the factorial; negative inputs print an error and return `0`.     |
| `exp`            | `exp(value: any) -> number`               | Returns `e` raised to `value`.                                            |
| `expm1`          | `expm1(value: any) -> number`             | Returns `e` raised to `value`, minus one, accurately for small values.    |
| `abs`            | `abs(value: any) -> number`               | Returns the absolute value.                                               |
| `mod`            | `mod(a: any, b: any) -> number`           | Returns the remainder of `a / b`; zero divisor returns `0` with an error. |
| `round`          | `round(value: any) -> number`             | Rounds to the nearest integer, with halves away from zero.                |
| `sign`           | `sign(value: any) -> number`              | Returns `-1`, `0`, or `1` according to the value's sign.                  |
| `trunc`          | `trunc(value: any) -> number`             | Removes the fractional component by rounding toward zero.                 |
| `fractionalPart` | `fractionalPart(value: any) -> number`    | Returns the signed fractional component.                                  |
| `clz32`          | `clz32(value: any) -> number`             | Counts leading zero bits in the value's 32-bit representation.            |
| `imul`           | `imul(a: any, b: any) -> number`          | Multiplies two values using 32-bit integer arithmetic.                    |
| `fround`         | `fround(value: any) -> number`            | Rounds to the nearest 32-bit single-precision float.                      |

## Numeric mapping and comparison

| Export          | Signature                                                                          | Description                                                                                     |
| --------------- | ---------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `clamp`         | `clamp(value: any, min_val: any, max_val: any) -> number`                          | Restricts a value to the inclusive minimum and maximum.                                         |
| `approxEqual`   | `approxEqual(a: any, b: any, tolerance: any) -> bool`                              | Tests absolute difference against a tolerance.                                                  |
| `lerp`          | `lerp(start: any, end: any, t: any) -> number`                                     | Linearly interpolates from `start` to `end`.                                                    |
| `inverseLerp`   | `inverseLerp(start: any, end: any, value: any) -> number`                          | Finds the interpolation parameter for `value`; a zero-width interval returns `0` with an error. |
| `mapRange`      | `mapRange(value: any, inMin: any, inMax: any, outMin: any, outMax: any) -> number` | Maps a value from one numeric interval to another.                                              |
| `percentChange` | `percentChange(oldValue: any, newValue: any) -> number`                            | Returns percentage change; a zero baseline returns `0` with an error.                           |
| `nthRoot`       | `nthRoot(value: any, degree: any) -> number`                                       | Returns a real nth root; invalid roots print an error and return `0`.                           |
| `cubeRoot`      | `cubeRoot(value: any) -> number`                                                   | Returns the real cube root.                                                                     |
| `cbrt`          | `cbrt(value: any) -> number`                                                       | Returns the cube root using the native math implementation.                                     |
| `hash`          | `hash(value: any) -> number`                                                       | Returns a hash code for the given value.                                           |

## Trigonometry and logarithms

Angles are expressed in radians unless converted with `rad` or `deg`.

| Export    | Signature                                  | Description                                                                          |
| --------- | ------------------------------------------ | ------------------------------------------------------------------------------------ |
| `cos`     | `cos(angle: any) -> number`                | Returns the cosine.                                                                  |
| `sin`     | `sin(angle: any) -> number`                | Returns the sine.                                                                    |
| `tan`     | `tan(angle: any) -> number`                | Returns the tangent.                                                                 |
| `deg`     | `deg(radians: any) -> number`              | Converts radians to degrees.                                                         |
| `rad`     | `rad(degrees: any) -> number`              | Converts degrees to radians.                                                         |
| `log`     | `log(value: any) -> number`                | Returns the natural logarithm; non-positive input returns `0` with an error.         |
| `sec`     | `sec(angle: any) -> number`                | Returns the secant; undefined points return `0` with an error.                       |
| `csc`     | `csc(angle: any) -> number`                | Returns the cosecant; undefined points return `0` with an error.                     |
| `cot`     | `cot(angle: any) -> number`                | Returns the cotangent; undefined points return `0` with an error.                    |
| `acos`    | `acos(value: any) -> number`               | Returns the arccosine in radians.                                                    |
| `asin`    | `asin(value: any) -> number`               | Returns the arcsine in radians.                                                      |
| `atan`    | `atan(value: any) -> number`               | Returns the arctangent in radians.                                                   |
| `atan2`   | `atan2(y: any, x: any) -> number`          | Returns the quadrant-aware arctangent of `y / x` in radians.                         |
| `acosh`   | `acosh(value: any) -> number`              | Returns the inverse hyperbolic cosine.                                               |
| `asinh`   | `asinh(value: any) -> number`              | Returns the inverse hyperbolic sine.                                                 |
| `atanh`   | `atanh(value: any) -> number`              | Returns the inverse hyperbolic tangent.                                              |
| `sinh`    | `sinh(value: any) -> number`               | Returns the hyperbolic sine.                                                         |
| `cosh`    | `cosh(value: any) -> number`               | Returns the hyperbolic cosine.                                                       |
| `tanh`    | `tanh(value: any) -> number`               | Returns the hyperbolic tangent.                                                      |
| `logBase` | `logBase(value: any, base: any) -> number` | Returns a logarithm in the requested base; invalid domains return `0` with an error. |
| `log2`    | `log2(value: any) -> number`               | Returns the base-2 logarithm.                                                        |
| `log10`   | `log10(value: any) -> number`              | Returns the base-10 logarithm.                                                       |

## Aggregation and statistics

Population functions divide by `N`; sample functions divide by `N - 1`.

| Export                    | Signature                                               | Description                                                                         |
| ------------------------- | ------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `accumulate`              | `accumulate(arr: array) -> number`                      | Adds every array element.                                                           |
| `product`                 | `product(arr: array) -> number`                         | Multiplies every array element.                                                     |
| `mean`                    | `mean(arr: array) -> number`                            | Returns the arithmetic mean; an empty array returns `0` with an error.              |
| `median`                  | `median(arr: array) -> number`                          | Returns the middle value or pair average; an empty array returns `0` with an error. |
| `mode`                    | `mode(arr: array) -> number`                            | Returns the most frequent value; an empty array returns `0` with an error.          |
| `min`                     | `min(arr: array) -> number`                             | Returns the smallest value; an empty array returns `0` with an error.               |
| `max`                     | `max(arr: array) -> number`                             | Returns the largest value; an empty array returns `0` with an error.                |
| `range`                   | `range(arr: array) -> number`                           | Returns `max(arr) - min(arr)`; an empty array returns `0` with an error.            |
| `variance`                | `variance(arr: array) -> number`                        | Returns population variance.                                                        |
| `sampleVariance`          | `sampleVariance(arr: array) -> number`                  | Returns sample variance; requires at least two values.                              |
| `standardDeviation`       | `standardDeviation(arr: array) -> number`               | Returns population standard deviation.                                              |
| `sampleStandardDeviation` | `sampleStandardDeviation(arr: array) -> number`         | Returns sample standard deviation.                                                  |
| `percentile`              | `percentile(arr: array, percent: any) -> number`        | Returns a linearly interpolated percentile from `0` through `100`.                  |
| `weightedMean`            | `weightedMean(values: array, weights: array) -> number` | Returns a weighted arithmetic mean for equal-length arrays.                         |
| `covariance`              | `covariance(a: array, b: array) -> number`              | Returns population covariance for equal-length arrays.                              |
| `correlation`             | `correlation(a: array, b: array) -> number`             | Returns the Pearson correlation coefficient.                                        |

## Number theory and combinatorics

| Export         | Signature                                           | Description                                                                              |
| -------------- | --------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `gcd`          | `gcd(a: any, b: any) -> number`                     | Returns the greatest common divisor using the Euclidean algorithm.                       |
| `lcm`          | `lcm(a: any, b: any) -> number`                     | Returns the least common multiple; either input being zero produces zero.                |
| `isPrime`      | `isPrime(value: any) -> bool`                       | Tests whether a value is a prime integer.                                                |
| `primeFactors` | `primeFactors(value: any) -> array`                 | Returns prime factors with repetitions.                                                  |
| `divisors`     | `divisors(value: any) -> array`                     | Returns positive divisors in ascending order; zero returns an empty array with an error. |
| `totient`      | `totient(value: any) -> number`                     | Returns Euler's totient: the count of positive integers up to `n` coprime with `n`.      |
| `permutations` | `permutations(total: any, selected: any) -> number` | Counts ordered selections without replacement.                                           |
| `combinations` | `combinations(total: any, selected: any) -> number` | Counts unordered selections without replacement.                                         |

## Sequences and series

| Export           | Signature                                                           | Description                                             |
| ---------------- | ------------------------------------------------------------------- | ------------------------------------------------------- |
| `fibonacci`      | `fibonacci(index: any) -> number`                                   | Returns the zero-indexed Fibonacci value.               |
| `arithmeticTerm` | `arithmeticTerm(first: any, difference: any, index: any) -> number` | Returns a one-indexed arithmetic-sequence term.         |
| `arithmeticSum`  | `arithmeticSum(first: any, difference: any, terms: any) -> number`  | Sums the requested number of arithmetic-sequence terms. |
| `geometricTerm`  | `geometricTerm(first: any, ratio: any, index: any) -> number`       | Returns a one-indexed geometric-sequence term.          |
| `geometricSum`   | `geometricSum(first: any, ratio: any, terms: any) -> number`        | Sums the requested number of geometric-sequence terms.  |

## Algebra and solid geometry

| Export                   | Signature                                                                    | Description                                                                                 |
| ------------------------ | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `discriminant`           | `discriminant(a: any, b: any, c: any) -> number`                             | Returns `b² - 4ac`.                                                                         |
| `quadraticRoots`         | `quadraticRoots(a: any, b: any, c: any) -> array`                            | Returns the real solutions to `ax² + bx + c = 0`; no real solutions produce an empty array. |
| `hypotenuse`             | `hypotenuse(a: any, b: any) -> number`                                       | Returns a right triangle's hypotenuse.                                                      |
| `distance3D`             | `distance3D(x1: any, y1: any, z1: any, x2: any, y2: any, z2: any) -> number` | Returns Euclidean distance between two 3D points.                                           |
| `circleCircumference`    | `circleCircumference(radius: any) -> number`                                 | Returns a circle's circumference.                                                           |
| `sphereSurfaceArea`      | `sphereSurfaceArea(radius: any) -> number`                                   | Returns a sphere's surface area.                                                            |
| `sphereVolume`           | `sphereVolume(radius: any) -> number`                                        | Returns a sphere's volume.                                                                  |
| `cylinderVolume`         | `cylinderVolume(radius: any, height: any) -> number`                         | Returns a cylinder's volume.                                                                |
| `coneVolume`             | `coneVolume(radius: any, height: any) -> number`                             | Returns a cone's volume.                                                                    |
| `rectangularPrismVolume` | `rectangularPrismVolume(length: any, width: any, height: any) -> number`     | Returns a rectangular prism's volume.                                                       |

## Analytic and plane geometry

`sectorArea` accepts its angle in degrees.

| Export               | Signature                                                      | Description                                                              |
| -------------------- | -------------------------------------------------------------- | ------------------------------------------------------------------------ |
| `slope`              | `slope(x1: any, y1: any, x2: any, y2: any) -> any`             | Returns a line's slope; a vertical line returns `null` with an error.    |
| `yIntercept`         | `yIntercept(slope: any, x: any, y: any) -> number`             | Returns the y-intercept from a slope and point.                          |
| `distance`           | `distance(x1: any, y1: any, x2: any, y2: any) -> number`       | Returns Euclidean distance between two 2D points.                        |
| `midpoint`           | `midpoint(x1: any, y1: any, x2: any, y2: any) -> array`        | Returns `[x, y]` for the midpoint of two points.                         |
| `lineEquation`       | `lineEquation(x1: any, y1: any, x2: any, y2: any) -> object`   | Returns `{"slope": m, "yIntercept": b}` for the line through two points. |
| `triangleArea`       | `triangleArea(base: any, height: any) -> number`               | Returns a triangle's area.                                               |
| `rectangleArea`      | `rectangleArea(width: any, height: any) -> number`             | Returns a rectangle's area.                                              |
| `parallelogramArea`  | `parallelogramArea(base: any, height: any) -> number`          | Returns a parallelogram's area.                                          |
| `circleArea`         | `circleArea(radius: any) -> number`                            | Returns a circle's area.                                                 |
| `squareArea`         | `squareArea(side: any) -> number`                              | Returns a square's area.                                                 |
| `trapezoidArea`      | `trapezoidArea(base1: any, base2: any, height: any) -> number` | Returns a trapezoid's area.                                              |
| `regularPolygonArea` | `regularPolygonArea(sides: any, sideLength: any) -> number`    | Returns the area of a regular polygon.                                   |
| `ellipseArea`        | `ellipseArea(a: any, b: any) -> number`                        | Returns an ellipse's area from its semi-axes.                            |
| `sectorArea`         | `sectorArea(radius: any, angle: any) -> number`                | Returns a circular sector's area from a degree angle.                    |
| `rhombusArea`        | `rhombusArea(diagonal1: any, diagonal2: any) -> number`        | Returns a rhombus's area from its diagonals.                             |
| `kiteArea`           | `kiteArea(diagonal1: any, diagonal2: any) -> number`           | Returns a kite's area from its diagonals.                                |
| `hexagonArea`        | `hexagonArea(side: any) -> number`                             | Returns a regular hexagon's area.                                        |
| `octagonArea`        | `octagonArea(side: any) -> number`                             | Returns a regular octagon's area.                                        |
| `pentagonArea`       | `pentagonArea(side: any) -> number`                            | Returns a regular pentagon's area.                                       |
| `heptagonArea`       | `heptagonArea(side: any) -> number`                            | Returns a regular heptagon's area.                                       |
| `decagonArea`        | `decagonArea(side: any) -> number`                             | Returns a regular decagon's area.                                        |

## Finance and tax

Interest rates are percentages: pass `5` for five percent.

| Export                     | Signature                                                                                      | Description                                                                                          |
| -------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `simpleInterest`           | `simpleInterest(principal: any, annualRate: any, years: any) -> number`                        | Returns interest earned without compounding.                                                         |
| `compoundAmount`           | `compoundAmount(principal: any, annualRate: any, compoundsPerYear: any, years: any) -> number` | Returns principal plus periodically compounded interest.                                             |
| `continuousCompoundAmount` | `continuousCompoundAmount(principal: any, annualRate: any, years: any) -> number`              | Returns principal plus continuously compounded interest.                                             |
| `getLocalTax`              | `getLocalTax(amount: any, city: string) -> any`                                                | Returns local sales tax. Known cities use built-in rates; unknown cities may trigger a model lookup. |
| `getTotalWithTax`          | `getTotalWithTax(amount: any, city: string) -> number`                                         | Returns the amount plus tax from `getLocalTax`.                                                      |

## Physics and relativity

Physics functions use SI units. Relativistic velocity inputs must remain below `speedOfLight`.

| Export                         | Signature                                                                            | Description                                                                          |
| ------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `kineticEnergy`                | `kineticEnergy(mass: any, velocity: any) -> number`                                  | Returns classical kinetic energy: `mv² / 2`.                                         |
| `momentum`                     | `momentum(mass: any, velocity: any) -> number`                                       | Returns classical linear momentum: `mv`.                                             |
| `massEnergy`                   | `massEnergy(mass: any) -> number`                                                    | Returns mass-energy equivalence: `mc²`.                                              |
| `gravitationalPotentialEnergy` | `gravitationalPotentialEnergy(mass1: any, mass2: any, distanceValue: any) -> number` | Returns gravitational potential energy; zero distance returns `0` with an error.     |
| `relativity`                   | `relativity(mass: any, velocity: any) -> number`                                     | Returns relativistic mass using the Lorentz factor.                                  |
| `gravitationalForce`           | `gravitationalForce(mass1: any, mass2: any, distance: any) -> number`                | Returns Newtonian gravitational force.                                               |
| `escapeVelocity`               | `escapeVelocity(mass: any, radius: any) -> number`                                   | Returns escape velocity for a body.                                                  |
| `orbitalPeriod`                | `orbitalPeriod(mass: any, radius: any) -> number`                                    | Returns the circular orbital period.                                                 |
| `schwarzschildRadius`          | `schwarzschildRadius(mass: any) -> number`                                           | Returns the Schwarzschild radius.                                                    |
| `timeDilation`                 | `timeDilation(properTime: any, velocity: any) -> number`                             | Returns elapsed time scaled by the relativistic velocity factor used by the library. |

## ASCII drawing

These functions print shapes directly and do not declare a return type.

| Export              | Signature                                                     | Description             |
| ------------------- | ------------------------------------------------------------- | ----------------------- |
| `drawSquare`        | `drawSquare(side: any)`                                       | Prints a square.        |
| `drawTriangle`      | `drawTriangle(height: any)`                                   | Prints a triangle.      |
| `drawCircle`        | `drawCircle(radius: any)`                                     | Prints a circle.        |
| `drawRectangle`     | `drawRectangle(width: any, height: any)`                      | Prints a rectangle.     |
| `drawDiamond`       | `drawDiamond(height: any)`                                    | Prints a diamond.       |
| `drawParallelogram` | `drawParallelogram(width: any, height: any)`                  | Prints a parallelogram. |
| `drawTrapezoid`     | `drawTrapezoid(topWidth: any, bottomWidth: any, height: any)` | Prints a trapezoid.     |
| `drawHexagon`       | `drawHexagon(side: any)`                                      | Prints a hexagon.       |
| `drawOctagon`       | `drawOctagon(side: any)`                                      | Prints an octagon.      |
| `drawPentagon`      | `drawPentagon(side: any)`                                     | Prints a pentagon.      |
| `drawHeptagon`      | `drawHeptagon(side: any)`                                     | Prints a heptagon.      |

## Scalar activation and file sizes

| Export        | Signature                        | Description                                                                                                       |
| ------------- | -------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `sigmoid`     | `sigmoid(x: any) -> number`      | Applies the logistic sigmoid function.                                                                            |
| `dsigmoid`    | `dsigmoid(y: any) -> number`     | Returns `y * (1 - y)`, the sigmoid derivative from an activated value.                                            |
| `getBytes`    | `getBytes(value: any) -> string` | Formats a numeric byte count or a text file's character count with a `B` suffix.                                  |
| `getKB`       | `getKB(value: any) -> string`    | Formats a numeric byte count or text file size in kilobyte units with a `KB` suffix.                              |
| `getMB`       | `getMB(value: any) -> string`    | Formats a numeric byte count or text file size in megabyte units with an `MB` suffix.                             |
| `getGB`       | `getGB(value: any) -> string`    | Formats a numeric byte count or text file size in gigabyte units with a `GB` suffix.                              |
| `getTB`       | `getTB(value: any) -> string`    | Formats a numeric byte count or text file size in terabyte units with a `TB` suffix.                              |
| `fileInBytes` | `fileInBytes(file: any) -> any`  | Returns a string containing byte data plus a size label for a path or array; read failures return an empty array. |

## Vectors

Vector operations accept numeric values and numeric strings. Unless stated otherwise, they return new arrays and do not mutate their inputs.

| Export          | Signature                                             | Description                                                        |
| --------------- | ----------------------------------------------------- | ------------------------------------------------------------------ |
| `vec_add`       | `vec_add(a: array, b: array) -> array`                | Adds two equal-length vectors element by element.                  |
| `vec_sub`       | `vec_sub(a: array, b: array) -> array`                | Subtracts `b` from `a` element by element.                         |
| `vec_scale`     | `vec_scale(vector: array, scalar: any) -> array`      | Multiplies every vector component by a scalar.                     |
| `vec_dot`       | `vec_dot(a: array, b: array) -> number`               | Returns the dot product of two equal-length vectors.               |
| `vec_magnitude` | `vec_magnitude(vector: array) -> number`              | Returns a vector's Euclidean magnitude.                            |
| `vec_normalize` | `vec_normalize(vector: array) -> array`               | Returns a unit-length vector; a zero vector returns an empty array.|
| `vec_distance`  | `vec_distance(a: array, b: array) -> number`          | Returns the Euclidean distance between two vectors.                |
| `vec_cross`     | `vec_cross(a: array, b: array) -> array`              | Returns the cross product of two three-dimensional vectors.        |
| `vec_angle`     | `vec_angle(a: array, b: array) -> number`             | Returns the angle between two vectors in radians.                  |
| `vec_project`   | `vec_project(vector: array, onto: array) -> array`    | Projects one vector onto another.                                  |

## Matrices

Matrices are nested row arrays. Operations delegate dimension validation to Sesi's matrix built-ins.

| Export              | Signature                                                      | Description                                                            |
| ------------------- | -------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `mat_create`        | `mat_create(rows: any, cols: any, is_random: bool) -> array`   | Creates a zero matrix or a random matrix with values from `-1` to `1`. |
| `mat_create_scaled` | `mat_create_scaled(rows: any, cols: any, limit: any) -> array` | Creates a random matrix with values from `-limit` to `limit`.          |
| `mat_identity`      | `mat_identity(size: any) -> array`                             | Creates a square identity matrix.                                     |
| `mat_trace`         | `mat_trace(a: array) -> number`                                | Returns the sum of a square matrix's main diagonal.                    |
| `mat_determinant`   | `mat_determinant(a: array) -> number`                          | Returns a square matrix's determinant without mutating the input.      |
| `mat_is_square`     | `mat_is_square(a: array) -> bool`                              | Tests whether a matrix is non-empty and square.                        |
| `mat_diagonal`      | `mat_diagonal(a: array) -> array`                              | Returns a square matrix's main diagonal.                               |
| `mat_minor`         | `mat_minor(a: array, row: any, column: any) -> array`          | Removes one indexed row and column.                                    |
| `mat_cofactor`      | `mat_cofactor(a: array, row: any, column: any) -> number`      | Returns the signed determinant of an indexed minor.                    |
| `mat_adjugate`      | `mat_adjugate(a: array) -> array`                              | Returns the transpose of a matrix's cofactor matrix.                   |
| `mat_inverse`       | `mat_inverse(a: array) -> array`                               | Returns a non-singular square matrix's inverse.                        |
| `mat_power`         | `mat_power(a: array, exponentValue: any) -> array`             | Raises a square matrix to a non-negative integer power.                |
| `mat_frobenius_norm`| `mat_frobenius_norm(a: array) -> number`                       | Returns the square root of the sum of squared matrix elements.         |
| `mat_is_symmetric`  | `mat_is_symmetric(a: array, tolerance: any = 1e-12) -> bool`   | Tests symmetry within an optional absolute tolerance.                  |
| `mat_vector_multiply` | `mat_vector_multiply(a: array, vector: array) -> array`      | Multiplies a matrix by a column vector.                                |
| `mat_transpose`     | `mat_transpose(a: array) -> array`                             | Transposes a matrix.                                                   |
| `mat_dot`           | `mat_dot(a: array, b: array) -> array`                         | Performs matrix multiplication.                                        |
| `mat_add`           | `mat_add(a: array, b: array) -> array`                         | Adds matrices element by element.                                      |
| `mat_sub`           | `mat_sub(a: array, b: array) -> array`                         | Subtracts matrices element by element.                                 |
| `mat_mul_elements`  | `mat_mul_elements(a: array, b: array) -> array`                | Multiplies matrices element by element.                                |
| `mat_scale`         | `mat_scale(a: array, scalar: number) -> array`                 | Multiplies every matrix element by a scalar.                           |
| `mat_sigmoid`       | `mat_sigmoid(a: array) -> array`                               | Applies sigmoid to every matrix element.                               |
| `mat_dsigmoid`      | `mat_dsigmoid(a: array) -> array`                              | Applies the activated-value sigmoid derivative to every element.       |
| `mat_sum_rows`      | `mat_sum_rows(a: array) -> array`                              | Returns the sum of each matrix row.                                    |
| `mat_mse`           | `mat_mse(a: array, b: array) -> number`                        | Returns mean squared error between corresponding elements.             |

## Complex numbers

Complex values use `{"real": number, "imaginary": number}` objects.

| Export             | Signature                                            | Description                                     |
| ------------------ | ---------------------------------------------------- | ----------------------------------------------- |
| `complexNumber`    | `complexNumber(real: any, imaginary: any) -> object` | Creates a complex-number object.                |
| `complexAdd`       | `complexAdd(a: object, b: object) -> object`         | Adds two complex numbers.                       |
| `complexSubtract`  | `complexSubtract(a: object, b: object) -> object`    | Subtracts `b` from `a`.                         |
| `complexMultiply`  | `complexMultiply(a: object, b: object) -> object`    | Multiplies two complex numbers.                 |
| `complexDivide`    | `complexDivide(a: object, b: object) -> object`      | Divides `a` by `b`.                             |
| `complexMagnitude` | `complexMagnitude(a: object) -> number`              | Returns a complex number's magnitude.           |
| `complexConjugate` | `complexConjugate(a: object) -> object`              | Negates a complex number's imaginary component. |

## Tool registration

| Export  | Signature | Description                                                                                                              |
| ------- | --------- | ------------------------------------------------------------------------------------------------------------------------ |
| `tools` | `tools()` | Registers the library's supported functions with Sesi's tool registry and returns a JSON-backed registry summary string. |
