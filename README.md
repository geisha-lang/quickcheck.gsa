# quickcheck.gsa

Pure-Geisha property-based testing and automatic shrinking library for `native`, `wasm32`, `js`, and `ios`.

## Highlights

- **Composable `Gen a` generators**: Deterministic SplitMix64-backed PRNG (`std.rand.Rng`) with `Functor`, `Applicative`, and `Monad` instances (`<$>`, `<*>`, `>>=`, `pure`), plus `genMap`, `genBind`, `genChooseInt`, `genChooseInt64`, `genOneOf`, `genElements`, `genFrequency`, `genList`, `genNonEmptyList`, `genOption`, `genResult`, `genString`, `genStringOf`, `genSized`, `genResize`, `genScale`, and `genSuchThat`.
- **Open `Arbitrary`, `Shrink`, and `Show` Concepts**: Out-of-the-box instances for `Int`, `Int64`, `Bool`, `Char`, `String`, `List a`, `Option a`, `Result a e`, 2-tuples `(a, b)`, and 3-tuples `(a, b, c)`.
- **Automatic minimal shrinking**: Binary-halving integer shrinking, chunk-removal + element shrinking for `List` and `String`, and strictly well-founded `Char` simplification automatically reduce counterexamples to minimal failing inputs.
- **Deterministic reproduction & clear reports**: `quickCheck` / `quickCheckWith` / `assertQuickCheck` report the reproduction `seed`, test count, shrink count, original counterexample, and minimal counterexample.

## Installation

Add `quickcheck` to your `geisha.toml`:

```toml
[deps]
quickcheck = { git = "github.com/geisha-lang/quickcheck.gsa", version = "0.1.0" }
```

## Quick Example

```geisha
use quickcheck.{
    show, forAll, quickCheck, quickCheckWith, assertQuickCheck,
    defaultConfig, withNumTests, withMaxSize, withSeed,
    formatCheckResult
}
use std.list.{listLen, listRev}

def main(): Void = {
    // Assert a passing property (exits non-zero with shrunk counterexample on failure)
    assertQuickCheck(
        "list_rev_involution",
        forAll((xs: List Int) -> show(listRev(listRev(xs))) == show(xs))
    );

    // Inspect a failing property with custom seed and shrink report
    let cfg = withSeed(withMaxSize(withNumTests(defaultConfig(), 200), 50), intToI64(42));
    let res = quickCheckWith(cfg, forAll((xs: List Int) -> listLen(xs) < 2));
    printLn(formatCheckResult("list_len_lt_2", res))
    // *** Failed! list_len_lt_2 (after 3 tests and 4 shrinks, seed=42):
    //   reason:    property falsified
    //   minimal:   [0, 0]
    //   original:  [14, -7, 3]
    //   reproduce: quickCheckWith(withSeed(defaultConfig(), 42), prop)
}
```

## Core API

| Category | Symbols |
| --- | --- |
| Generators | `Gen`, `runGen`, `genSample`, `genSamples`, `genPure`, `genMap`, `genAp`, `genBind`, `genZip`, `genZip3`, `genSized`, `genResize`, `genScale`, `genChooseInt`, `genChooseInt64`, `genBool`, `genChar`, `genAsciiAlpha`, `genAsciiAlphaNum`, `genAsciiPrintable`, `genOneOf`, `genElements`, `genFrequency`, `genSuchThat`, `genListOfLen`, `genList`, `genNonEmptyList`, `genOption`, `genResult`, `genString`, `genStringOf` |
| Concepts | `Show` (`show`), `Arbitrary` (`arbitrary`), `Shrink` (`shrink`) |
| Properties | `Property`, `PropOutcome`, `propBool`, `propExpect`, `propImply`, `propEq`, `forAll`, `forAllOutcome`, `forAllGen`, `forAllGenOutcome`, `forAllNoShrink` |
| Runner & Config | `CheckConfig`, `defaultConfig`, `randomConfig`, `withNumTests`, `withMaxSize`, `withSeed`, `withMaxShrinks`, `withMaxDiscardRatio`, `formatSeedExpr`, `CheckResult`, `quickCheck`, `quickCheckWith`, `isPassed`, `isFailed`, `formatCheckResult`, `assertQuickCheck`, `assertQuickCheckWith` |

## Development

```sh
geisha check
geisha doc quickcheck
geisha test
```
