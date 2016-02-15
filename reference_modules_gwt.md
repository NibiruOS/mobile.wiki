# GWT
\end_layout

\begin_layout Subsection
Generic cross components
\end_layout

\begin_layout Subsubsection
Application
\end_layout

\begin_layout Standard
Due to different options (frameworks, deployment environments, etc.), application
 setup is a little more complicated on GWT.
\end_layout

\begin_layout Standard
For example, some frameworks, such as MGWT, are based on 
\begin_inset CommandInset href
LatexCommand href
name "GWT activities and places"
target "https://developers.google.com/web-toolkit/doc/latest/DevGuideMvpActivitiesAndPlaces"

\end_inset

.
 So, you may choose between using raw GWT activities and places or building
 you UI using MGWT.
 The only difference is how the root application widget is created.
 In order to abstract this, Nibiru Mobile provides the AppWidgetBootstrap
 interface:
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.gwt/src/main/java/ar/com/oxen/nibiru/mobil
e/gwt/app/AppWidgetBootstrap.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
The GwtPlacesBootstrap class receives an AppWidgetBootstrap and performs
 GWT places configuration.
 GwtAppWidgetBootstrap provides an AppWidgetBootstrap implementation that
 uses standard GWT widgets.
 On the ar.com.oxen.nibiru.mobile.mgwt module, the ar.com.oxen.nibiru.mobile.mgwt.app.MgwtAp
pWidgetBootstrap class provides a 
\begin_inset CommandInset href
LatexCommand href
name "MGWT"
target "http://www.m-gwt.com/"

\end_inset

-based widget for place navigation.
\end_layout

\begin_layout Standard
The GwtPlacesBootstrap also receives a DatabaseBootstrap instance:
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.gwt/src/main/java/ar/com/oxen/nibiru/mobil
e/gwt/app/DatabaseBootstrap.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
which creates the Web SQL database.
 However, your applicacion may not need/support a local database.
 Because of this, there is a dummy implementation, explained in the next
 section.
\end_layout

\begin_layout Standard
\begin_inset CommandInset href
LatexCommand href
name "SmartGWT mobile"
target "http://www.smartclient.com/product/smartgwtMobile.jsp"

\end_inset

has a different approach.
 It is not based on GWT activities and places, so it has its own bootstrap:
 ar.com.oxen.nibiru.mobile.smartgwt.app.SmartGwtBootstrap.
 However, it still receives a DatabaseBootstrap in order to initialize the
 database.
\end_layout

\begin_layout Standard
\begin_inset CommandInset href
LatexCommand href
name "Kendo UI"
target "http://www.kendoui.com/mobile.aspx"

\end_inset

performs navigation between views defined in the same HTML page (you can
 navigate to external pages, but not to dynamically generated views on the
 same page).
 The Kendo UI module (still experimental) provides bootstrap classes which
 creates all the views on the startup and adds them to the host page.
 They are placed on ar.com.oxen.nibiru.mobile.kendoui.app package.
\end_layout

\begin_layout Subsubsection
Data access
\end_layout

\begin_layout Standard
The ar.com.oxen.nibiru.mobile.gwt.data package contains components for accessing
 Web SQL database.
 The technologies used for this purpose are 
\begin_inset CommandInset href
LatexCommand href
name "GwtMobile-Persistence"
target "https://github.com/dennisjzh/GwtMobile-Persistence"

\end_inset

 and 
\begin_inset CommandInset href
LatexCommand href
name "persistence.js"
target "https://github.com/zefhemel/persistencejs"

\end_inset

.
 The GwtMobileDatabaseBootstrap sets up a database using these technologies.
\end_layout

\begin_layout Standard
As explained in the previous section, if you aren't going to support Web
 SQL database (for example if you are targetting browsers that doesn't support
 this feature), you can use DummyDatabaseBootstrap.
\end_layout

\begin_layout Subsubsection
Registration handling
\end_layout

\begin_layout Standard
Since GWT API provides a com.google.web.bindery.event.shared.HandlerRegistration
 class for un-registering handlers, the framework provides a ar.com.oxen.nibiru.mobi
le.gwt.handler.HandlerRegistrationAdapter which adapts to the Nibiru Mobile
 API.
\end_layout

\begin_layout Subsubsection
Inversion of control
\end_layout

\begin_layout Standard
The ar.com.oxen.nibiru.mobile.gwt.ioc contains many GIN modules useful for default
 configurations.
 Also, it provides a base interface for creating injectors based on GIN
 (GwtInjector).
\end_layout

\begin_layout Standard
On ar.com.oxen.nibiru.mobile.mgwt module, the ar.com.oxen.nibiru.mobile.mgwt.ioc package
 provides GIN modules for configuring dependency injection with MGWT.
 Similary, the ar.com.oxen.nibiru.mobile.smartgwt module contains such modules
 in the ar.com.oxen.nibiru.mobile.smartgwt.ioc package.
 The same applies for ar.com.oxen.nibiru.mobile.kendoui with the ar.com.oxen.nibiru.mobil
e.kendoui.ioc package.
\end_layout

\begin_layout Subsection
Unified API components
\end_layout

\begin_layout Subsubsection
Event handling
\end_layout

\begin_layout Standard
GWT event handling is implemented using a wrapper for com.google.web.bindery.event.sh
ared.EventBus.
 This adapter and simple event/event handler implementations can be found
 at the ar.com.oxen.nibiru.mobile.gwt.event package.
\end_layout

\begin_layout Subsubsection
HTTP requests
\end_layout

\begin_layout Standard
The com.google.gwt.http.client.RequestBuilder class is used in order to perform
 HTTP request.
 The adapter to Nibiru Mobile API is located at the ar.com.oxen.nibiru.mobile.gwt.http
 package.
 Its name is RequestBuilderHttpManager.
\end_layout

\begin_layout Subsubsection
Object serialization
\end_layout

\begin_layout Standard
The package ar.com.oxen.nibiru.mobile.gwt.serializer contains GWT implementation
 for JSON serialization: AutoBeanSerializer.
 It is based in 
\begin_inset CommandInset href
LatexCommand href
name "AutoBeans"
target "http://code.google.com/p/google-web-toolkit/wiki/AutoBean"

\end_inset

 technology, included in GWT.
\end_layout

\begin_layout Subsubsection
User interface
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
Place management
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
Model-View-Presenter pattern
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
User preferences
\end_layout

\begin_layout Standard
The ar.com.oxen.nibiru.mobile.gwt.preferences package contains a cookie-based
 preferences services (CookiesPreferences).
 In a future, a Web SQL preferences could be implemented.
\end_layout

\begin_layout Subsubsection
Geolocation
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
