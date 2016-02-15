# Sample project
\end_layout

\begin_layout Standard
A sample application can be found in the ar.com.oxen.nibiru.mobile.sample.app
 project.
 It can be found at â€œsampleâ€� directory, along with different platform implementa
tions.
\end_layout

\begin_layout Subsection
Typical project structure
\end_layout

\begin_layout Standard
Typically, a project will be divided into two or more modules:
\end_layout

\begin_layout Itemize
A module containing app-specific components, which are generic and re-usable.
\end_layout

\begin_layout Itemize
One or more modules containing platform-specific components.
\end_layout

\begin_layout Standard
These modules are explained in the following sections.
 For a deeper undestanding, please look at the sample application.
\end_layout

\begin_layout Subsubsection
Application module
\end_layout

\begin_layout Standard
The application module usually will depend on ar.com.oxen.nibiru.mobile.core
 module, in order to access the platform-agnostic API.
\end_layout

\begin_layout Standard
In a typical application, this module will contain:
\end_layout

\begin_layout Itemize
An ar.com.oxen.nibiru.mobile.core.api.app.EntryPoint implementation, for application
 startup logic.
\end_layout

\begin_layout Itemize
UI logic:
\end_layout

\begin_deeper
\begin_layout Itemize
All the presenters.
\end_layout

\begin_layout Itemize
A enumeration for custom places.
\end_layout

\begin_layout Itemize
A presenter mapper, for mapping places with presentes.
\end_layout

\end_deeper
\begin_layout Itemize
Text internationalization resources (properties and an interface).
\end_layout

\begin_layout Itemize
Business logic components (which may be divide into API and implementation).
\end_layout

\begin_layout Itemize
Data access API (DAOs and domain model).
\end_layout

\begin_layout Itemize
Remote services API.
\end_layout

\begin_layout Standard
Some packaging issues must be taken into account:
\end_layout

\begin_layout Itemize
In order to compile from GWT, you must include:
\end_layout

\begin_deeper
\begin_layout Itemize
A Module.gwt.xml file, with proper configuraiton for source paths.
\end_layout

\begin_layout Itemize
Java source files.
\end_layout

\end_deeper
\begin_layout Subsubsection
Platform modules
\end_layout

\begin_layout Standard
Platform specific modules will depend on application module and on Nibiru
 Mobile platform-specific module.
\end_layout

\begin_layout Standard
Such modules typically will inlcude:
\end_layout

\begin_layout Itemize
Classes for configuring dependency injection.
\end_layout

\begin_layout Itemize
View components, in order to implement presenter displays.
\end_layout

\begin_layout Itemize
Any platform-specific file or class required for proper application operation.
\end_layout

\begin_layout Paragraph
Android
\end_layout

\begin_layout Standard
Android modules will depend on application module and on ar.com.oxen.nibiru.mobile.an
droid module.
\end_layout

\begin_layout Standard
Android specific components can be set up as follows:
\end_layout

\begin_layout Itemize
In the AndroidManifest.xml file declare the ar.com.oxen.nibiru.mobile.android.app.Bootst
rapActivity as launcher.
 For each presenter, you must declare a ar.com.oxen.nibiru.mobile.android.ui.mvp.Present
erActivity.
 The action name must match {app package name}.place.{place name}.
\end_layout

\begin_layout Itemize
Dependency injection is configured using 
\begin_inset CommandInset href
LatexCommand href
name "Guice"
target "http://code.google.com/p/google-guice/"

\end_inset

, so you must just write a com.google.inject.AbstractModule subclass for each
 module.
 Since 
\begin_inset CommandInset href
LatexCommand href
name "RoboGuice"
target "http://code.google.com/p/roboguice/"

\end_inset

 is the framework which startups Guice, you must declare a string array
 resource called 
\begin_inset Quotes eld
\end_inset

roboguice_modules
\begin_inset Quotes erd
\end_inset

, which indicates what modules must be used (check the roboguice.xml file
 in the sample).
\end_layout

\begin_layout Itemize
The ar.com.oxen.nibiru.mobile.android.ui.mvp.BaseAndroidView class can be used as
 the super class for all the view implementations.
\end_layout

\begin_layout Itemize
Persistence is managed using 
\begin_inset CommandInset href
LatexCommand href
name "OrmLite"
target "http://ormlite.com/"

\end_inset

, so you must create a com.j256.ormlite.android.apptools.OrmLiteSqliteOpenHelper
 subclass for database creation, upgrade, etc.
\end_layout

\begin_layout Itemize
\begin_inset CommandInset href
LatexCommand href
name "Jackson"
target "http://jackson.codehaus.org/"

\end_inset

 JSON serialization is configured using an org.codehaus.jackson.map.ObjectMapper
 instance.
 If you need yo customize serialization, you can write a javax.inject.Provider<Obj
ectMapper> for this class.
\end_layout

\begin_layout Paragraph
GWT
\end_layout

\begin_layout Standard
GWT modules have more options on the UI layer.
 Usually, you will choose an UI implementation for your application (however,
 since they are HTML-based, you can mix UI technologies.
\end_layout

\begin_layout Standard
The following modules are provided for different UI technologies support:
\end_layout

\begin_layout Itemize
ar.com.oxen.nibiru.mobile.gwt: For generic GWT components and cross technologies
 (such as GWT-PhoneGap, GWT-Mobile-Persistence, etc.).
\end_layout

\begin_layout Itemize
ar.com.oxen.nibiru.mobile.mgwt: 
\begin_inset CommandInset href
LatexCommand href
name "MGWT"
target "http://www.m-gwt.com/"

\end_inset

 user interface implementation.
\end_layout

\begin_layout Itemize
ar.com.oxen.nibiru.mobile.smartgwt: 
\begin_inset CommandInset href
LatexCommand href
name "SmartGWT Mobile"
target "http://www.smartclient.com/product/smartgwtMobile.jsp"

\end_inset

 user interface implementation.
\end_layout

\begin_layout Itemize
ar.com.oxen.nibiru.mobile.kendoui: 
\begin_inset CommandInset href
LatexCommand href
name "Kendo UI"
target "http://www.kendoui.com/mobile.aspx"

\end_inset

 user interface implementation.
\end_layout

\begin_layout Standard
Regarding platform-specific components, you will typically need:
\end_layout

\begin_layout Itemize
A Module.gwt.xml inhetinting the application module and the platform specific
 modules.
\end_layout

\begin_layout Itemize
A com.google.gwt.core.client.EntryPoint in order to startup the GWT application.
 This will typically just call the Nibiru Mobile bootstrap.
\end_layout

\begin_layout Itemize
Dependency injection is done through 
\begin_inset CommandInset href
LatexCommand href
name "GIN"
target "http://code.google.com/p/google-gin/"

\end_inset

.
 Because of this, you must create a ar.com.oxen.nibiru.mobile.gwt.ioc.GwtInjector
 subinterface and a com.google.gwt.inject.client.AbstractGinModule sublcass for
 each module.
\end_layout

\begin_layout Itemize
An interface extending both, application message internationalization interface
 and com.google.gwt.i18n.client.Messages.
 This way, GWT knows that it must be treated as an i18n interface.
 Also, you must declare the used languages in the Module.gwt.xml file.
\end_layout
