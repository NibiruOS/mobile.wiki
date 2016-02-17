# Architecture
This section explains architectural decisions.

## High-level diagram
![](../raw/develop/main/docs/architecture.png)

## Portable development
Nibiru Mobile provides a high degree of portability among differents platforms. It is not focused on developing 100% portable apps. Instead, it aims to make easy cross-platform development reusing most of the components.

Since [Java](http://www.java.com/en) is the base language (see next section), a common API is provided for both, [Android](http://www.android.com), [GWT](http://www.gwtproject.org) and [iOS](http://www.apple.com/es/ios/) platforms. This way, you can develop both, HTML5 applications (using GWT), native Android apps and native iOS apps (using [RoboVM](https://robovm.com/)). Also, [Vaadin](https://vaadin.com) (a pure Java solution) is supported.

## Java platform
[Java](http://www.java.com/en) was chosen because it is currently the most widespread platform within the enterprise applications, in addition to being easily portable to different environments and having many frameworks and libraries.

Most portable development platforms, such as [Apache Cordova](http://incubator.apache.org/cordova) (aka [PhoneGap](http://phonegap.com)) or [Appcelerator](http://www.appcelerator.com) are based on JavaScript.

We believe that this language is not suitable for enterprise development, since it lacks of many features such as packaging, strong typing, etc. Adding [GWT](http://www.gwtproject.org) over PhoneGap can solve these issues.

However, Nibiru Mobile goes one step further, providing a common API not just for accessing hardware, but for many common components.

## IoC pattern
In order to decouple each component from the container and other components,
 the dependencies of each component are injected ([IoC](http://en.wikipedia.org/wiki/Inversion_of_Control) pattern).

[JSR330](http://www.jcp.org/en/jsr/detail?id=330), a Java standard for dependency injection, is used for configuring components in a framework-agnostic way.

At each platform, specific frameworks such as [Guice](https://github.com/google/guice), [RoboGuice](https://github.com/roboguice/roboguice) or [GIN](http://code.google.com/p/google-gin) are used in order to implement this pattern.

## MVP pattern
The model used for the presentation layer is the MVP pattern, under its [passive view](http://martinfowler.com/eaaDev/PassiveScreen.html) variant. This allows the presenters to be decoupled from each other by an event  bus and also to be decoupled from view implementation. Google also makes a good description of this [pattern](http://code.google.com/intl/es-419/webtoolkit/articles/mvp-architecture.html).

Also, the concept of abstracting the view was taken a step further, creating abstractions for common components. Thus, the user can choose creating a generic view or creating a view using the particular advantages of a specific technology.

## AAJ UI
Up to Nibiru Mobile 0.3, some interfaces for abstracting UI components were defined. It used to follow the same desing principle as GWT (`TakesValue`, `HasValue`, `HasClikcHandler`, etc.).

Nibiru Mobile 0.4 removes all these interfaces in favor of using [AAJ UI](https://github.com/AAJTechnologies/ui). [AAJ UI](https://github.com/AAJTechnologies/ui) is a more comprehensive solution, which aims to allowing building generic, platform independent UIs using a Domain Specific Language (DSL). The Nibiru Mobile interfaces were removed to avoid redundancy.

