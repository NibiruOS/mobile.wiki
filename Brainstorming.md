# Introduction

The objective of this page is discussing ideas for future framework improvements


# Ideas
  * Support key-based internationalization (for example,  using ConstantsWithLookup in GWT).
  * Provide customizable data in user profile (security module).
  * Licensing module (using Nibiru licensing).
  * Module for exposing Nibiru services as Android services in order to reuse them from different applications.
  * Developing IDE tools.
  * Code generation using annotations:
    * Improve REST services, supporting [Retrofit](http://square.github.io/retrofit/) annotations using code generation. Retrofit supports async callbacks, with a behavior pretty similar to GWT.
      * [gwt-jackson](https://github.com/nmorel/gwt-jackson)
      * [resty-gwt](http://resty-gwt.github.io/)
    * JSON serialization.
      * [ig-json-parser](https://github.com/Instagram/ig-json-parser)
    * Layouts?
    * Generic persistence services (like Spring repositories).
    * i18n messages.
    * Resources (images, etc.)
  * Fragment-like functionality (composable presenters).
  * [UWP](https://en.wikipedia.org/wiki/Universal_Windows_Platform) support through either [IKVM](https://www.ikvm.net/) or writing a bytecode to C# transpiler.
  * [TeaVM](http://teavm.org/) module to support other JVM languages (Scala, Kotlin, Groovy, etc).

Any idea/constructive criticism is welcome!

# In-progress ideas
  * Server-client state synchronization. An object tree update protocol. This could be useful async update (for example, for concurrent edit)

# Implemented ideas
  * Adding a [UI](../../ui) abstraction layer (using an [abstract model](../../model) for bindings).
  * Lambda support
    * GWT: 2.8
    * Android: [Retrolambda](https://github.com/orfjackal/retrolambda)