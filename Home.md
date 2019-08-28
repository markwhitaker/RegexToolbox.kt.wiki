## Contents

 - [Overview](#overview)
 - [Building the regex](#building-the-regex)
 - [Features](#features)

## Overview

The core class of _RegexToolbox.kt_ is `RegexBuilder`. `RegexBuilder` makes it easy to build complicated regular expressions in a way that's more readable to Kotlin developers.

For example, say we want to use a regular expression to match people's names in a text file. We'll define a person's name as two words next to each other, both beginning with a capital letter. Here's how we might do it without using `RegexBuilder`:

````kotlin
val regex = Regex("\\w[A-Z][a-z]+\\s+[A-Z][a-z]+\\w")
````

Or using a raw string:

````kotlin
val regex = Regex("""\w[A-Z][a-z]+\s+[A-Z][a-z]+\w""")
````

That's a pretty simple regular expression, but unless you're familiar with the syntax it can still look confusing and be difficult to read, understand and maintain. Here it is again with `RegexBuilder`:

````kotlin
val regex = RegexBuilder()
    .wordBoundary()
    .uppercaseLetter()
    .lowercaseLetter(RegexQuantifier.oneOrMore())
    .whitespace(RegexQuantifier.oneOrMore())
    .uppercaseLetter()
    .lowercaseLetter(RegexQuantifier.oneOrMore())
    .wordBoundary()
    .buildRegex()
````

Some things you'll notice straight off the bat:

 1. There's no regex syntax on display here at all - just simple, clearly-named method calls in a fluent chain.
 2. We defined the regex by adding [building blocks](Elements) such as `lowercaseLetter()`, and finished by calling `buildRegex()`. `buildRegex()` returns a standard [`kotlin.text.Regex`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.text/-regex/index.html) object, so you can treat it just the same as an object built with the regular syntax. (There's also a `buildPattern()` method for legacy cases where you need to build a [`java.util.regex.Pattern`](https://docs.oracle.com/javase/7/docs/api/java/util/regex/Pattern.html).)
 3. Matching an element repeatedly is done by passing in a `RegexQuantifier` object: more about those in [Quantifiers](Quantifiers).
 4. The code got a lot longer. That's unavoidable, but a worthwhile trade-off for cleaner, more maintainable code. We're not trying to win a round of [code golf](https://codegolf.stackexchange.com/) here. If you are, then bare regex syntax is definitely the way to go. 😉

## Building the regex

The last step in building your regex is always calling `buildRegex()`. The building-block methods (`text()`, `digit()`, etc.) all return a `RegexBuilder` object so they can be chained, but `buildRegex()` returns a standard [`kotlin.text.Regex`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.text/-regex/index.html) object. It also resets the `RegexBuilder` object, so if you really want to you can re-use it to build a new regex.

`buildRegex()` takes a variable array of `RegexOptions` as a parameter. The available values are as follows:

|Value|Description|
|:---|:---|
|`IGNORE_CASE`|Makes the regex case-insensitive. Note that this causes element methods like `uppercaseLetter()` to lose their case sensitivity.|
|`MULTILINE`|Causes `startOfString()` and `endOfString()` to also match line breaks within a multi-line string.|

## Features

`RegexBuilder` supports the most commonly used features of regular expressions. Some advanced features that are rarely used are omitted for the sake of simplicity, but they may be added in future if there's enough demand. (Or of course you can fork this repo and add all you like. 😃)

The current features of `RegexBuilder` are described in the following pages:

 - [Elements](Elements). These are the building blocks that we make regexes from: things like letters, numbers, whitespace and so on.
 - [Quantifiers](Quantifiers). These are used to match multiple occurrences of an element in a regex.
 - [Groups](Groups). These are used either a) to bunch together a set of elements so you can apply quantifiers to the whole lot, or b) to "remember" part of a regex so you can extract it from the match later. Or both of the above.
