# Introduction

The objective of this page is discussing ideas for future framework improvements


# Ideas
  * Support key-based internationalization (for example,  using ConstantsWithLookup in GWT).
  * Provide customizable data in user profile (security module).
  * Licensing module (using Oxen Java Commons licensing).
  * Module for exposing Nibiru services as Android services in order to reuse them from different applications.
  * Developing IDE tools.
  * Improve REST services, supporting [Retrofit](http://square.github.io/retrofit/) annotations (this will require writing GWT generators). Retrofit supports async callbacks, with a behavior pretty similar to GWT.
  * Generic persistence services (like Spring repositories). It would require GWT code generation.
  * Fragment-like functionality (composable presenters).

Any idea/constructive criticism is welcome!

# In-progress ideas
  * Adding a UI abstraction layer (using an [abstract model](https://github.com/AAJTechnologies/model) for bindings).
  * Server-client state synchronization. An object tree update protocol. This could be useful async update (for example, for concurrent edit)

# Implemented ideas
  * Lambda support
   * GWT: 2.8
   * Android: [Retrolambda](https://github.com/orfjackal/retrolambda)