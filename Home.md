Welcome to the Yale wiki!

Yale is yet another expression parser and evaluator library for .Net

Like other expression frameworks Yale evaluates string expressions like `sqrt(a^2 + b^2)` and  `name() = "Maria"` at runtime. Expressions that relies on other expressions are supported. In Yale these expressions are compiled to [Common Intermediate Language](https://en.wikipedia.org/wiki/Common_Intermediate_Language). This results in a blazing fast performance after the expressions are compiled. The primary design objective of Yale is to make it as intuitive and easy to use as possible.
Yale is based on [Flee](https://github.com/mparlak/Flee) with the intent to modernize and simplify the source code and usage of the library. Yale uses the same grammar and compiler; however, the functionality does not match.
If you have worked with Flee you can look at [Differences between Flee and Yale](flee) to see what is the difference.

## What is the state of Yale?
Yale is in alpha and breaking changes should be expected. However most of the current work is focused on stabilization and bugfixes. It should be safe for small applications and demos. Any bugs reported will be prioritized and feedback would be appreciated.

## When would I use Yale?
The use cases for Yale is very wide, but not obvious when one has never used a tool like this. The library is suited for everything from states in boot frameworks to applications that need advances rules with a high level of dependencies that can be change at run-time.

[Examples](examples)

[MIT License](../blob/master/LICENSE)

