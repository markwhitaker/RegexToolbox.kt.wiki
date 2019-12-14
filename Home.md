## Contents

 - [Overview](#overview)
 - [Regex options](#regex-options)
 - [Features](#features)

## Overview

The core of _RegexToolbox.kt_ is the `regex` builder function and the `RegexBuilder` class. They make it easy to build complicated regular expressions in a way that's far more readable to Kotlin developers. They both do the same thing, just with different syntax: `regex` is a super-Kotliny [type-safe builder](https://kotlinlang.org/docs/reference/type-safe-builders.html), and `RegexBuilder` is an older API that uses the same syntax as [RegexToolbox.Java](https://github.com/markwhitaker/RegexToolbox.Java).

Let's see an example. Say we want to use a regular expression to match people's names in a text file. We'll define a person's name as two words next to each other, both beginning with a capital letter. Here's how we might do it without using RegexToolbox.kt:

```kotlin
val regex = Regex("\\b[A-Z][a-z]+\\s+[A-Z][a-z]+\\b")
```

Or using a raw string:

```kotlin
val regex = Regex("""\w[A-Z][a-z]+\s+[A-Z][a-z]+\w""")
```

That's a pretty simple regular expression, but unless you're familiar with the syntax it can still look confusing and be difficult to read, understand and maintain. Here it is again with `regex`:

```kotlin
val regex = regex {
    wordBoundary()
    uppercaseLetter()
    lowercaseLetter(OneOrMore)
    whitespace(OneOrMore)
    uppercaseLetter()
    lowercaseLetter(OneOrMore)
    wordBoundary()
}
```

Or alternatively, with `RegexBuilder`:

```kotlin
val regex = RegexBuilder()
    .wordBoundary()
    .uppercaseLetter()
    .lowercaseLetter(OneOrMore)
    .whitespace(OneOrMore)
    .uppercaseLetter()
    .lowercaseLetter(OneOrMore)
    .wordBoundary()
    .buildRegex()
```

Some things you'll notice straight off the bat:

 1. There's no regex syntax on display here at all - just simple, clearly-named [building blocks](Elements) such as `lowercaseLetter()`.
 2. Whether we used `regex` or `RegexBuilder.buildRegex()`, both return a standard [`kotlin.text.Regex`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.text/-regex/index.html) object, so you can treat it just the same as an object built with the regular syntax. (There's also `pattern` and  `RegexBuilder.buildPattern()` for legacy cases where you need to build a [`java.util.regex.Pattern`](https://docs.oracle.com/javase/7/docs/api/java/util/regex/Pattern.html).)
 3. Matching an element conditionally or repeatedly is done by passing in a `RegexQuantifier`: more about those in [Quantifiers](Quantifiers).
 4. The code got longer. That's unavoidable, but a worthwhile trade-off for cleaner, more maintainable code. We're not trying to win a round of [code golf](https://codegolf.stackexchange.com/) here. If you are, then bare regex syntax is definitely the way to go. 😉

## Regex options

Both `regex` and `RegexBuilder.buildRegex()` take an optional, variable array of `RegexOptions` as a parameter. Supported values are:

|Value|Description|
|:---|:---|
|`IGNORE_CASE`|Makes the regex case-insensitive. Note that this causes element methods like `uppercaseLetter()` to lose their case sensitivity.|
|`MULTILINE`|Causes `startOfString()` and `endOfString()` to also match line breaks within a multi-line string.|

You use them like this:

```kotlin
val regex = regex(IGNORE_CASE, MULTILINE) {
    letter()
    digit()
}
```

or

```kotlin
val regex = RegexBuilder()
    .text()
    .digit()
    .buildRegex(IGNORE_CASE, MULTILINE)
```

## Features

`RegexBuilder` supports the most commonly used features of regular expressions. Some advanced features that are rarely used are omitted for the sake of simplicity, but they may be added in future if there's enough demand. (Or of course you can fork this repo and add all you like. 😃)

The current features of `RegexBuilder` are described in the following pages:

 - [Elements](Elements). These are the building blocks that we make regexes from: things like letters, numbers, whitespace and so on.
 - [Quantifiers](Quantifiers). These are used to match multiple occurrences of an element in a regex.
 - [Groups](Groups). These are used either a) to bunch together a set of elements so you can apply quantifiers to the whole lot, or b) to "remember" part of a regex so you can extract it from the match later. Or both of the above.
 - [Logging](Logging). See what's going on under the hood!