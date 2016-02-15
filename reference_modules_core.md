# Core
\end_layout

\begin_layout Standard
The ar.com.oxen.nibiru.mobile.core project contains common classes: unified API
 and generic components.
 These classes are arranged into different packages, which are explained
 in the following sections.
\end_layout

\begin_layout Subsection
Generic cross components
\end_layout

\begin_layout Subsubsection
Application
\end_layout

\begin_layout Standard
The ar.com.oxen.nibiru.mobile.core.api.app package contains interfaces related
 to app setup.
\end_layout

\begin_layout Standard
The Bootstrap interface represents the steps which are neccessary in order
 to start the application on a given platform.
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/api/app/Bootstrap.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
To put it in another way, there are specific bootstrap for Android, GWT,
 etc.
\end_layout

\begin_layout Standard
On the other side, the EntryPoint interface represents startup logic which
 is application-specific, but platform independent.
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/api/app/EntryPoint.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
Typically, there will be a unique entry point for each application.
 For example, you could have an entry point like this:
\end_layout

\begin_layout Standard
\begin_inset listings
inline false
status open

\begin_layout Plain Layout

...
 imports, etc ...
\end_layout

\begin_layout Plain Layout

\end_layout

\begin_layout Plain Layout

public class SampleEntryPoint implements EntryPoint {
\end_layout

\begin_layout Plain Layout

	private PlaceManager placeManager;
\end_layout

\begin_layout Plain Layout

\end_layout

\begin_layout Plain Layout

	@Inject
\end_layout

\begin_layout Plain Layout

	public SampleEntryPoint(PlaceManager placeManager) {
\end_layout

\begin_layout Plain Layout

		super();
\end_layout

\begin_layout Plain Layout

		this.placeManager = placeManager;
\end_layout

\begin_layout Plain Layout

	}
\end_layout

\begin_layout Plain Layout

\end_layout

\begin_layout Plain Layout

	@Override
\end_layout

\begin_layout Plain Layout

	public void onApplicationStart() {
\end_layout

\begin_layout Plain Layout

		this.placeManager.createPlace(DefaultPlaces.LOGIN).go();
\end_layout

\begin_layout Plain Layout

	}
\end_layout

\begin_layout Plain Layout

}
\end_layout

\end_inset


\end_layout

\begin_layout Subsubsection
Asynchronous callbacks
\end_layout

\begin_layout Standard
Since the frameworks aims to be compatible with HTML5 development, it must
 take into account asynchronous callback handling.
 In other platforms (such as Android or iOS), you would simply create threads
 as needed (for example, when you are going to execute a blocking operation).
 However, GWT code is translated into JavaScript, which is single-threaded.
 When a blocking operation is excetued (such as an Ajax call or a WebSQL
 operation) is executed, a callback must be used.
\end_layout

\begin_layout Standard
So, portable code must be written using callbacks.
 In order to accomplish this, the package ar.com.oxen.nibiru.mobile.core.api.async
 provides the Callback interface, which aims to unifiy different callbacks
 used on different libraries.
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/api/async/Callback.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
The ar.com.oxen.nibiru.mobile.core.impl.async package provides some utility classes
 for asynchronous callback handling.
\end_layout

\begin_layout Standard
The BaseCallback is a generic base class which implements the exception
 callback method, simply showing the error to the user with an alert message.
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/impl/async/BaseCallback.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
On a layered application, callbacks usually will pass thorug different classes.
 However, each layer tipically would excetute some logic (otherwise, maybe
 the layer is poorly designed).
 Chaining callbacks is a tedious task, so we provide a class for this purpose.
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/impl/async/ChainCallback.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
It chains the exception callback method and provides a method for accessing
 the chained callback.
 For example, the following snippet shows how a login method could be implemente
d:
\end_layout

\begin_layout Standard
\begin_inset listings
inline false
status open

\begin_layout Plain Layout

...
\end_layout

\begin_layout Plain Layout

