# GWT
## Generic cross components
### Application
Due to different options (frameworks, deployment environments, etc.), application setup is a little more complicated on GWT.

For example, some frameworks, such as MGWT, are based on [GWT activities and places](http://www.gwtproject.org/doc/latest/DevGuideMvpActivitiesAndPlaces.html). So, you may choose between using raw GWT activities and places or building you UI using MGWT. The only difference is how the root application widget is created. In order to abstract this, Nibiru Mobile provides the [AppWidgetBootstrap](../raw/master/main/ar.com.oxen.nibiru.mobile.gwt/src/main/java/ar/com/oxen/nibiru/mobile/gwt/app/AppWidgetBootstrap.java).

The [GwtPlacesBootstrap](../raw/master/main/ar.com.oxen.nibiru.mobile.gwt/src/main/java/ar/com/oxen/nibiru/mobile/gwt/app/GwtPlacesBootstrap.java) class receives an AppWidgetBootstrap and performs GWT places configuration. [GwtAppWidgetBootstrap](../raw/master/main/ar.com.oxen.nibiru.mobile.gwt/src/main/java/ar/com/oxen/nibiru/mobile/gwt/app/GwtAppWidgetBootstrap.java) provides an AppWidgetBootstrap implementation that uses standard GWT widgets. On the `ar.com.oxen.nibiru.mobile.mgwt` module, [MgwtAppWidgetBootstrap](../raw/master/main/ar.com.oxen.nibiru.mobile.mgwt/src/main/java/ar/com/oxen/nibiru/mobile/mgwt/app/MgwtAppWidgetBootstrap.java) class provides a [MGWT](http://www.m-gwt.com)-based widget for place navigation.

The GwtPlacesBootstrap also receives a [DatabaseBootstrap](../raw/master/main/ar.com.oxen.nibiru.mobile.gwt/src/main/java/ar/com/oxen/nibiru/mobile/gwt/app/DatabaseBootstrap.java) instance which creates the Web SQL database. However, your applicacion may not need/support a local database. Because of this, there is a dummy implementation, explained in the next section.

### Data access
The `ar.com.oxen.nibiru.mobile.gwt.data` package contains components for accessing Web SQL database. The technologies used for this purpose are [GwtMobile-Persistence](https://github.com/dennisjzh/GwtMobile-Persistence) and [persistence.js](https://github.com/zefhemel/persistencejs).

The [GwtMobileDatabaseBootstrap](../raw/master/main/ar.com.oxen.nibiru.mobile.gwt/src/main/java/ar/com/oxen/nibiru/mobile/gwt/data/GwtMobileDatabaseBootstrap.java) class sets up a database using these technologies.

As explained in the previous section, if you aren't going to support Web SQL database (for example if you are targetting browsers that doesn't support this feature), you can use [DummyDatabaseBootstrap](../raw/master/main/ar.com.oxen.nibiru.mobile.gwt/src/main/java/ar/com/oxen/nibiru/mobile/gwt/data/DummyDatabaseBootstrap.java).

### Inversion of control
The `ar.com.oxen.nibiru.mobile.gwt.ioc` contains many GIN modules useful for default configurations. Also, it provides a base interface for creating injectors based on GIN (GwtInjector).

On `ar.com.oxen.nibiru.mobile.mgwt` module, the `ar.com.oxen.nibiru.mobile.mgwt.ioc` package provides GIN modules for configuring dependency injection with MGWT.

## Unified API components
### Event handling
GWT event handling is implemented using a wrapper for `com.google.web.bindery.event.shared.EventBus`. This adapter ([GwtEventBus](../raw/master/main/ar.com.oxen.nibiru.mobile.gwt/src/main/java/ar/com/oxen/nibiru/mobile/gwt/event/GwtEventBus.java)) and simple event/event handler implementations ([SimpleEvent](../raw/master/main/ar.com.oxen.nibiru.mobile.gwt/src/main/java/ar/com/oxen/nibiru/mobile/gwt/event/SimpleEvent.java) and [SimpleEventHandler](../raw/master/main/ar.com.oxen.nibiru.mobile.gwt/src/main/java/ar/com/oxen/nibiru/mobile/gwt/event/SimpleEventHandler.java)) can be found at the `ar.com.oxen.nibiru.mobile.gwt.event` package.
\end_layout

### HTTP requests
The `com.google.gwt.http.client.RequestBuilder` class is used in order to perform HTTP requests. The adapter to Nibiru Mobile API is located at the `ar.com.oxen.nibiru.mobile.gwt.http` package. Its name is [RequestBuilderHttpManager](../raw/master/main/ar.com.oxen.nibiru.mobile.gwt/src/main/java/ar/com/oxen/nibiru/mobile/gwt/http/RequestBuilderHttpManager.java).

### Object serialization
The package `ar.com.oxen.nibiru.mobile.gwt.serializer` contains GWT implementation for JSON serialization: [AutoBeanSerializer](../raw/master/main/ar.com.oxen.nibiru.mobile.gwt/src/main/java/ar/com/oxen/nibiru/mobile/gwt/serializer/AutoBeanSerializer.java). It is based in [AutoBeans](http://www.gwtproject.org/doc/latest/DevGuideAutoBeans.html) technology, included in GWT.

### User interface
\end_layout

\begin_layout Standard
The ar.com.oxen.nibiru.mobile.gwt.ui package contains an alert manager implementation
 (GwtAlertManager) which uses Window.alert() in order to show messages.
\end_layout

\begin_layout Standard
The ar.com.oxen.nibiru.mobile.mgwt.ui from ar.com.oxen.nibiru.mobile.mgwt module provides
 a similar implementation, but using MGWT com.googlecode.mgwt.ui.client.dialog.Dialogs.
\end_layout

\begin_layout Standard
SmartGWT mobile has a non-working implementation, so it currently uses Window.ale
rt().
 It can be found at ar.com.oxen.nibiru.mobile.smartgwt.ui.mvp package.
\end_layout

\begin_layout Paragraph
#### Place management
\end_layout

\begin_layout Standard
The ar.com.oxen.nibiru.mobile.gwt.ui.place package contains classes that adapt
 
\begin_inset CommandInset href
LatexCommand href
name "GWT's activities and places"
target "https://developers.google.com/web-toolkit/doc/latest/DevGuideMvpActivitiesAndPlaces"

\end_inset

 to Nibiru Mobile place management API.
 GwtPlaceManager is a place manager implementation that delegates on com.google.gw
t.place.shared.PlaceController for navigation.
 It creates SimplePlace instances, which just wraps a GWT place.
\end_layout

\begin_layout Standard
DefaultActivityMapper and DefaultPlaceHistoryMapper provide generic implementati
ons for both, ActivityMapper and PlaceHistoryMapper.
\end_layout

\begin_layout Standard
The ar.com.oxen.nibiru.mobile.mgwt module provides the ar.com.oxen.nibiru.mobile.mgwt.ui.pla
ce.DefaultAnimationMapper, which just selects a random animation for place
 transition.
\end_layout

\begin_layout Standard
On the other hand, SmartGWT Mobile doesn't use activities and places.
 The ar.com.oxen.nibiru.mobile.smartgwt.ui.place package provides com.smartgwt.mobile.clie
nt.widgets.layout.NavStack based navigation implementations (place and place
 manager).
\end_layout

\begin_layout Standard
Kendo UI support for place management can be found at ar.com.oxen.nibiru.mobile.kendo
ui.ui.place package.
\end_layout

\begin_layout Paragraph
#### Model-View-Presenter pattern
\end_layout

\begin_layout Standard
The ar.com.oxen.nibiru.mobile.gwt.ui.mvp package contains classes (API implementations
 and adapteres) for implementing the MVP pattern.
\end_layout

\begin_layout Standard
The main class is PresenterActivity:
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.gwt/src/main/java/ar/com/oxen/nibiru/mobil
e/gwt/ui/mvp/PresenterActivity.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
which delegates on the presenter.
 This activity receives the presenter responsible for executing the logic
 and the place from DefaultActivityMapper.
 This class also sets the display widget.
\end_layout

\begin_layout Standard
Regarding the view, a base class is provided:
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.gwt/src/main/java/ar/com/oxen/nibiru/mobil
e/gwt/ui/mvp/BaseGwtView.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
On the ar.com.oxen.nibiru.mobile.mgwt module, you can find MGWT adapters and
 base classes for MVP pattern inside the ar.com.oxen.nibiru.mobile.mgwt.ui.mvp
 package.
 In a similar way, the ar.com.oxen.nibiru.mobile.smartgwt.ui.mvp package from ar.com.oxen.
nibiru.mobile.smartgwt module provides SmartGWT Mobile implementations for
 the same pattern.
\end_layout

\begin_layout Standard
Kendo UI support for MVP pattern can be found at ar.com.oxen.nibiru.mobile.kendoui.ui.m
vp package.
\end_layout

\begin_layout Subsubsection
### User preferences
\end_layout

\begin_layout Standard
The ar.com.oxen.nibiru.mobile.gwt.preferences package contains a cookie-based
 preferences services (CookiesPreferences).
 In a future, a Web SQL preferences could be implemented.
\end_layout

\begin_layout Subsubsection
### Geolocation
\end_layout

\begin_layout Standard
Geolocation (as hardware access in general) is implemented using 
\begin_inset CommandInset href
LatexCommand href
name "Apache Cordova"
target "http://incubator.apache.org/cordova/"

\end_inset

 (aka 
\begin_inset CommandInset href
LatexCommand href
name "PhoneGap"
target "http://phonegap.com/"

\end_inset

).
 Since this API is JavaScript-based, 
\begin_inset CommandInset href
LatexCommand href
name "GWT-PhoneGap"
target "http://code.google.com/p/gwt-phonegap/"

\end_inset

 is used in order to access it from GWT.
\end_layout

\begin_layout Standard
Geolocation implementations are found in the ar.com.oxen.nibiru.mobile.gwt.geolocation
 package.
\end_layout