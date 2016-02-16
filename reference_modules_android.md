# Android
## Generic cross components
### Application
No platform-specific bootstrap is required, so the only action made by [AndroidBootstrap](../raw/master/main/ar.com.oxen.nibiru.mobile.android/src/main/java/ar/com/oxen/nibiru/mobile/android/app/AndroidBootstrap .java) is calling the application entry point.

Application startup is performed by [BootstrapActivity](../raw/master/main/ar.com.oxen.nibiru.mobile.android/src/main/java/ar/com/oxen/nibiru/mobile/android/app/BootstrapActivity.java). You must configure this activity in the `AndroidManifest.xml` file as launcher activity.

\end_layout

\begin_layout Subsubsection
Inversion of control
\end_layout

\begin_layout Standard
Dependency injection is based on 
\begin_inset CommandInset href
LatexCommand href
name "RoboGuice"
target "http://code.google.com/p/roboguice/"

\end_inset

.
 It is based on 
\begin_inset CommandInset href
LatexCommand href
name "Guice"
target "http://code.google.com/p/google-guice/"

\end_inset

 and uses Guice standard modules for configuration.
\end_layout

\begin_layout Standard
This framework requires creating a string array resource in order to define
 the modules to be used.
 For example:
\end_layout

\begin_layout Standard
\begin_inset listings
inline false
status open

\begin_layout Plain Layout

<resources>
\end_layout

\begin_layout Plain Layout

	<string-array name="roboguice_modules">
\end_layout

\begin_layout Plain Layout

		<item>ar.com.oxen.nibiru.mobile.android.ioc.DefaultAndroidModule</item>
\end_layout

\begin_layout Plain Layout

		<item>ar.com.oxen.nibiru.mobile.android.ioc.DefaultAndroidHardwareModule</item>
\end_layout

\begin_layout Plain Layout

		<item>ar.com.oxen.nibiru.mobile.core.ioc.DefaultSecurityModule</item>
\end_layout

\begin_layout Plain Layout

		<item>ar.com.oxen.nibiru.mobile.android.ioc.DefaultSecurityModule</item>
\end_layout

\begin_layout Plain Layout

		<item>ar.com.oxen.nibiru.mobile.sample.android.Module</item>
\end_layout

\begin_layout Plain Layout

	</string-array>
\end_layout

\begin_layout Plain Layout

</resources>
\end_layout

\end_inset


\end_layout

\begin_layout Standard
An advantage of this approach is that such module list can be customized
 using Android resource selection mechanisms.
\end_layout

\begin_layout Standard
The ar.com.oxen.nibiru.mobile.android.ioc package contains many Guice modules
 for default configurations.
 It also contains generic providers.
\end_layout

\begin_layout Subsection
Unified API components
\end_layout

\begin_layout Subsubsection
Event handling
\end_layout

\begin_layout Standard
Event bus listening is implemented using android.content.BroadcastReceiver
 .
 Events are thrown using android.content.Intent instances.
 The ar.com.oxen.nibiru.mobile.android.event package contains such implementations.
\end_layout

\begin_layout Subsubsection
HTTP requests
\end_layout

\begin_layout Standard
HTTP requests are implemented using 
\begin_inset CommandInset href
LatexCommand href
name "Apache HTTP Components"
target "http://hc.apache.org/"

\end_inset

, which are included in Android platform.
 Such implementation can be found on ar.com.oxen.nibiru.mobile.android.http package.
\end_layout

\begin_layout Subsubsection
Object serialization
\end_layout

\begin_layout Standard
JSON serialization is provided using 
\begin_inset CommandInset href
LatexCommand href
name "Jackson"
target "http://jackson.codehaus.org/"

\end_inset

 processor.
 The ar.com.oxen.nibiru.mobile.android.serializer package contains this implementation.
 JSON serialization is configured using an org.codehaus.jackson.map.ObjectMapper
 instance.
 If you need yo customize serialization, you can write a javax.inject.Provider<Obj
ectMapper> for this class.
\end_layout

\begin_layout Subsubsection
User interface
\end_layout

\begin_layout Standard
User interface is divided into many packages, just like at the core module.
 The ar.com.oxen.nibiru.mobile.android.ui contains a android.widget.Toast based
 implementation for ar.com.oxen.nibiru.mobile.core.api.ui.AlertManager.
\end_layout

\begin_layout Paragraph
i18n
\end_layout

\begin_layout Standard
The ar.com.oxen.nibiru.mobile.android.ui.i18n contains classes used for internationaliz
ation.
\end_layout

\begin_layout Standard
The ar.com.oxen.nibiru.mobile.android.ui.i18n.MessageInvocationHandler class is
 used, in conjuntion with a Java proxy, in order to read messages from a
 resource bundle according to method name.
 This way, interfaces for i18n messages can be used on both, GWT and Android.
 This approach unifies both models.
\end_layout

\begin_layout Paragraph
Place management
\end_layout

\begin_layout Standard
Places are handled using android.content.Intent instances.
 Inside the ar.com.oxen.nibiru.mobile.android.ui.place package, the IntentPlace
 wraps an intent inside a Nibiru Mobile place, while the IntentPlaceManager
 implements a place manager which IntentPlace instances.
\end_layout

\begin_layout Standard
IntentPlace just fires an intent.
 The intent action is build by convention.
 Its structure is:
\end_layout

\begin_layout Standard
\begin_inset listings
inline false
status open

\begin_layout Plain Layout

{application_package_name}.place.{place_name}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
You must follow such convention when configurin AndroidManifest.xml file.
\end_layout

\begin_layout Paragraph
Model-View-Presenter pattern
\end_layout

\begin_layout Standard
The ar.com.oxen.nibiru.mobile.android.ui.mvp contains different classes for implementin
g the MVP pattern.
 Most of them are just adapters.
 We will overlook them in order to focus on more important classes.
\end_layout

\begin_layout Standard
The main class is PresenterActivity:
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.android/src/main/java/ar/com/oxen/nibiru/m
obile/android/ui/mvp/PresenterActivity.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
which delegates on the presenter.
 In order to get the presenter responsible for executing the logic, it asks
 to the presenter mapper using the place as parameter.
 This class also shows the view.
\end_layout

\begin_layout Standard
For each presenter, you must add an activity of this type, following the
 conventions explained in the previous section.
\end_layout

\begin_layout Standard
Regarding the view, there is a more specific interface (AndroidView), which
 allows handling Android events:
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.android/src/main/java/ar/com/oxen/nibiru/m
obile/android/ui/mvp/AndroidView.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
BaseAndroidView provides an empty implementation for this interface:
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.android/src/main/java/ar/com/oxen/nibiru/m
obile/android/ui/mvp/BaseAndroidView.java}
\end_layout

\end_inset


\end_layout

\begin_layout Subsubsection
User preferences
\end_layout

\begin_layout Standard
User preferences are stored using android.content.SharedPreferences.
 The implementation can be found at the ar.com.oxen.nibiru.mobile.android.preferences
 package.
\end_layout

\begin_layout Subsubsection
Geolocation
\end_layout

\begin_layout Standard
The ar.com.oxen.nibiru.mobile.android.geolocation package contains a native location
 service implementation.
\end_layout