private void remoteLogin(final String username,
\end_layout

\begin_layout Plain Layout

		final String password,
\end_layout

\begin_layout Plain Layout

		Callback<Boolean> callback) {
\end_layout

\begin_layout Plain Layout

	this.authenticationService.login(username,
\end_layout

\begin_layout Plain Layout

			password,
\end_layout

\begin_layout Plain Layout

			new ChainCallback<UserDto, Boolean>(callback) {
\end_layout

\begin_layout Plain Layout

		@Override
\end_layout

\begin_layout Plain Layout

		public void onSuccess(final UserDto userDto) {
\end_layout

\begin_layout Plain Layout

			if (userDto != null) {
\end_layout

\begin_layout Plain Layout

				// update profile, etc...
\end_layout

\begin_layout Plain Layout

				getChained().onSuccess(true);
\end_layout

\begin_layout Plain Layout

			} else {
\end_layout

\begin_layout Plain Layout

				getChained().onSuccess(false);
\end_layout

\begin_layout Plain Layout

			}
\end_layout

\begin_layout Plain Layout

		}
\end_layout

\begin_layout Plain Layout

	}
\end_layout

\begin_layout Plain Layout

} 
\end_layout

\begin_layout Plain Layout

...
\end_layout

\end_inset


\end_layout

\begin_layout Subsubsection
Configuration
\end_layout

\begin_layout Standard
The ar.com.oxen.nibiru.mobile.core.api.config package contains annotations used
 for application configuration.
 These include:
\end_layout

\begin_layout Itemize
AppName: The name of the application.
\end_layout

\begin_layout Itemize
AppVersion: The application version.
\end_layout

\begin_layout Itemize
BaseUrl: Base URL, used for remote service calling.
\end_layout

\begin_layout Standard
Such annotations are used when configuring IoC injector for a given application
 (see example code).
\end_layout

\begin_layout Subsubsection
Registration handling
\end_layout

\begin_layout Standard
Some components (usually, listeners, handlers, etc.) require some kind of
 registration.
 When a component is registered inside another, a good approach is returning
 an object used for unregistering it in a future.
 In order to unify such process, the ar.com.oxen.nibiru.mobile.core.api.handler
 provides the HandlerRegistration interface:
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/api/handler/HandlerRegistration.java}
\end_layout

\end_inset


\end_layout

\begin_layout Subsubsection
Inversion of control
\end_layout

\begin_layout Standard
The ar.com.oxen.nibiru.mobile.core.ioc package provides default Guice-based configurat
ion modules.
 Specific (RoboGuice for Android and GIN for GWT) configuration modules
 can be found on platform-specific projects.
\end_layout

\begin_layout Subsubsection
Common classes
\end_layout

\begin_layout Standard
There are interfaces which don't fit well into any of the above categories.
 They are stored inside ar.com.oxen.nibiru.mobile.core.api.common and ar.com.oxen.nibiru.mo
bile.core.impl.common packages - until we improve the design :).
\end_layout

\begin_layout Standard
The Configurable interface represent anything that can have parameters:
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/api/common/Configurable.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
ar.com.oxen.nibiru.mobile.core.impl.common.AbstractConfigurable provides a base
 implementation for configurables.
\end_layout

\begin_layout Standard
Meanwhile, Identifiable represents anything that has an identifier:
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/api/common/Identifiable.java}
\end_layout

\end_inset


\end_layout

\begin_layout Subsection
Unified API components
\end_layout

\begin_layout Subsubsection
Event handling
\end_layout

\begin_layout Standard
The ar.com.oxen.nibiru.mobile.core.api.event package provides an unified interface
 for accessing an EventBus:
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/api/event/EventBus.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
Due to platform limitations, Events are identified by its ID (instead of
 using the class, as usual).
 They are represented by this this interface:
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/api/event/Event.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
Also, an Event can have parameters (Configurable interface).
 Together with EventBus, you can fire Events using DSL-like method chaining:
\end_layout

\begin_layout Standard
\begin_inset listings
inline false
status open

\begin_layout Plain Layout

...
\end_layout

\begin_layout Plain Layout

eventBus.createEvent("showAlert")
\end_layout

\begin_layout Plain Layout

		.addParameter("message", message)
\end_layout

\begin_layout Plain Layout

		.fire();  
\end_layout

\begin_layout Plain Layout

...
\end_layout

\end_inset


\end_layout

\begin_layout Standard
The EventHandler interface is also standardized:
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/api/event/EventHandler.java}
\end_layout

\end_inset


\end_layout

\begin_layout Subsubsection
HTTP requests
\end_layout

\begin_layout Standard
The ar.com.oxen.nibiru.mobile.core.api.http package provides interfaces for posting
 HTTP messages in an unified way.
\end_layout

\begin_layout Standard
The HttpManager allows sending this kind of messages:
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/api/http/HttpManager.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
(currently, only POST is needed).
 It receives a HttpCallback:
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/api/http/HttpCallback.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
which mus supply methods for creating the request data and parsing the HTTP
 response.
\end_layout

\begin_layout Standard
This way, message creation is decoupled from HTTP messaging implementation.
\end_layout

\begin_layout Subsubsection
Object serialization
\end_layout

\begin_layout Standard
When sending an object across the network, some kind of serialization is
 needed.
 For example, you could convert the object into a JSON or a XML stream.
 The package ar.com.oxen.nibiru.mobile.core.api.serializer provides the Serializer
 interface, which abstracts such process:
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/api/serializer/Serializer.java}
\end_layout

