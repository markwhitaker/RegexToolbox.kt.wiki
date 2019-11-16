## Contents

 - [Overview](#overview)
 - [Attaching a logger](#attaching-a-logger)
 - [Example](#example)
 - [Specifying a custom prefix](#specifying-a-custom-prefix)

## Overview

If you'd like to take a peep under the hood and see how your regex is being built, step by step, you can attach a logger to `RegexBuilder`.

## Attaching a logger

`RegexBuilder` is completely logger-agnostic: it doesn't log to any particular logging output or framework, it just allows you to attach a logger of your choice.

There are two ways to do this:

1. `addLogger(logger: Logger)`: provide your own implementation of the `RegexBuilder.Logger` interface
2. `addLogger(logFunction: (s: String) -> Unit)`: pass a lambda that takes a `String` parameter

Whichever you use, just call `addLogger()` at the top of your `RegexBuilder` pipeline to get log output as shown below.

## Example

Using the lambda version of `addLogger()` like this:

```kotlin
val regex = RegexBuilder()
    .addLogger {
        println(it)
    }
    .wordBoundary()
    .text("Regex")
    .anyOf("Builder", "Toolbox")
    .wordBoundary()
    .buildRegex()
```

or this:

```kotlin
val regex = regex {
    addLogger {
        println(it)
    }
    wordBoundary()
    text("Regex")
    anyOf("Builder", "Toolbox")
    wordBoundary()
}
```

will output this to your console:

```text
RegexBuilder: wordBoundary(): \b
RegexBuilder: text("Regex"): Regex
RegexBuilder: anyOf("Builder", "Toolbox"): (?:Builder|Toolbox)
RegexBuilder: wordBoundary(): \b
RegexBuilder: buildRegex(): \bRegex(?:Builder|Toolbox)\b
```

**Note:** logging only starts at the point where you call `addLogger()`, so you'll probably want to call it right after the constructor, or as the first call inside `regex { }`.

## Specifying a custom prefix

If you'd prefer a different prefix instead of `RegexBuilder` you can specify that as an extra argument to either version of `addLogger()`:

```kotlin
val regex = RegexBuilder()
    .addLogger("My sample regex") {
        println(it)
    }
    .wordBoundary()
    .text("Regex")
    .anyOf("Builder", "Toolbox")
    .wordBoundary()
    .buildRegex()
```

or this:

```kotlin
val regex = regex {
    addLogger("My sample regex") {
        println(it)
    }
    wordBoundary()
    text("Regex")
    anyOf("Builder", "Toolbox")
    wordBoundary()
}
```

will output this:

```text
My sample regex: wordBoundary(): \b
My sample regex: text("Regex"): Regex
My sample regex: anyOf("Builder", "Toolbox"): (?:Builder|Toolbox)
My sample regex: wordBoundary(): \b
My sample regex: buildRegex(): \bRegex(?:Builder|Toolbox)\b
```