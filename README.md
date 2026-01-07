# BeatRoot Package

A Mathematica package for combining and simplifying square roots and fractional powers in mathematical expressions with rigorous sign handling.

## Features

- **Fractional Power Combination**: Combines any fractional powers `a^(n/2)` into simplified square root expressions
- **Sign-Aware Mathematics**: Handles positive, negative, and complex bases correctly
- **Assumption Checking**: Optional rigorous mode with mathematical assumption validation
- **Warning System**: Alerts when signs are unknown and transformations may be invalid
- **Flexible Modes**: Syntactic (fast) or rigorous (mathematically correct) transformation

## Installation

### Automatic Installation (Recommended)

1. Download or clone the BeatRoot folder
2. Open Terminal and navigate to the BeatRoot directory
3. Run the installation script:

```bash
# For user installation (recommended)
./install.sh

# For system-wide installation (requires admin privileges)
./install.sh --system

# For help
./install.sh --help
```

4. After installation, load the package in Mathematica:

```mathematica
<<BeatRoot`
```

### Manual Installation

If you prefer manual installation:

1. Copy the BeatRoot folder to your Mathematica Applications directory:
   - **macOS**: `~/Library/Mathematica/Applications/`
   - **Linux**: `~/.Mathematica/Applications/`
   - **Windows**: `%USERPROFILE%\AppData\Roaming\Mathematica\Applications\`

2. Load the package in Mathematica:

```mathematica
<<BeatRoot`
```

### Uninstallation

To remove BeatRoot:

```bash
# Interactive uninstall
./uninstall.sh

# Force remove all installations
./uninstall.sh --force

# Clean up old backup directories
./uninstall.sh --cleanup
```

## Usage

### Basic Square Root Combination

```mathematica
(* Basic square root combination (assumes positive variables) *)
CombineSqrt[Sqrt[a]*Sqrt[b]]
(* Output: Sqrt[a*b] *)

(* Division of square roots *)
CombineSqrt[Sqrt[a]/Sqrt[b]]
(* Output: Sqrt[a/b] *)
```

### General Fractional Powers

```mathematica
(* Fractional powers a^(n/2) *)
CombineSqrt[a^(3/2) * b^(1/2)]
(* Output: Sqrt[a^3 * b] *)

CombineSqrt[a^(5/2) * b^(-1/2) * c^(3/2)]
(* Output: Sqrt[a^5 * c^3 / b] *)

(* Negative fractional powers (common in physics) *)
CombineSqrt[ups2^(-3/2) * stigma^(1/2)]
(* Output: Sqrt[stigma / ups2^3] *)
```

### Rigorous Mode with Assumptions

```mathematica
(* Mathematically rigorous with assumptions *)
CombineSqrt[Sqrt[a]*Sqrt[b], a > 0 && b > 0]
(* Output: Sqrt[a*b] *)

CombineSqrt[Sqrt[a]*Sqrt[b], a < 0 && b < 0]
(* Output: -Sqrt[a*b] *)

(* Complex fractional power example *)
CombineSqrt[a^(3/2)*b^(1/2), a > 0 && b > 0]
(* Output: Sqrt[a^3 * b] *)

(* Insufficient assumptions - remains unchanged *)
CombineSqrt[Sqrt[x]*Sqrt[y], x > 0]
(* Output: Sqrt[x]*Sqrt[y] (unchanged because y's sign unknown) *)
(* Also issues warning about unknown signs *)
```

### Physics Applications

```mathematica
(* Simplify complex expressions from field equations *)
expr = rho^(-1/2) * H^(3/2) * phi^(1/2);
CombineSqrt[expr, rho > 0 && H > 0 && phi > 0]
(* Output: Sqrt[H^3 * phi / rho] *)

(* Hubble parameter expressions *)
expr = a^(-3/2) * rho^(1/2);
CombineSqrt[expr]
(* Output: Sqrt[rho / a^3] *)
```

## Mathematical Notes

### Square Root Combination Rules

The `CombineSqrt` function implements the mathematical identity `√a × √b = √(ab)`, which is **not always true** for complex numbers or negative values.

**Mathematical Background:**
- `√a × √b = √(ab)` when at least one of `a, b ≥ 0`
- `√a × √b = -√(ab)` when both `a, b < 0`

**Examples:**
- `√4 × √9 = 2 × 3 = 6 = √36` ✓
- `√(-4) × √(-9) = (2i) × (3i) = -6 ≠ √36 = 6` ✗

### Usage Modes

1. **Syntactic Mode**: `CombineSqrt[expr]`
   - Assumes all variables are positive
   - Fast, purely algebraic transformation
   - Use for cosmetic simplification where signs are known to be positive

2. **Rigorous Mode**: `CombineSqrt[expr, assumptions]`
   - Uses mathematical assumptions for correct sign handling
   - Validates that all signs are known before transformation
   - Issues warnings when assumptions are insufficient
   - Use for mathematical correctness in published work

### Fractional Power Handling

BeatRoot handles any fractional power of the form `a^(n/2)` where `n` is an integer:
- `a^(1/2)` = `Sqrt[a]`
- `a^(3/2)` = `a * Sqrt[a]`
- `a^(-1/2)` = `1/Sqrt[a]`
- `a^(-3/2)` = `1/(a * Sqrt[a])`

Multiple terms are combined under a single square root:
- `a^(3/2) * b^(1/2)` → `Sqrt[a^3 * b]`
- `a^(-3/2) * b^(5/2)` → `Sqrt[b^5 / a^3]`

## Requirements

- Mathematica (tested on version 12+)

## Integration with WolfPy

BeatRoot pairs well with the WolfPy package for Python conversion:

```mathematica
<<BeatRoot`
<<WolfPy`

(* Simplify then convert to Python *)
expr = a^(3/2) * Sqrt[b];
simplified = CombineSqrt[expr];
ToPythonString[simplified]
(* Output: "(a**3 * b)**(1/2)" *)
```

## Limitations

- Only handles fractional powers with denominator 2 (i.e., `a^(n/2)`)
- Does not simplify cube roots or other roots
- Rigorous mode requires explicit assumptions for all variables
- Complex nested structures may need manual adjustment

## Contributing

Feel free to extend the functionality to handle other fractional powers or add additional simplification rules.

## License

This package is provided as-is for academic and research use.