\end_inset


\end_layout

\begin_layout Subsubsection
Remote services
\end_layout

\begin_layout Standard
Remote services are also abstracted.
 They are represented by the RemoteService interface form ar.com.oxen.nibiru.mobile.c
ore.api.service package:
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/api/service/RemoteService.java}
\end_layout

\end_inset

Remote service implementation is responsible for building the message body.
 The ar.com.oxen.nibiru.mobile.core.impl.service includes some common implementations:
\end_layout

\begin_layout Itemize
JsonRpcService, for 
\begin_inset CommandInset href
LatexCommand href
name "JSON-RPC"
target "http://json-rpc.org/"

\end_inset

 messages.
\end_layout

\begin_layout Itemize
RestService, for REST-like messages (a simple POST using the URL for the
 method name).
\end_layout

\begin_layout Standard
Both implementations rely on HttpManager.
\end_layout

\begin_layout Subsubsection
User interface
\end_layout

\begin_layout Standard
The ar.com.oxen.nibiru.mobile.core.api.ui package includes interfaces for manipulating
 user interface.
 At this level, just an AlertManager is provided:
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/api/ui/AlertManager.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
It allows showing messages to the user.
\end_layout

\begin_layout Standard
The remaining functionality is included in different subpackages.
\end_layout

\begin_layout Paragraph
Place management
\end_layout

\begin_layout Standard
Navigation between views is represented through places.
 The ar.com.oxen.nibiru.mobile.core.api.ui.place package provides interfaces useful
 for accomplishing this task.
\end_layout

\begin_layout Standard
The Place interface abstracts this concept:
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/api/ui/place/Place.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
Places are created using a PlaceManager instance:
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/api/ui/place/PlaceManager.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
Together, they allows navigating using a DSL-like syntax, using method chaining.
 For example:
\end_layout

\begin_layout Standard
\begin_inset listings
inline false
status open

\begin_layout Plain Layout

...
\end_layout

\begin_layout Plain Layout

placeManager.createPlace(DefaultPlaces.HOME)
\end_layout

\begin_layout Plain Layout

			.addParameter("message", message)
\end_layout

\begin_layout Plain Layout

			.go(false);  
\end_layout

\begin_layout Plain Layout

...
\end_layout

\end_inset


\end_layout

\begin_layout Standard
As seen on the example, there is an enumeration with identifiers for common
 places:
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/api/ui/place/DefaultPlaces.java}
\end_layout

\end_inset


\end_layout

\begin_layout Paragraph
Model-View-Presenter pattern
\end_layout

\begin_layout Standard
The ar.com.oxen.nibiru.mobile.core.api.ui.mvp package provides interfaces for abstractin
g different implementations for 
\begin_inset CommandInset href
LatexCommand href
name "MVP"
target "http://martinfowler.com/eaaDev/PassiveScreen.html"

\end_inset

 pattern.
\end_layout

\begin_layout Standard
Under this pattern, the UI logic is contained into a Presenter:
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/api/ui/mvp/Presenter.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
which holds a reference to a View:
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/api/ui/mvp/View.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
The view shouldn't contain logic.
 Its responsibilities should be limited to showing data (including international
ization) and firing events.
 This way, views can be easily replaced when changing the platform.
 And presenter keeps unchanged.
 This approach also allows taking advantage of native view capabilities.
\end_layout

\begin_layout Standard
When navigating to a specific place, a presenter for handling such place
 must be selected.
 This is accomplished by implementing a PresenterMapper:
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/api/ui/mvp/PresenterMapper.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
The package also provides abstractions for accessing widget data.
 The TakesValue interface allows accessing data from a widget (which must
 be adapted according the UI framework):
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/api/ui/mvp/TakesValue.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
While the HasChangeHandler represents a widget which can fire value change
 events.
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/api/ui/mvp/HasChangeHandler.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
Since many widgets can do both things (holding a value and firing change
 events), the HasValue interface combines both:
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/api/ui/mvp/HasValue.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
In a similar way, widget having click event (such as buttons) are abstracted
 by HasClickHandler interface:
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/api/ui/mvp/HasClickHandler.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
The ar.com.oxen.nibiru.mobile.core.impl.mvp package provides base implementations
 for both, PresenterMapper and Presenter.
\end_layout

\begin_layout Standard
The BasePresenterMapper includes an inner class, Cbk, which allows an easy
 creation of callbacks.
 It injects the AlertManager automatically into the callback.
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/impl/mvp/BasePresenter.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
Inside a presenter which extends BasePresenter, you can simply could run
 something like this:
\end_layout

\begin_layout Standard
\begin_inset listings
inline false
status open

\begin_layout Plain Layout

...
\end_layout

\begin_layout Plain Layout

