# Scala Practice

A set of independent Scala programming exercises for practicing basic syntax, conditionals, immutable collections, string manipulation and functional composition.

## Exercise groups

| Files | Topic |
| --- | --- |
| `hello.scala`, `sum.scala`, `largest.scala`, `absDiff.scala` | Basic functions and arithmetic |
| `check30.scala`, `nearest100.scala`, `range*.scala` | Conditional and numeric-range problems |
| `convertUpper.scala`, `frntBackStr.scala`, `charRepeat.scala`, `removeChar.scala` | String and character operations |
| `createList.scala` | Collection examples |
| `Lab Eval/q1.scala`, `Lab Eval/q2.scala` | Composable function pipeline and inventory exercise |

## Usage

Install a JDK and Scala. The exercises have their own entry points and can be run one at a time, for example with Scala CLI:

```bash
scala run hello.scala
scala run "Lab Eval/q1.scala"
```

With a classic Scala installation, compile and run an individual object, e.g. `scalac hello.scala` followed by `scala HelloWorld`. Some examples use interactive or hardcoded inputs; read the relevant source before running.

No shared application build or automated test suite is provided. The examples are educational rather than a packaged library.
