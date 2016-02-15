# Architecture
This section explains architectural decisions.

## High-level diagram
![](../raw/master/main/docs/architecture.png)

## Portable development
Nibiru Mobile provides a high degree of portability among differents platforms. It is not focused on developing 100% portable apps. Instead, it aims to make easy cross-platform development reusing most of the components.

Since [Java](http://www.java.com/en) is the base language (see next section), a common API is provided for both, [Android](http://www.android.com) and [GWT](http://www.gwtproject.org) platforms. This way, you can develop both, HTML5 applications (using GWT) and native Android apps.

## Java platform