geolocationManager.watchPosition(new Cbk<Position>() {
\end_layout

\begin_layout Plain Layout

	@Override
\end_layout

\begin_layout Plain Layout

	public void onSuccess(Position result) {
\end_layout

\begin_layout Plain Layout

		//...
\end_layout

\begin_layout Plain Layout

	}
\end_layout

\begin_layout Plain Layout

});
\end_layout

\begin_layout Plain Layout

...
\end_layout

\end_inset


\end_layout

\begin_layout Subsubsection
User preferences
\end_layout

\begin_layout Standard
A simple API for storing user preferences can be found at ar.com.oxen.nibiru.mobile.c
ore.api.preferences package.
\end_layout

\begin_layout Standard
The Preferences interface allows accessing the preferences.
 It extends Configurable, so preference data can be loaded or stored using
 its methods.
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/api/preferences/Preferences.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
The ar.com.oxen.nibiru.mobile.core.impl.preferences package provides a base class
 for implementing preferences (AbstractPreferences) which provides useful
 functionality such as data conversion.
\end_layout

\begin_layout Subsubsection
Geolocation
\end_layout

\begin_layout Standard
The ar.com.oxen.nibiru.mobile.core.api.geolocation provides accessing to location
 hardware.
 The main interface is GeolocationManager:
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/api/geolocation/GeolocationManager.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
Location information is accessed using Position and Coordinates interfaces:
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/api/geolocation/Position.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/api/geolocation/Coordinates.java}
\end_layout

\end_inset


\end_layout

\begin_layout Subsection
Generic functionality components
\end_layout

\begin_layout Subsubsection
Security
\end_layout

\begin_layout Standard
The security module provides authentication and profile access functionality.
 In a future it should include authorization too.
\end_layout

\begin_layout Standard
Security components operate at many layers.
 They are explained in the following sections.
\end_layout

\begin_layout Paragraph
User Interface
\end_layout

\begin_layout Standard
The package ar.com.oxen.nibiru.mobile.core.impl.ui.security provides a presenter
 for performing login:
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/impl/ui/security/LoginPresenter.java}
\end_layout

\end_inset


\end_layout

\begin_layout Paragraph
Business Logic
\end_layout

\begin_layout Standard
This is the core of security functionality.
 Its API can be found at ar.com.oxen.nibiru.mobile.core.api.business.security package.
\end_layout

\begin_layout Standard
The AuthenticationManager interface alloes authenticating an user:
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/api/business/security/AuthenticationManager.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
Once the user is logged in, its information can be accessed through the
 Profile interface:
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/api/business/security/Profile.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
Just inject a Profile into your component.
\end_layout

\begin_layout Standard
Finally, the HashManager enables hashing sensitive data, such as passwords.
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/api/business/security/HashManager.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
The ar.com.oxen.nibiru.mobile.core.impl.business.security package provides generic
 implementations of these interfaces.
\end_layout

\begin_layout Paragraph
Persistence
\end_layout

\begin_layout Standard
In order to authenticate the user when the device is offline, it is required
 to store authentication data locally.
\end_layout

\begin_layout Standard
The ar.com.oxen.nibiru.mobile.core.api.data.security package provides an API for
 storing security data.
\end_layout

\begin_layout Standard
The UserDao allows loading and storing user data using the 
\begin_inset CommandInset href
LatexCommand href
name "DAO"
target "http://es.wikipedia.org/wiki/Data_Access_Object"

\end_inset

 pattern:
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/api/data/security/UserDao.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
The user information is provided by the User interface:
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/api/data/security/User.java}
\end_layout

\end_inset


\end_layout

\begin_layout Paragraph
Remote Services
\end_layout

\begin_layout Standard
When possible, the device would perform the authentication against a remote
 service (on line).
 The ar.com.oxen.nibiru.mobile.core.api.service.security package provides such functiona
lity.
\end_layout

\begin_layout Standard
Such remote authentication is done using the AuthenticationService
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/api/service/security/AuthenticationService.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
It transfers information, as usual, using 
\begin_inset CommandInset href
LatexCommand href
name "DTOs"
target "http://en.wikipedia.org/wiki/Data_transfer_object"

\end_inset

.
\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/api/service/security/LoginDto.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
\begin_inset ERT
status open

\begin_layout Plain Layout


\backslash
lstinputlisting{../ar.com.oxen.nibiru.mobile.core/src/main/java/ar/com/oxen/nibiru/mobi
le/core/api/service/security/UserDto.java}
\end_layout

\end_inset


\end_layout

\begin_layout Standard
The ar.com.oxen.nibiru.mobile.core.impl.service.security package provides a generic
 implementation for AuthenticationService and an annotation for configuring
 which remote service is the one used for authentication.
\end_layout
