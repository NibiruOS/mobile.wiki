# Android
## Generic cross components
### Application
No platform-specific bootstrap is required, so the only action made by [AndroidBootstrap](../raw/master/main/ar.com.oxen.nibiru.mobile.android/src/main/java/ar/com/oxen/nibiru/mobile/android/app/AndroidBootstrap.java) is calling the application entry point.

Application startup is performed by [BootstrapActivity](../raw/master/main/ar.com.oxen.nibiru.mobile.android/src/main/java/ar/com/oxen/nibiru/mobile/android/app/BootstrapActivity.java). You must configure this activity in the `AndroidManifest.xml` file as launcher activity.

### Inversion of control
Dependency injection is based on [RoboGuice](https://github.com/roboguice/roboguice). It is based on [Guice](https://github.com/google/guice) and uses Guice standard modules for configuration.

This framework requires creating a string array resource in order to define the modules to be used. For example:

	<resources>
		<string-array name="roboguice_modules">
			<item>ar.com.oxen.nibiru.mobile.android.ioc.DefaultAndroidModule</item>
			<item>ar.com.oxen.nibiru.mobile.android.ioc.DefaultAndroidHardwareModule</item>
			<item>ar.com.oxen.nibiru.mobile.core.ioc.DefaultSecurityModule</item>
			<item>ar.com.oxen.nibiru.mobile.android.ioc.DefaultSecurityModule</item>
			<item>ar.com.oxen.nibiru.mobile.sample.android.Module</item>
		</string-array>
	</resources>

An advantage of this approach is that such module list can be customized using Android resource selection mechanisms.

The `ar.com.oxen.nibiru.mobile.android.ioc` package contains many Guice modules for default configurations. It also contains generic providers.

## Unified API components
### Event handling
Event bus listening is implemented using `android.content.BroadcastReceiver`. Events are thrown using `android.content.Intent` instances. The `ar.com.oxen.nibiru.mobile.android.event` package contains such implementations.

### HTTP requests
HTTP requests are implemented using [Apache HTTP Components](http://hc.apache.org), which are included in Android platform.  Such implementation can be found on `ar.com.oxen.nibiru.mobile.android.http` package.

### Object serialization
JSON serialization is provided using [Jackson](http://jackson.codehaus.org) processor. The `ar.com.oxen.nibiru.mobile.android.serializer` package contains this implementation. JSON serialization is configured using an `org.codehaus.jackson.map.ObjectMapper` instance. If you need yo customize serialization, you can write a `javax.inject.Provider<ObjectMapper>` for this class.

### User interface
User interface is divided into many packages, just like at the core module. The `ar.com.oxen.nibiru.mobile.android.ui` contains a `android.widget.Toast` based implementation for [AlertManager](../raw/master/main/ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobile/core/api/ui/AlertManager.java).

#### i18n
The `ar.com.oxen.nibiru.mobile.android.ui.i18n` contains classes used for internationalization.

The [MessageInvocationHandler](../raw/master/main/ar.com.oxen.nibiru.mobile.android/src/main/java/ar/com/oxen/nibiru/mobile/android/ui/i18n/MessageInvocationHandler.java) class is used, in conjuntion with a Java proxy, in order to read messages from a resource bundle according to method name. This way, interfaces for i18n messages can be used on both, GWT and Android. This approach unifies both models.

#### Place management
Places are handled using `android.content.Intent` instances. Inside the `ar.com.oxen.nibiru.mobile.android.ui.place` package, the [IntentPlace](../raw/master/main/ar.com.oxen.nibiru.mobile.android/src/main/java/ar/com/oxen/nibiru/mobile/android/ui/place/IntentPlace.java) class wraps an intent inside a Nibiru Mobile place, while the [IntentPlaceManager](../raw/master/main/ar.com.oxen.nibiru.mobile.android/src/main/java/ar/com/oxen/nibiru/mobile/android/ui/place/IntentPlaceManager.java) implements a place manager which creates `IntentPlace` instances. `IntentPlace` just fires an intent. 

The intent action is build by convention. Its structure is:

`{application_package_name}.place.{place_name}`

You must follow such convention when configuring `AndroidManifest.xml` file.

#### Model-View-Presenter pattern
The `ar.com.oxen.nibiru.mobile.android.ui.mvp` contains different classes for implementing the MVP pattern. Most of them are just adapters. We will overlook them in order to focus on more important classes.

The main class is [PresenterActivity](../raw/master/main/ar.com.oxen.nibiru.mobile.android/src/main/java/ar/com/oxen/nibiru/mobile/android/ui/mvp/PresenterActivity.java), which delegates on the presenter. In order to get the presenter responsible for executing the logic, it asks  to the presenter mapper using the place as parameter. This class also shows the view.

For each presenter, you must add an activity of this type, following the conventions explained in the previous section.

Regarding the view, there is a more specific interface, [AndroidView](../raw/master/main/ar.com.oxen.nibiru.mobile.android/src/main/java/ar/com/oxen/nibiru/mobile/android/ui/mvp/AndroidView.java), which allows handling Android events. [BaseAndroidView](../raw/master/main/ar.com.oxen.nibiru.mobile.android/src/main/java/ar/com/oxen/nibiru/mobile/android/ui/mvp/BaseAndroidView.java) provides an empty implementation for this interface.

### User preferences
User preferences are stored using `android.content.SharedPreferences`. The implementation can be found at the `ar.com.oxen.nibiru.mobile.android.preferences` package.

### Geolocation
The `ar.com.oxen.nibiru.mobile.android.geolocation` package contains a native location service implementation.
