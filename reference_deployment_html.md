# HTML deployment
\end_layout

\begin_layout Subsection
Standard Web server
\end_layout

\begin_layout Standard
If you aren't targetting mobile development (event when Nibiru Mobile has
 
\begin_inset Quotes eld
\end_inset

mobile
\begin_inset Quotes erd
\end_inset

 in its name!), you can deploy it on an standard web server and run the
 app from a desktop browser.
\end_layout

\begin_layout Standard
Just compile and deploy it as you would do with any GWT application.We recommend
 you reading the 
\begin_inset CommandInset href
LatexCommand href
name "GWT documentation"
target "https://developers.google.com/web-toolkit/doc/latest/DevGuideDeploying"

\end_inset

 regarding this aspect.
\end_layout

\begin_layout Standard
If you are targetting mobile development, you can even use a Web server
 + desktop browser in order to test quickly your application.
 You can even use GWT development mode in order to avoid full compilation
 when developing the application.
 Again, we recommend you reading 
\begin_inset CommandInset href
LatexCommand href
name "GWT documentation"
target "https://developers.google.com/web-toolkit/doc/latest/DevGuideCompilingAndDebugging"

\end_inset

 related to this point.
 However, you can't test hardware-related fucntionality under a desktop
 browser (maybe geolocation is the exception, which is supported by some
 browsers).
\end_layout

\begin_layout Subsection
Apache Cordova
\end_layout

\begin_layout Standard
In order to deploy to a mobile device (or a simulator), you must follow
 
\begin_inset CommandInset href
LatexCommand href
name "PhoneGap instructions"
target "http://docs.phonegap.com/en/2.2.0/guide_getting-started_index.md.html"

\end_inset

 for your platform.
 Typically, you will need creating a project for each platform and copying
 the GWT generated files inside each one.
\end_layout

\begin_layout Subsection
Kendo UI considerations
\end_layout

\begin_layout Standard
Kendo UI Mobile has a commercial license.
 There is not OpenSource license.
 So, it can be included in Nibiru Mobile.
 When deploying an application built with this framework, you must include
 your Kendo UI Mobile licensed copy inside a web app directory and load
 them from HTML host page.
 For example:
\end_layout

\begin_layout Standard
\begin_inset listings
inline false
status open

\begin_layout Plain Layout

<html>
\end_layout

\begin_layout Plain Layout

	<head>
\end_layout

\begin_layout Plain Layout

		...
\end_layout

\begin_layout Plain Layout

		<script src="nibiru_mobile_sample/js/jquery.min.js"></script>
\end_layout

\begin_layout Plain Layout

		<script src="nibiru_mobile_sample/js/kendo.mobile.min.js"></script>
\end_layout

\begin_layout Plain Layout

		<link href="nibiru_mobile_sample/styles/kendo.common.min.css" rel="stylesheet"
 />
\end_layout

\begin_layout Plain Layout

		<link href="nibiru_mobile_sample/styles/kendo.mobile.all.min.css" rel="stylesheet"
 />
\end_layout

\begin_layout Plain Layout

		<script type="text/javascript" src="nibiru_mobile_sample/nibiru_mobile_sample.n
ocache.js"></script>
\end_layout

\begin_layout Plain Layout

	</head>
\end_layout

\begin_layout Plain Layout

	<body>
\end_layout

\begin_layout Plain Layout

		...
\end_layout

\begin_layout Plain Layout

	</body>
\end_layout

\begin_layout Plain Layout

</html> 
\end_layout

\end_inset


\end_layout

\begin_layout Standard
You can copy the files to the webapp manually or include them into a custom-made
 GWT module (inside a 
\begin_inset Quotes eld
\end_inset

public
\begin_inset Quotes erd
\end_inset

 directory).
 Using the second option, when including such module, the files will be
 copied automatically.
\end_layout
